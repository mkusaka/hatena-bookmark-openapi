# Hatena Bookmark OpenAPI

Unofficial OpenAPI 3.0 specifications for Hatena Bookmark REST API and Hatena OAuth API.

## Specifications

| File | Description |
|------|-------------|
| [openapi.yaml](./openapi.yaml) | Hatena Bookmark REST API |
| [oauth.yaml](./oauth.yaml) | Hatena OAuth API |

## Hatena Bookmark REST API

API for managing bookmarks, entries, tags, and user information.

### Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/rest/1/my/bookmark` | Get bookmark information |
| POST | `/rest/1/my/bookmark` | Add or update a bookmark |
| DELETE | `/rest/1/my/bookmark` | Delete a bookmark |
| GET | `/rest/1/entry` | Get entry information |
| GET | `/rest/1/my/tags` | Get user tags |
| GET | `/rest/1/my` | Get user information |

### Base URL

```
https://bookmark.hatenaapis.com
```

## Hatena OAuth API

OAuth 1.0a authentication endpoints and application APIs.

### OAuth Flow Endpoints

| Method | Path | Server | Description |
|--------|------|--------|-------------|
| POST | `/oauth/initiate` | www.hatena.com | Get request token |
| GET | `/oauth/authorize` | www.hatena.ne.jp | User authorization |
| POST | `/oauth/token` | www.hatena.com | Get access token |

### Application API Endpoints

| Method | Path | Server | Description |
|--------|------|--------|-------------|
| GET | `/applications/my.json` | n.hatena.com | Get authenticated user info |
| POST | `/applications/start` | n.hatena.com | Notify application start |

### OAuth Scopes

| Scope | Description |
|-------|-------------|
| `read_public` | Read public information |
| `write_public` | Read, write, modify, and delete public information |
| `read_private` | Read private information |
| `write_private` | Read, write, modify, and delete private information |

## Development

### Prerequisites

- Node.js
- pnpm

### Setup

```bash
pnpm install
```

### Commands

```bash
# Lint all specifications
pnpm run lint

# Format all specifications
pnpm run format

# Lint individual specs
pnpm run lint:bookmark
pnpm run lint:oauth

# Format individual specs
pnpm run format:bookmark
pnpm run format:oauth
```

## Official Documentation

- [Hatena Bookmark REST API](https://developer.hatena.ne.jp/ja/documents/bookmark/apis/rest/)
- [Hatena OAuth](https://developer.hatena.ne.jp/ja/documents/auth/apis/oauth/)
- [Data Types](https://developer.hatena.ne.jp/ja/documents/bookmark/apis/rest/datatype/)

## License

MIT
