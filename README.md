# Webserv

> C++98 · HTTP · POSIX sockets

An HTTP server built from sockets for the 42 curriculum. Follow a request from the listening socket through parsing, route selection, and response generation.

![An HTTP request. A parsed request is dispatched before a response is written.](docs/project-diagram.svg)

## Inside the server

| Component | What to read |
| --- | --- |
| Connection handling and configuration | [`sock2/`](sock2/) |
| HTTP request parsing | [`Request/`](Request/) |
| Response building and method dispatch | [`Response/`](Response/) |
| CGI handling | [`cgi/`](cgi/) |

The implementation includes static file handling, GET/POST/DELETE dispatch, and CGI execution. The [Makefile](Makefile) builds an executable named `Webserver`.

## Run locally

Use a Unix-like system with Make and a C++ compiler. Copy the example configuration and edit its filesystem paths for your machine. In particular, the original `root` entries point to directories from the development environment.

~~~bash
make
cp sock2/configfiles/config2.conf local.conf
# Set root and any CGI interpreter paths in local.conf before starting.
./Webserver local.conf
~~~

The sample listens on `127.0.0.1:10000`. Open a matching route on that address after adapting the config. [`myroot/`](myroot/) contains sample content that can be used as a document root.
