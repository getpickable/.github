# Contributing to Pickable

Bug reports, wrong verdicts and small fixes are welcome.

## Where to open an issue

| About | Repository |
| --- | --- |
| The GitHub Action | [agent-readiness-action](https://github.com/getpickable/agent-readiness-action/issues) |
| The CLI, a check result, the plugin or a client template | [plugins](https://github.com/getpickable/plugins/issues) |
| A security problem | Email yunus@pickable.dev ([security policy](https://github.com/getpickable/.github/blob/main/SECURITY.md)) |

If a check reported something your site or server does not do, use the **Wrong verdict** form. The rule id
(`PCK-...`) and the response that misled the check are what we need to fix it.

## Pull requests

1. For anything larger than a small fix, open an issue first so we can agree on the approach.
2. Keep one change per pull request, and add a test when behavior changes.
3. Run the repository's tests before you push:
   - `agent-readiness-action`: `python3 -m unittest discover tests -v`
   - `plugins`: `python3 tests/validate.py`
4. Say what you ran and what happened.

Two things are copied in from the Pickable release process, so a pull request cannot change them directly. Open an
issue instead:

- `vendor/pickable.pyz` in `agent-readiness-action`
- `README.md`, `plugins/`, `clients/` and `registry/` in `plugins`

## License

Contributions are licensed under the repository's license (Apache-2.0).
By taking part you agree to the [code of conduct](https://github.com/getpickable/.github/blob/main/CODE_OF_CONDUCT.md).
