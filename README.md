# util-server

A small FastAPI server with a few HTTP utilities: MD5 hashing, UUID generation, a caching proxy and static file serving.

## Endpoints

| Endpoint | Description |
|---|---|
| `GET /` | Returns `Util Server running` |
| `GET /md5/{text}` or `GET /md5?text=` | MD5 hash of the text |
| `GET /uuid` | Random UUID (v4) |
| `GET /proxy?url=` | Fetches a URL and caches the response |
| `GET /all` | Shows the cache contents |
| `GET /clear` | Empties the cache |
| `GET /static/{file}` | Serves files from `tmp/` |

FastAPI also serves interactive API docs at `/docs`.

### `/uuid`

| Parameter | Default | Description |
|---|---|---|
| `key` | none | Return the same UUID for this key until the TTL expires |
| `ttl` | `604800` | Cache lifetime in seconds |

### `/proxy`

| Parameter | Default | Description |
|---|---|---|
| `url` | required | URL to fetch (URL-encoded) |
| `accept` | `*/*` | `Accept` header to send, also used as the response content type |
| `bearer` | none | Token to send as `Authorization: Bearer <token>` |
| `follow_redirects` | `true` | Whether to follow redirects |
| `ttl` | `604800` | Cache lifetime in seconds |

Only 2xx responses are cached. Limitations:

- Only UTF-8 text responses are supported, not binary content.
- The cache key is the URL alone, so `bearer` and `accept` are ignored when looking up a cached response.
- If the target returns a non-2xx status, the proxy responds with status 200 and an error message in the body.

### Examples

```sh
curl http://localhost:8000/md5/hello
curl "http://localhost:8000/uuid?key=foo&ttl=60"
curl "http://localhost:8000/proxy?url=https%3A%2F%2Fexample.com&accept=text%2Fhtml"
curl http://localhost:8000/static/foobar.txt
```

## Security

There is no authentication. Anyone who can reach the server can make requests through `/proxy`, read the cache and clear it. Bearer tokens passed to `/proxy` are written to the logs. Run it only on a trusted network.

## Running

Locally, with [uv](https://docs.astral.sh/uv/) and auto-reload:

```sh
uv run uvicorn app:app --reload
```

With Docker:

```sh
docker build -t util-server:latest .
docker compose up -d
```

The server listens on port 8000. Compose mounts `app.py` and `tmp/` into the container; run `docker restart util-server` after editing `app.py`.

## Configuration

Settings are in `cache_settings.py`:

- `cache_type`: `InMemoryCache` (default, lost on restart) or `RedisCache`
- `kwargs`: Redis host, port and database
- `ttl`: default cache lifetime in seconds (one week)

`docker-compose.yaml` does not include a Redis service, so you need to provide one to use `RedisCache`.

## Releases

Pushing a tag or publishing a release builds an image for amd64 and arm64 and pushes it to the GitHub Container Registry.
