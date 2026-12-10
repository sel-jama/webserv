# Webserv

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
