# hydronode-homeassistant

Home Assistant integration for HydroNode, distributed through HACS.

```bash
pip install -r tests/requirements_test.txt
python -m ruff check custom_components tests && python -m ruff format --check custom_components tests
python -m pytest -q
```

- A release is the version in `custom_components/hydronode/manifest.json`, an entry in `CHANGELOG.md` and a signed tag
  `vX.Y.Z` with a GitHub release. HACS shows it to users from there.
- CI also runs hassfest and the HACS check, every day, so it can turn red without a change here.
- Entity unique ids and event names are used in the automations of users. Do not rename them.
- The integration uses a personal access token: `/api/ha/v1/*` for discovery, polling and the WebSocket,
  `/api/data/v1/points/{id}/value` for writing.
- Commits are short, GPG-signed and without an AI trailer. Pull requests, merges and tags only when the maintainer asks.
