# myHttpServer — HTTP/1.1 server whose request handling lives in runtime-loaded modules

[![Part of Old-School-Projects](https://img.shields.io/badge/Part_of-Old--School--Projects-24292e?style=for-the-badge&logo=github&logoColor=white)](https://github.com/AntoinePoisson/Old-School-Projects)
[![Live site](https://img.shields.io/badge/Live-back--in--school.jasd.co-0969da?style=for-the-badge)](https://back-in-school.jasd.co)

A multi-threaded HTTP/HTTPS server written in C++17 on top of Boost.Asio and OpenSSL. The core
owns only sockets, threads and a request queue: protocol parsing, TLS, static file serving and
CGI all live in shared libraries opened with `dlopen` at startup. Editing the configuration or
replacing a `.so` on disk rebuilds the server in place, without stopping the process.

> Historical project, written in 2021 during the third year at Epitech, preserved as it was.
> The subject was named "Zia" — the C++ namespace still carries that name.

## Architecture

```
                          ┌──────────────── config.json ◀── FileWatcher thread (333 ms)
                          ▼                                        │ change → tear down & rebuild
  accept ──▶ ServerNetwork ──▶ one thread per client ──▶ request queue ──▶ pipeline thread ──▶ write
             (1 io_context     ConnectionWrapper: plain    (mutex)         every IHandler in
              per listener)    or TLS, then IParser                        config order
```

The design decision worth naming: **a module does not declare what it is**. The loader calls
`dlsym` for `createConnectionWrapper`, `createHandler`, `createLogger` and `createParser` in
turn, and the first symbol that resolves determines the module's role. Configuration supplies
paths, never types.

Two consequences of the threading model are deliberate and visible in the code: parsing is
parallel (one thread per connection) while handling is not (a single pipeline thread drains the
queue), and reload is a full teardown of the `Core` object inside a `do/while` in `main` rather
than a hot swap of individual modules.

| Module | Kind | Responsibility |
|---|---|---|
| `connection_wrapper` | IConnectionWrapper | Wraps the raw socket, plain or OpenSSL, per listener |
| `parser` | IParser | HTTP/1.1 request parsing, emits requests into the core queue |
| `html_handler` | IHandler | Serves `.html`, `.css`, `.js` |
| `png_handler` | IHandler | Serves `.png`, `.jpg`, `.gif` |
| `php_cgi` | IHandler | Forks `php-cgi`, parses CGI headers back from the pipe |
| `file_explorer` | IHandler | Generates an HTML directory index |
| `head_request_handler` | IHandler | Strips the body from `HEAD` responses |
| `post_request_handler` | IHandler | Writes the request body to the target file |
| `delete_request_handler` | IHandler | Removes the target file |

`modules/handler/` and `modules/logger/` are the empty templates the API ships with; both
factories return `nullptr` and neither ends up loaded.

## Features

**HTTP/1.1 parsing.** `GET`, `HEAD`, `POST` and `DELETE`, request-line and header validation,
query arguments, `Content-Length` bodies and `Transfer-Encoding: chunked`. Malformed or
unsupported input is answered with 400, 411, 501 or 505; the response serialiser knows 41 status
codes. A client that sends nothing within 5 seconds gets a 408 and is dropped.

**TLS.** Any listener marked `"secure": true` in the configuration gets its socket wrapped in an
OpenSSL session — `SSL_accept`, `SSL_read`, `SSL_write` — reading `cert.pem` and `key.pem` from
the repository root. `run.sh` generates a self-signed pair if they are missing.

**Live reload.** A watcher thread walks the tree every 333 ms comparing write timestamps. When
the configuration file or any `.so` it references changes, the core is destroyed and rebuilt
from the new configuration; the process never exits, so listeners come back on their own.

**Several listeners at once.** Each entry under `"servers"` carries its own address, port, log
file and TLS flag, and runs on its own `io_context` and thread.

**Path-based access control.** `resources/pages/.htaccess` lists paths that the file-serving
handlers answer with 403 before touching the filesystem.

## Build

Linux, CMake ≥ 3.10, a C++17 compiler, and **Conan 1.x** — the build uses `conanbuildinfo.cmake`
and `conan_basic_setup()`, which Conan 2 removed. Dependencies are Boost 1.71, OpenSSL 1.1.1,
nlohmann_json 3.9, zlib, bzip2 and zstd.

```sh
git clone https://github.com/AntoinePoisson/myHttpServer.git
cd myHttpServer
./run.sh build                         # conan install + cmake + make, into build/
./build/bin/myhttpserver ./config.json # config path is optional, defaults to ./config.json
```

`run.sh` also takes `re`, `clean`, `fclean`, `debug` (under valgrind), `docker` and `tests`; run
it with `--help` for the full list. `tests/client.sh <ip> <port>` pipes `tests/request.txt`
through netcat, which is how the server was exercised by hand.

Building it today needs one adjustment: `run.sh` and the `Dockerfile` register Conan remotes on
`api.bintray.com`, which was shut down in 2021. Point Conan at `conancenter` instead, and expect
to relax the pinned dependency versions — several of those revisions are no longer published.

## Scope

Deliberately not a general-purpose server. It targets Linux only: the module loader is compiled
behind `#ifdef __linux__`, and the Windows branch that CMake still builds returns null from
every function, so no module can load there. Concurrency stops at the request queue — one thread
runs every handler for every request — and a compile-time constant caps concurrent clients at 6.
The gtest target exists and contains no test cases; correctness was checked by hand against real
clients. The API defines a logger module kind that this implementation never loads: logging goes
through a built-in file logger instead.

## Context

Individual project, third year at Epitech, 2021. The module API was a specification shared
across the whole promotion rather than something chosen here, which explains its shape and one
detail in particular: `IResponse` offers no way to enumerate the headers a handler has set, so
the serialiser retrieves them all through a sentinel header key defined in `sources/Zia.hpp`.
That specification is kept unedited in [`docs/api.md`](docs/api.md); it describes the common
API, not this implementation, and the two diagrams it links to live in another team's repository.

The code is preserved as it was written, including its rough edges. Only the project name (Zappy) was touched since.

## License

MIT — see [LICENSE](LICENSE).