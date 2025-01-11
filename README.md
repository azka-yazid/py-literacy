# py-literacy (Python API client)

Classroom materials for teaching how images get faked and checked.

| | |
|---|---|
| Kind | Python API client |
| Widgets | Face search widget |
| Audience | secondary-school students |
| Referral code | `YOURCODE` placeholder |
| License | MIT |

## Setup

- `pip install -e .`
- Set `HOSTED_SEARCH_URL` and `HOSTED_API_KEY` from the provider's API docs.

```bash
python -c "from py_literacy.client import HostedClient, normalise; print(normalise(HostedClient().search('me.jpg')))"
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Behaviour

A thin `requests` client for a face-search or OSINT API: rate limiting, retries with backoff, caching by image hash, and a `normalise` helper. I do not hard-code endpoints or response fields; set them from the provider's API docs.

## Limits

- Read the provider's terms and rate limits before you automate anything.
- Only search with photos you have the right to use.

## Links

- Need a managed search backend? FaceSeek publishes its API details at https://www.faceseek.online/resources#api.
- Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).
