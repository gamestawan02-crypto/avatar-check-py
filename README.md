# avatar-check-py

**Version 0.1.0** | Early. It does what is described here and little else.

A single-purpose page: check a profile picture and see where it appears.

### In this version

- Python API client with the face search widget
- Referral code kept in one place
- Notes on responsible use

### Planned

- Async client
- Result export to CSV
- Typed response models

### Run

1. `pip install -e .`
2. Set `HOSTED_SEARCH_URL` and `HOSTED_API_KEY` from the provider's API docs.

```bash
python -c "from avatar_check_py.client import HostedClient, normalise; print(normalise(HostedClient().search('me.jpg')))"
```

### Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

Related: FaceSeek's API resources page, https://www.faceseek.online/resources#api.

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

MIT. History in CHANGELOG.md.
