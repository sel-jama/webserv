# Webserv

[Follow a GET request](#follow-a-get-request) · [Serve a local directory](#serve-a-local-directory) · [Architecture and connection lifecycle](#architecture-and-connection-lifecycle) · [Technology and source layout](#technology-and-source-layout) · [Configuration and verification](#configuration-and-verification)

A C++98 HTTP server built on POSIX sockets. The project includes request parsing, configuration-based routing, static file responses, CGI execution, and GET, POST, and DELETE handling.

## Follow a GET request

| At the server | Implementation |
| --- | --- |
| Accept a connection and read the client’s bytes | [Socket infrastructure](sock2/src/) |
| Interpret the request line and headers | [Request parser](Request/ParseRequest.cpp) |
| Decide how to handle the method and build a reply | [Method dispatch](Response/Method.cpp) · [Response](Response/Response.cpp) |
| Execute a configured CGI handler when the route requires it | [CGI handling](cgi/handleCgi.cpp) |

## Serve a local directory

1. On a Unix-like system with Make and a C++ compiler, run `make`.
2. Copy [config2.conf](sock2/configfiles/config2.conf) to `local.conf`. Replace the machine-specific document roots and any CGI interpreter paths. [myroot/](myroot/) contains sample site files.
3. Start the case-sensitive executable and inspect the response from a route you configured.

~~~sh
./Webserver local.conf
~~~

In a second terminal, run `curl -i http://127.0.0.1:10000/` if you kept the sample listener. The `-i` flag shows the status line and response headers alongside the body.

## Architecture and connection lifecycle

~~~mermaid
flowchart TD
    S["Configured listening sockets"] --> E["select readiness loop"]
    E --> A["Accept or resume a client"]
    A --> P["Parse request and select location"]
    P --> M{"Request method"}
    M --> F["File or directory response"]
    M --> C["CGI child process"]
    F --> W["Write response to client"]
    C --> W
    W --> E
~~~

The server constructs a collection of listening endpoints from configuration tokens. Each socket is set nonblocking before binding and listening. The infrastructure maintains read and write descriptor sets, copies them for each `select` call, and checks client timeouts when the wait expires. This keeps connection readiness in one event loop rather than assigning a thread to every client.

### HTTP and filesystem handling

The request object carries parsed headers, the method, the path, status information, and the matched location. Response handling checks the filesystem and distinguishes files from directories. A directory can resolve to a configured index or an autoindex listing. Permission and file errors feed status-code handling. [Request representation](Request/Request.hpp) · [Filesystem responses](Response/Method.cpp)

CGI uses `fork` and `execve` with an interpreter selected by file extension. Environment construction passes request metadata such as the query string and cookies. The child redirects output to a temporary file. The parent checks completion with `waitpid(..., WNOHANG)` and kills a child that exceeds the CGI timeout. The response parser supplies content headers when script output lacks a usable header section. [CGI implementation](cgi/handleCgi.cpp)

## Technology and source layout

| Area | Files |
| --- | --- |
| C++98 build and MIME lookup data | [Makefile](Makefile), [MIME.conf](MIME.conf) |
| Configuration and socket readiness | [sock2/src/](sock2/src/) |
| Request parsing and state | [Request/](Request/) |
| Method dispatch and response assembly | [Response/](Response/) |
| POST and DELETE operations | [post/](post/) |
| CGI and error documents | [cgi/](cgi/), [error/](error/) |

## Configuration and verification

The sample includes `listen`, `server_name`, `client_max_body_size`, and location settings. Paths belong to the original development environment. Adapt them before testing, including upload directories and interpreter executables.

After starting with your local configuration, request a known static file with `curl -i`. Check its status, headers, and body against the file. Then request a missing path to exercise error handling. POST, DELETE, and CGI checks depend on the methods and paths enabled in that location. This server is an implementation of core HTTP mechanisms with repository-specific behavior, so deployment suitability requires additional protocol and failure testing.
