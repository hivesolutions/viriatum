# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

* Ready to run builds for Linux, macOS and Windows are now attached to every release
* The server now finds its modules, configuration and contents beside its own binary, so an unpacked build runs from anywhere
* Serving of applications of the more recent Python interface straight from the server - [#71](https://github.com/hivesolutions/viriatum/issues/71)
* The two Python interfaces are now served by a single module, which owns the interpreter - [#71](https://github.com/hivesolutions/viriatum/issues/71)
* Header compression for HTTP/2, built from scratch with no new dependency
* Framing, streams and flow control for HTTP/2
* Serving of requests over HTTP/2 in cleartext, without any negotiation
* Negotiation of HTTP/2 through the transport, which is what a browser uses
* Serving of the Python applications, the modules and the error pages over HTTP/2
* Setting that turns the cleartext form of HTTP/2 off
* Resources listed in a location are now promised to the client over HTTP/2 - [#50](https://github.com/hivesolutions/viriatum/issues/50)
* The order a client asks for now decides which stream writes first - [#50](https://github.com/hivesolutions/viriatum/issues/50)
* Build option that leaves HTTP/2 out for the smaller targets - [#50](https://github.com/hivesolutions/viriatum/issues/50)
* Conformance and interoperability of HTTP/2 are now measured on every change - [#50](https://github.com/hivesolutions/viriatum/issues/50)
* A stream of HTTP/2 now refuses what it is not allowed to receive at each point of its life - [#50](https://github.com/hivesolutions/viriatum/issues/50)
* Continuous integration now builds with clang 22 and gcc 16
* Continuous integration now fails when the code is not formatted as the project asks
* Continuous integration now measures the memory of the tree and fails when it gets worse
* Scalable vector versions of the web illustrations, logos and UI assets
* Serving performance is now measured against the reference servers on a schedule - [#49](https://github.com/hivesolutions/viriatum/issues/49)
* Setting that turns the line written for each request off - [#49](https://github.com/hivesolutions/viriatum/issues/49)
* Waiting on connections through kqueue on the systems that carry it - [#49](https://github.com/hivesolutions/viriatum/issues/49)
* The status page now names the mechanism the server is waiting through - [#49](https://github.com/hivesolutions/viriatum/issues/49)
* Test runs now report which tests left allocations behind them - [#49](https://github.com/hivesolutions/viriatum/issues/49)
* Reports of the serving measured against the reference servers, kept as documents - [#49](https://github.com/hivesolutions/viriatum/issues/49)
* Setting that turns the line written for each error that is answered off - [#77](https://github.com/hivesolutions/viriatum/issues/77)
* Continuous integration now fails on every run, rather than now and then, when a test reads memory that was never written

### Changed

* Handlers now serve a request without knowing which protocol delivered it
* Secure connections now refuse everything below TLS 1.2 and the weaker ciphers
* Web pages now adapt to the small screen of a phone, the file listing included
* Pages now use the scalable favicon whenever the browser supports it
* Illustrations, logos and the listing arrow are now served as vectors
* The recorded performance targets were replaced by numbers a run can reproduce - [#49](https://github.com/hivesolutions/viriatum/issues/49)
* Static files are now served considerably faster, ahead of the reference servers on the larger ones - [#49](https://github.com/hivesolutions/viriatum/issues/49)
* Files that are served are now kept open, so serving one again costs neither opening nor describing it - [#49](https://github.com/hivesolutions/viriatum/issues/49)
* The benchmark now holds every server to the number of processes the subject actually runs with - [#49](https://github.com/hivesolutions/viriatum/issues/49)
* The templates of the listing and of the error page are now parsed once and held, a page built out of one costs only its rendering - [#77](https://github.com/hivesolutions/viriatum/issues/77)
* Directory listings and error pages are now served considerably faster - [#77](https://github.com/hivesolutions/viriatum/issues/77)
* Telling a directory from a file now costs a single call into the kernel rather than three - [#77](https://github.com/hivesolutions/viriatum/issues/77)
* Pages built out of a template now allocate a fraction of what they did while being rendered - [#77](https://github.com/hivesolutions/viriatum/issues/77)
* The page of an error is now rendered once and held for as long as its template stands - [#77](https://github.com/hivesolutions/viriatum/issues/77)
* The listing of a directory is now held once built and served as it stands until an entry appears, goes away or is renamed, or four seconds pass - [#77](https://github.com/hivesolutions/viriatum/issues/77)
* The headers and the payload of a response now go out in a single call into the kernel, and a read that emptied the socket is no longer followed by one that comes back empty - [#77](https://github.com/hivesolutions/viriatum/issues/77)
* Listing a directory now describes every entry once rather than twice - [#77](https://github.com/hivesolutions/viriatum/issues/77)
* A request for a path now opens it straight away rather than describing it first, the opening telling a directory from a file that is not there - [#77](https://github.com/hivesolutions/viriatum/issues/77)
* Continuous integration no longer builds the CMake tree with gcc 11, whose Debian release is end of life
* The rendering of a template now reports what went wrong rather than leaving an empty page behind in silence - [#77](https://github.com/hivesolutions/viriatum/issues/77)
* Python 3.13 and 3.15 in the continuous integration pipeline
* Titles in the steps of the CI workflows
* Line endings of the files normalized to LF

### Fixed

* A connection that is kept alive no longer holds the bytes of every request it has served and copies them over again for each new one - [#77](https://github.com/hivesolutions/viriatum/issues/77)
* The condition of a template now reads the item its own tag names rather than always the entry of a listing - [#77](https://github.com/hivesolutions/viriatum/issues/77)
* A template that closes a tag on its very last character no longer loses that tag - [#77](https://github.com/hivesolutions/viriatum/issues/77)
* A template with a tag that misses its name or its parameters no longer brings the rendering down - [#77](https://github.com/hivesolutions/viriatum/issues/77)
* The listing of a directory under an address longer than a path is able to be no longer writes past its memory - [#77](https://github.com/hivesolutions/viriatum/issues/77)
* An entry of a listing that cannot be described is shown with no size and no moment rather than with whatever the memory held - [#77](https://github.com/hivesolutions/viriatum/issues/77)
* Interrupting a server no longer skips the shutdown that a Python application is told about - [#60](https://github.com/hivesolutions/viriatum/issues/60)
* Docker images of the PHP and full variants now build for the architecture of the machine instead of always amd64
* A file served over HTTP/2 is now closed once the response has been sent - [#50](https://github.com/hivesolutions/viriatum/issues/50)
* A client that narrows the window of a stream now receives what was held back - [#50](https://github.com/hivesolutions/viriatum/issues/50)
* A proxied request with large headers no longer corrupts the memory of the server
* The command that reports the information of the service no longer starts it
* Connections are now kept alive by default, throughput no longer collapses under load
* A client that closes a connection now still receives the reason the server gives for it
* The certificate that ships is accepted again by a current library
* The Xcode project builds again and includes every source file in the tree
* A window widened for a promised stream no longer takes the connection down
* Sorting a sequence no longer reads past the end of it
* Reading a configuration section no longer reads past the end of its name
* A service that fails to start no longer leaves its handlers behind
* The server no longer falls back on the slowest way of waiting on connections - [#49](https://github.com/hivesolutions/viriatum/issues/49)
* The banner of the startup no longer leaves out features the build actually has - [#49](https://github.com/hivesolutions/viriatum/issues/49)
* Static files are now served considerably faster - [#49](https://github.com/hivesolutions/viriatum/issues/49)
* A file that stops being readable while it is served no longer takes the server down - [#49](https://github.com/hivesolutions/viriatum/issues/49)
* A connection dropped while it still had work pending no longer takes the server down - [#49](https://github.com/hivesolutions/viriatum/issues/49)
* Decoding a dictionary no longer leaves a second one behind, nor ignores the kind that was asked for
* Bit streams and memory streams now release everything they take
* A secure connection is no longer dropped because of an error left behind by an earlier one - [#56](https://github.com/hivesolutions/viriatum/issues/56)
* The test run no longer hangs or fails on the runtime that does not deliver an interrupt reliably - [#60](https://github.com/hivesolutions/viriatum/issues/60)
* The PHP extension no longer loses the terminator of its table of functions
* A resource that disappears while it is being sent no longer leaves the connection unusable - [#49](https://github.com/hivesolutions/viriatum/issues/49)
* The benchmark now reports the memory, the processor time, the version and the kernel calls of the server it measured - [#49](https://github.com/hivesolutions/viriatum/issues/49)
* A discarded measurement no longer shows a tail or a comparison against the baseline - [#49](https://github.com/hivesolutions/viriatum/issues/49)
* The client that drives requests by hand runs again on a current Python - [#49](https://github.com/hivesolutions/viriatum/issues/49)
* The harness runs the workloads of the interfaces again on the systems that sign what they load - [#49](https://github.com/hivesolutions/viriatum/issues/49)
* The scheduled benchmark no longer fails when its proxying reference is built against the newest runtime
* The benchmark no longer sits idle for minutes each time it is done measuring its proxying reference
* Docker images of the PHP and full variants now carry PHP 8.5.12, which closes the two flaws that let a request run code on the interpreter (GHSA-w8hw-w9fx-j79w and GHSA-6wmf-4rv5-p3rp)
* The tests of the listing of a directory no longer fail now and then on the integration
* A PHP request for a script that cannot be opened is answered with an error again rather than bringing the whole server down - [#82](https://github.com/hivesolutions/viriatum/issues/82)
* The PHP module is found on the systems that keep its headers under a versioned directory, and is now part of the coverage report
* An interrupt of a server running a Python application is no longer lost now and then after the startup or shutdown of the application failed to be waited for
* Interrupting a server that runs an ASGI application no longer leaves its event loop half way through, which crashed the process now and then on Windows - [#88](https://github.com/hivesolutions/viriatum/issues/88)

## [0.5.0] - 2026-08-28

### Added

* AI-upscaled 2x variants of the legacy web illustrations and UI assets
* Tests can now be listed, filtered by name and selected by tag from the command line - [#45](https://github.com/hivesolutions/viriatum/issues/45)
* Test results can now be reported as TAP, JUnit XML or a Markdown summary - [#45](https://github.com/hivesolutions/viriatum/issues/45)
* Tests can now declare setup and teardown fixtures and run over a table of cases - [#45](https://github.com/hivesolutions/viriatum/issues/45)
* Tests can now be marked as skipped or as expected failures - [#45](https://github.com/hivesolutions/viriatum/issues/45)
* Assertions now report the values that took part in the comparison that failed - [#45](https://github.com/hivesolutions/viriatum/issues/45)
* Test runs now list the tests that took the longest to complete - [#45](https://github.com/hivesolutions/viriatum/issues/45)
* Coverage reports can now be produced with gcc in addition to clang - [#45](https://github.com/hivesolutions/viriatum/issues/45)

### Changed

* Improved the rendering of the legacy 2x Steamfire logo
* Web pages now select 2x image assets on high-density displays
* Coverage now measures the whole codebase, modules included, instead of a small part of it - [#45](https://github.com/hivesolutions/viriatum/issues/45)

### Fixed

* Keyboard interrupt now stops a server that is running an ASGI application
* Coverage runs no longer pass silently when the result is below the required threshold - [#45](https://github.com/hivesolutions/viriatum/issues/45)
* Test structures are no longer leaked when a test fails before reaching its cleanup - [#45](https://github.com/hivesolutions/viriatum/issues/45)

## [0.4.0] - 2026-08-28

### Added

* Server can now be imported from Python to serve an ASGI application, covering the HTTP, lifespan and WebSocket scopes - [#42](https://github.com/hivesolutions/viriatum/issues/42)
* Support for both versions of the ASGI interface, the version is detected from the shape of the application - [#42](https://github.com/hivesolutions/viriatum/issues/42)
* Continuous integration workflow publishing the Python package to PyPI, with wheels for Linux, macOS and Windows
* Response bodies of ASGI applications are streamed as they are produced instead of being held in memory - [#42](https://github.com/hivesolutions/viriatum/issues/42)
* WebSocket support in the core server, including the handshake and the framing of messages - [#42](https://github.com/hivesolutions/viriatum/issues/42)
* Coverage script and continuous integration job reporting the coverage of the test suites - [#42](https://github.com/hivesolutions/viriatum/issues/42)
* Server can now be imported from Python to serve a WSGI application on its own event loop - [#39](https://github.com/hivesolutions/viriatum/issues/39)
* Continuous integration job building and testing the Python package on Linux, macOS and Windows - [#39](https://github.com/hivesolutions/viriatum/issues/39)
* Core server can now be built as a shared or static library, so it can be embedded in another program - [#39](https://github.com/hivesolutions/viriatum/issues/39)
* Python module introspection methods: `connections()`, `connections_l()`, `connection_info()`, and `uptime()` for runtime server state inspection
* Python module constants (`NAME`, `VERSION`, `PLATFORM`, `FLAGS`, `MODULES`, `DESCRIPTION`, `COMPILER`, `COMPILER_VERSION`, `COMPILATION_DATE`, `COMPILATION_TIME`, `COMPILATION_FLAGS`) exposed via `viriatum_wsgi` module
* Enhanced handler.wsgi and handler.lua demo pages with server info (engine, version, platform, compiler, uptime, connections)
* Path traversal validation (`is_path_safe`) in `viriatum_commons/util/string_util.h`
* Unit test `test_is_path_safe` covering traversal detection and false positive avoidance
* Dedicated `handler_file_test.c` with tests for file handler context, URL parsing, header fields, and header values
* Warning-level logging for HTTP errors in `write_http_error_a` and dispatch handler 500 responses
* Request path included in dispatch error log messages for easier debugging
* Module load logging at startup using `V_PRINT_F` showing module name, version and path
* `debug_options_service` function dumping every `service_options_t` field, one per line, at debug level to show which value won across the default, file and command-line option layers
* `--wwwroot=<path>` command-line option overriding the root directory from which static files are served, taking precedence over the compile-time default and the `[general] www_root` configuration entry
* GitHub Actions workflows (`.github/workflows/dockerx.yml` and `dockerx-build.yml`) building and pushing `hivesolutions/viriatum` images for `Dockerfile`, `Dockerfile.php` and `Dockerfile.all` to Docker Hub, with multi-arch (386, amd64, armv7, arm64) on the core image and amd64-only on the php/all variants
* OCI image labels (`org.opencontainers.image.{title,description,source,url,vendor,licenses}`) in all three Dockerfiles, linking the published images back to the GitHub repo and declaring Apache-2.0 licensing for Docker Hub / Docker Scout metadata
* Multi-stage Docker builds for both `Dockerfile` (11 MB) and `Dockerfile.php` (22 MB)
* `Dockerfile.all` with all 5 modules (diag, gif, lua, php, wsgi) using 4-stage multi-stage build (112 MB)
* SSL support enabled in `Dockerfile` and `Dockerfile.php` builds
* Documentation for `upgrade` and `context` fields in `http_parser_t`
* Compilation flags shown in startup banner (e.g. `[nts ipv6 pcre]`)
* Regression test for dispatch handler context lifecycle on keep-alive connections
* Warning-level logging in mod_lua, mod_php, and mod_python for 500 errors with request context
* Line-buffered stdout/stderr via `setvbuf` to ensure log output is visible when piped (e.g. Docker)
* `absolute_path_file` function in `viriatum_commons/io/file.c` for resolving relative paths to absolute (`realpath` on Unix, `_fullpath` on Windows)
* Pre-resolved `contents_path`, `resources_path` and `modules_path` fields in `service_options_t` computed once at startup
* Unit tests for `normalize_path`, `join_path_file`, and `absolute_path_file`
* `VIRIATUM_PATH_SEPARATOR` and `VIRIATUM_PATH_SEPARATOR_C` constants for platform-native path separators
* CMake pass-through of effective C flags to `CFLAGS` preprocessor define for runtime banner display
* `V_PRINT_C` and `V_PRINT_CF` color-aware print macros for optional ANSI color output
* Colored test output: green for `ok`, red for `not ok` and hex comparison failures, colored summary line
* CRC32 unit test with proper assertions for multiple test vectors (`Hello World`, empty string, `abc`, `a`)
* `.clang-format` configuration for consistent C code formatting across the codebase

### Changed

* Applied `black` across all Python sources and the examples in the documentation
* Zig example is now built with a newer Zig release, restoring the macOS build - [#39](https://github.com/hivesolutions/viriatum/issues/39)
* Renamed `logging_use_color` to `use_color_logging` and `logging_print_date` to `print_date_logging`
* Upgraded mod_python from Python 2.7 to Python 3 (PyGILState API, modern embed workflow)
* Upgraded mod_php from PHP 5.6 to PHP 8.x (libphp.so, updated header paths)
* `Dockerfile.all` rewritten: uses Alpine system packages (python3-dev, php84-embed, lua5.1-dev) instead of building Python 2.7 and PHP 5.6 from source
* `Dockerfile.php` updated from PHP 5.6 source build to php84-embed Alpine package
* Static `file_path` buffers in mod_lua and mod_python handler structs (eliminates MALLOC/FREE for path strings)
* ASCII art banner and runtime diagnostics in handler.lua, handler.wsgi, and phpinfo page
* Module documentation in README updated for Python 3, PHP 8, and modern package managers
* Autoconf m4 macros modernized: mod_php detects `libphp` (PHP 8+), mod_python auto-detects Python 3 via `python3-config`, mod_lua tries multiple library names across distros
* Header detection in m4 switched from `AC_CHECK_HEADERS` to `AC_COMPILE_IFELSE` for PHP, Python, and Lua (fixes false negatives with complex headers)
* Added `www_root` configuration option to override the compile-time web root for file serving
* Migrated from Conan 1 to Conan 2 across all CMake CI jobs (GCC, Windows, macOS)
* Updated `conanfile.txt` generators from `cmake` to `CMakeToolchain` and `CMakeDeps`
* Removed Conan 1 specific `conanbuildinfo.cmake` integration from `CMakeLists.txt`
* Bumped `cmake_minimum_required` from 3.0.0 to 3.5.0
* Enabled `CMAKE_BUILD_TYPE=Release` for Linux and macOS CMake CI builds
* Applied `clang-format` across all C source and header files for consistent code style

### Fixed

* Server no longer crashes when responses complete while the connection is being polled
* Response envelope is no longer truncated when the application sets a large number of headers
* Requests whose payload exceeds the maximum allowed size are refused instead of being handed over truncated
* Responses that carry no payload are no longer sent without their envelope
* Absolute path resolution no longer aborts the process on optimized Linux builds - [#39](https://github.com/hivesolutions/viriatum/issues/39)
* Server no longer crashes on startup when no configuration file is present - [#39](https://github.com/hivesolutions/viriatum/issues/39)
* Stopping or releasing a server that was never started is now safe - [#39](https://github.com/hivesolutions/viriatum/issues/39)
* Worker count is no longer read from an unset value and is capped to the supported maximum - [#39](https://github.com/hivesolutions/viriatum/issues/39)
* Fixed ~150 spelling errors in comments across the entire codebase (`durring` → `during`, `reponse` → `response`, `usefull` → `useful`, `writen` → `written`, `completly` → `completely`, `ammount` → `amount`, `arround` → `around`, `scoket` → `socket`, etc.)
* Fixed mod_php failing to load in `Dockerfile.all` due to missing `libphp.so` symlink in the runtime stage
* Fixed SHA1 producing wrong digests on ARM64 (macOS Apple Silicon) due to incorrect big-endian classification of AArch64 in `cpu.h` — ARM64 is little-endian
* Fixed SHA1 strict aliasing violation in `_transform_sha1` by copying buffer into a local union via `memcpy`
* Replaced deprecated `Py_SetProgramName`/`Py_Initialize` with `PyConfig` API in mod_python (fixes Python 3.11+ deprecation warning)
* Fixed `DESCRIPTION` module constant in mod_python pointing to `compiler` field instead of `description`
* Fixed Python object reference leaks in `wsgi_connections_l` and `wsgi_connection_info` (missing `Py_DECREF` after `PyDict_SetItemString`)
* Reject URLs containing `..` path traversal sequences in file handler to prevent access outside the web root
* Fixed leaked `#pragma pack(1)` in `stream_torrent.h` causing struct alignment mismatches across compilation units
* Fixed potential memory leak of dispatch handler path context on early connection close
* Fixed IPv6 autodetection failing with GCC 15 (C23) due to `void main` and missing `arpa/inet.h` in m4 network checks
* Fixed double-free of `http_parser->context` in dispatch handler unset causing server hang on keep-alive connections
* File and proxy handler unsets now NULL `http_parser->context` after freeing to prevent dangling pointers
* PHP and Python module handler unsets now NULL `http_parser->context` after freeing
* Fixed `REQUEST_URI` length using path size instead of full URL size in mod_php handler
* Connection info page now shows "not found" message instead of empty fields for closed connections
* Fixed `setvbuf` crash on Windows/MSVC by using `_IONBF` (unbuffered) instead of `_IOLBF` which rejects size 0
* Fixed error and directory listing templates not respecting `www_root` config (was using compile-time resources path)
* Fixed multiple Python C API reference leaks in mod_python on error paths (handler, extension, entry)
* Fixed missing GIL release on type-error path in mod_python response data callback
* Fixed `zend_string` memory leak in mod_php INI entry setup (missing `zend_string_release`)
* Fixed `normalize_path` to use platform-native separators (`\` on Windows, `/` on Unix)
* Fixed `join_path_file` to use platform-native path separator instead of hardcoded `/`
* Fixed relative path resolution in service options causing mod_php to fail when working directory differs from server root
* Fixed mod_php global variable declarations missing `extern` in header (link error with `-fno-common`)
