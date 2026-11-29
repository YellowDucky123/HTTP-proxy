# HTTP-proxy

A multi-threaded HTTP/1.1 forward proxy written in C on raw POSIX sockets, with an LRU response cache and HTTPS tunnelling through `CONNECT`. No HTTP libraries are used: request parsing, header rewriting, message framing and caching are all done by hand.

## Features

- **One thread per client** (`pthreads`), so a slow client or origin server doesn't block the others.
- **Persistent connections.** Honours `Connection` / `Proxy-Connection: keep-alive` and serves several requests on one client connection. Idle connections are closed after a configurable timeout (`select()` on a non-blocking socket).
- **GET, HEAD and POST forwarding.** Rewrites the absolute-form request target (`GET http://host/path`) into origin form (`GET /path`) and resolves the origin with `getaddrinfo`. It also sets the `Host`, `Connection` and `Via` headers.
- **Response framing.** Handles `Content-Length` bodies, chunked `Transfer-Encoding`, and responses that have no body (HEAD, 204, 304).
- **HTTPS via `CONNECT`.** Opens a TCP tunnel to port 443 and relays bytes both ways with `select()` until either side closes. Other ports get a `400 Bad Request`.
- **LRU cache for GET responses.** A hash table for lookups plus a doubly linked list for recency, so lookups, inserts and evictions are O(1). It enforces both a total cache size and a per-object size limit. Cache keys are normalised (lower-case host, default `:80` dropped), so equivalent URLs share an entry. Access is guarded by a mutex.
- **Access log.** Each request is logged with its status, size and cache result (`H` hit, `M` miss, `-` not cacheable).

## Layout

```
ass/
  proxy.c          entry point: listen, accept, one thread per client, cache lookup
  connection.c/.h  forwarding to the origin, response parsing, chunked bodies, CONNECT tunnel
  util.c/.h        socket setup, header parsing, send/recv helpers, logging
  linkedlist.c/.h  header-field list
  cache/
    cache.c/.h     LRU cache: size limits, eviction, key normalisation
    ht.c/.h        hash table (key -> list node)
    dll.c/.h       doubly linked list (recency order)
server.py          tiny local origin server for testing
test.py            sends a request through the proxy with `requests`
```

## Build and run

Linux, with `gcc` and `make`:

```bash
cd ass
make
./proxy <port> <timeout_seconds> <max_object_size_bytes> <max_cache_size_bytes>
# e.g.
./proxy 50123 10 1048576 10485760
```

Then point a client at it:

```bash
curl -x http://127.0.0.1:50123 http://example.com/        # plain HTTP, cached on repeat
curl -x http://127.0.0.1:50123 https://example.com/       # HTTPS through a CONNECT tunnel
python3 server.py                                        # optional local origin on :8000
python3 test.py                                          # set MY_PROXY_PORT first
```

## Known limitations

- IPv4 only.
- The request and response headers must each arrive within a single `recv` buffer.
- Chunked responses are read until the origin closes the connection rather than by parsing the chunk sizes.
- `CONNECT` is limited to port 443 on purpose.
- Logging is verbose and meant for debugging.

Written as a university computer networks project.
