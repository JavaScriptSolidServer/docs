---
sidebar_position: 4
title: ETags and Conditional Requests
description: How JSS versions resources and handles If-Match, If-None-Match and If-Range
---

# ETags and Conditional Requests

Every resource JSS serves has an `ETag`: a short version tag that changes when
the resource changes. Clients use it to avoid lost updates and to revalidate
caches.

## What a tag stands for

- **Files**: built from the file's inode, size, and modification and change
  times. Any write gives a new tag, including a same-size replacement or a
  restore that keeps the old modification time (`cp -p`, `rsync -a`).
- **Folder listings** (from v0.0.236): built from what the listing shows, meaning
  each visible item's name, kind, size and modified time. Editing a file in a
  folder changes the folder's tag; internal hidden files don't.
- **Folders with an `index.html`**: the `index.html` file's tag.

Tags are strong (no `W/` prefix).

## Views

[JSON-LD is canonical](./json-ld-first). Other formats are views of the same
stored resource:

| View | Tag |
|---|---|
| Stored JSON-LD (or the file itself) | `"abc123"` |
| HTML data browser (mashlib) | `"abc123-html"` |

Writes accept the tag of any view, so a client that read the HTML view can
write back with the tag it was given.

## Conditional requests

| Header | On | Result |
|---|---|---|
| `If-None-Match: <tag>` | GET, HEAD | `304 Not Modified` if unchanged |
| `If-Match: <tag>` | PUT, PATCH, DELETE | `412` if the resource changed (or doesn't exist) |
| `If-Match: *` | PUT, PATCH, DELETE | `412` if the resource doesn't exist |
| `If-None-Match: *` | PUT, PATCH | `412` if the resource already exists (create only) |
| `If-Range: <tag>` with `Range` | GET | the requested part if unchanged, otherwise the whole file |

Conditional writes are atomic: the check and the write happen under one lock,
so two clients holding the same tag can't both succeed.

`If-Match` also accepts a weakened copy of a current tag (`W/"abc123"`).
Proxies such as nginx with gzip can weaken tags on the way, and refusing those
writes would break clients for nothing.

## Example: safe update

```bash
# Get the current ETag
ETAG=$(curl -sI http://localhost:3000/alice/public/data.json | grep -i '^etag' | cut -d' ' -f2 | tr -d '\r')

# Update only if nobody changed it since
curl -X PUT http://localhost:3000/alice/public/data.json \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/ld+json" \
  -H "If-Match: $ETAG" \
  -d '{"@id": "#data", "http://schema.org/name": "Updated"}'
# 204 if unchanged, 412 if someone else wrote first
```

## Notes

- PUT responses don't include an `ETag` when JSS converts the upload (for
  example Turtle stored as JSON-LD). Fetch the resource to get its new tag.
- Files edited directly on disk get new tags on the next request.
