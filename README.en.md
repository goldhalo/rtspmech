# rtspmech

English | [简体中文](README.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![C++17](https://img.shields.io/badge/C%2B%2B-17-blue.svg)](https://en.cppreference.com/w/cpp/17)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-lightgrey.svg)](#building)

> An **RTSP protocol glue layer** (C++17) built on [netmech](../netmech).
> Networking comes from netmech, parsing comes from picohttpparser, and the rest is that weak-callback setup.

---

## Scope

| Does | Does Not Do |
|---|---|
| Slice RTSP messages out of a TCP byte stream (mixed text + `$` frames) | Stream publishing/pulling (that's the application) |
| Parse request lines / status lines / headers with picohttpparser | Deep SDP parsing (only the raw body is provided) |
| RTSP semantic helpers: `CSeq` / `Session` / `Transport` / `$` frames | Digest / Basic authentication handshake |
| Hand messages to the application via weak callbacks | Session state machine, reconnection, keep-alive policies |

In one sentence: **give it a TCP connection and it slices the dialect into sentences; everything else is up to the application.**

---

## Quick Start in 30 Seconds

```cpp
#include <rtspmech/rtspmech.hpp>

using namespace rtspmech;

// 1) Implement RtspHandler: reply 200 to every request
class MyHandler : public RtspHandler {
public:
    void on_request(RtspSession& sess, const RtspRequest& req) override {
        auto wire = ResponseBuilder(200, "OK").cseq(req.cseq()).build();
        sess.send_response(std::move(wire));
    }
};

// 2) Implement RtspAcceptor: give each new connection a handler (return nullptr = reject)
class MyAcceptor : public RtspAcceptor {
public:
    std::shared_ptr<RtspHandler> on_accept(const Endpoint& /*peer*/) override {
        return std::make_shared<MyHandler>();
    }
};

// 3) Start the server: the library creates its own io runtime; you don't need to know netmech
RtspServerConfig cfg;
cfg.local = {"0.0.0.0", 554};

auto srv = RtspServer::create(cfg, std::make_shared<MyAcceptor>());
if (auto ec = srv->start()) { /* port in use, etc. */ }

// With port 0, get the system-assigned port like this:
//   Endpoint bound = srv->local();
```

To connect out as a client: `RtspConnector::create({.remote = {"10.0.0.5", 554}}, handler)`;
once connected, the handler receives the session in `on_ready(sess)`.

The client side has one extra `on_ready` (send the first request there once the connection is ready):

```cpp
void on_ready(RtspSession& s) override {
    RequestBuilder b("OPTIONS", url);
    s.send_request(b);          // CSeq is assigned automatically
}
```

For a complete runnable example, see `example/rtsp_demo.cpp` (an in-process fake server + client that goes through DESCRIBE → SETUP → PLAY).

---

## Three Must-Know Constraints

### ① Sessions Are Created by the Library, Not by the Application

`RtspSession` is a plain class (it does not inherit any external interface). It is created by `RtspServer` /
`RtspConnector` when a connection becomes ready, and then handed to the application via `RtspHandler::on_ready(sess)`.
**There is no `RtspSession::create()` entry point** — nor can you wrap a "raw connection" yourself.

### ② Send the First Request in `on_ready`

Only after the session has been created and the underlying connection has been driven does the library call `on_ready`.
Before that, `send_request()` **cannot send anything** (the connection has not started reading or writing yet).
The client's "send OPTIONS as soon as connected" goes here:

```cpp
void on_ready(RtspSession& s) override {
    RequestBuilder b("OPTIONS", m_url);
    s.send_request(b);
}
```

### ③ Fields in Callbacks Are Borrowed Views

The `method` / `uri` / `headers` / `body` fields of `RtspRequest` / `RtspResponse` all point into the receive buffer and
**become invalid as soon as the callback returns**. Copy them yourself if you need to keep them:

```cpp
m_sdp.assign(reinterpret_cast<const char*>(resp.body.data()), resp.body.size());
```

---

## interleaved (`$` frames)

When RTP/RTCP is multiplexed onto RTSP's TCP connection, it is encapsulated with a 4-byte frame header:

```
$ | channel(1) | length(2, big-endian) | payload
```

Received frames go through `on_interleaved(channel, data, len)`. To distinguish RTP from RTCP:

```cpp
if (is_rtcp(data, len)) { /* RTCP */ } else { /* RTP */ }
```

Rule: the 2nd byte of RTP is `M(1)+PT(7)` (PT ≤ 127), whereas the RTCP PT is 200–204, occupying the full 8 bits.
**This applies to both devices that use two separate channels and those that multiplex onto a single channel.**

> ⚠️ **In interleaved mode, rtpmech's `RtpSession` does not apply** — it is bound to UDP.
> After receiving the raw bytes, the application calls `rtpmech::RtpPacket::parse()` itself, but there is no automatic RTCP / RTT / stats.

---

## Transport Header

```cpp
RtspTransport t;
parse_transport("RTP/AVP/TCP;unicast;interleaved=0-1", t);
// t.mode == TransportMode::interleaved, t.ch1 == 0, t.ch2 == 1
```

Supported forms:

| Form | Parse Result |
|---|---|
| `RTP/AVP;unicast;client_port=4588-4589;server_port=6256-6257` | UDP unicast, port pair |
| `RTP/AVP;multicast;destination=...;port=...;ttl=16` | UDP multicast |
| `RTP/AVP/TCP;interleaved=0-1` | two interleaved channels |
| `RTP/AVP/TCP;interleaved=0` | **ch2 = ch1 + 1** (RFC 2326 §12.39) |
| `...;ssrc=1234ABCD` | hex SSRC |

---

## Building

### Dependencies

- C++17 compiler
- CMake ≥ 3.16
- **netmech** (git submodule, a **link-time dependency**; headers are not needed — see below)

> **The public headers do not depend on netmech**: none of `include/rtspmech/*.hpp` contains `#include <netmech/...>`;
> endpoints use `rtspmech::Endpoint`. So compiling code against this library does not require adding netmech's headers to the include path.
> However, `librtspmech.a` calls netmech internally, so **`libnetmech.a` is still required at link time**
> (`find_package(rtspmech)` pulls it in automatically).
>
> picohttpparser is vendored and already **compiled into librtspmech.a**; it is no longer built as a separate library, nor are its headers installed.

### Linux / WSL

```bash
cmake -S . -B build-linux -DCMAKE_BUILD_TYPE=Release \
      -DRTSPMECH_NETMECH_DIR=/path/to/netmech
cmake --build build-linux -j$(nproc)
ctest --test-dir build-linux --output-on-failure
```

### aarch64 Cross-Compilation

```bash
cmake -S . -B build-aarch64 \
      -DCMAKE_TOOLCHAIN_FILE=cmake/aarch64-linux-gnu.cmake \
      -DRTSPMECH_NETMECH_DIR=/path/to/netmech
cmake --build build-aarch64 -j
```

### Example Dependency on rtpmech

`example/rtsp_server.cpp` (the streaming example) uses rtpmech's H.264 packer and by default looks in
`../rtpmech`; if it is not there, specify it explicitly:

```bash
cmake -S . -B build -DRTSPMECH_RTPMECH_DIR=/path/to/rtpmech
```

If it cannot be found, this example is **skipped** (the build does not fail) and the remaining targets are built as usual.

### Build Options

| Option | Default | Description |
|---|---|---|
| `RTSPMECH_BUILD_TESTS` | ON | Unit tests |
| `RTSPMECH_BUILD_EXAMPLES` | ON | `rtsp_demo` |
| `RTSPMECH_WARNINGS_AS_ERRORS` | OFF | For CI |

---

## Directory Structure

```
include/rtspmech/   Public headers
  span.hpp          Lightweight span
  endpoint.hpp      Endpoint (IP + port, does not pull in netmech)
  common.hpp        RtspErrc
  rtsp_transport.hpp Transport parsing + is_rtcp
  session.hpp       RtspSession / RtspHandler / Builder
  client.hpp        RtspClient (wraps common flows into a single step)
  server.hpp        RtspServer / RtspAcceptor
  connector.hpp     RtspConnector (client)
  rtspmech.hpp      Umbrella header

src/                Implementation (including internal headers framer / parser)
test/               Unit tests
example/            rtsp_demo
thirdparty/         picohttpparser (vendored)
docs/design/        High-level design
```

---

## Why picohttpparser Can Parse RTSP

It actually **cannot** — `parse_http_version` hard-codes a check for `HTTP/` (`picohttpparser.c:295-299`).

Fortunately, `RTSP` and `HTTP` are both 4 letters; before parsing, just replace `RTSP` with `HTTP` in place in the first line
(same length, zero copy). In requests `RTSP` is at the end of the line, and in responses at the start, so it searches within the first line.

---

## Related Projects

- [netmech](../netmech) — underlying networking library
- [rtpmech](../rtpmech) — RTP/RTCP protocol library

---

## Using in Other Projects (find_package)

Install netmech first, then rtspmech:

```bash
cmake -S ../netmech -B ../netmech/build && cmake --build ../netmech/build -j
cmake --install ../netmech/build

cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
cmake --install build                  # Default prefix: /usr/local on Linux
```

Then:

```cmake
find_package(rtspmech REQUIRED)
target_link_libraries(app PRIVATE rtspmech::rtspmech)
```

You **do not need to write** `librtspmech.a + libnetmech.a + pthread` by hand — the imported target carries them all.

Installed layout:

```
<prefix>/include/rtspmech/*.hpp                     # Only this library's headers
<prefix>/lib/librtspmech.a                          # picohttpparser already compiled in
<prefix>/lib/cmake/rtspmech/rtspmech{Config,ConfigVersion,Targets}.cmake
<prefix>/share/doc/rtspmech/LICENSE.picohttpparser  # Notice required by MIT
```

To control the number of io threads (default = number of CPU cores) or share one thread pool with other libraries in the same process:
`#include <netmech/common.hpp>` and call `netmech::initialize(n)` once, or use
`RtspServer::create_with_mechanism() / RtspConnector::create_with_mechanism()`.

---

## Acknowledgments

The implementation and documentation of this project were completed with the assistance of **DeepSeek-V4.1** — architecture decisions and acceptance are the author's responsibility;
see [AUTHORS.md](AUTHORS.md) for details.

---

## License

MIT, see [LICENSE](LICENSE).

## Shared Libraries and Runtime Injection

```bash
cmake -S . -B build-shared -DRTSPMECH_LIBRARY_TYPE=SHARED
```

- The public API is exported via `RTSPMECH_API` (Windows `dllexport/dllimport`; on Linux, hidden visibility
  + `-Wl,--exclude-libs,ALL` hides statically linked netmech / picohttpparser symbols);
- A SHARED build compiles netmech as a shared library too (`libnetmech.so` / `netmech.dll`):
  both sides must be on the same io runtime, otherwise the injected Runtime would be used across copies (explicitly forbidden by netmech;
  rtspmech's tests actually segfault). So when releasing, **ship the rtspmech and netmech shared libraries together**,
  and retain netmech's MIT license notice.

```cpp
#include <netmech/runtime.hpp>

netmech::Runtime::Options o;
o.io_threads = 2;                       // Decided by the application
auto rt = netmech::Runtime::create(o);

rtspmech::RtspServerConfig cfg;
cfg.local   = {"0.0.0.0", 554};
cfg.runtime = rt;                       // Supported by server / connector / client

auto srv = rtspmech::RtspServer::create(cfg, acceptor);
```

When `runtime` is not passed, behavior is the same as before (process-wide default runtime). For multiple modules in the same process, have netmech be shared in the form of a shared library (see netmech `docs/packaging.md`).
