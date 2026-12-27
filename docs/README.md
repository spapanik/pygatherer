# pygatherer: unofficial python API for the gatherer

[![build][build_badge]][build_url]
[![lint][lint_badge]][lint_url]
[![tests][tests_badge]][tests_url]
[![license][licence_badge]][licence_url]
[![codecov][codecov_badge]][codecov_url]
[![readthedocs][readthedocs_badge]][readthedocs_url]
[![pypi][pypi_badge]][pypi_url]
[![downloads][pepy_badge]][pepy_url]
[![build automation: yam][yam_badge]][yam_url]
[![Lint: ruff][ruff_badge]][ruff_url]

`pygatherer` is an unofficial python API for the gatherer.

## Installation

`pygatherer` requires Python 3.11 or higher.

Install it with [uv]:

```console
$ uv pip install pygatherer
```

Or with pip:

```console
$ pip install pygatherer
```

See the [installation guide] for more options.

## Usage

Fetch a card by its Gatherer multiverse ID using `get_card_by_id`:

```python
from pygatherer.cards import get_card_by_id

try:
    card = get_card_by_id(382866)
except ValueError as err:
    print(f"Could not fetch card: {err}")
else:
    print(card.name)
    print(card.types)
    print(card.expansion)
    print(card.rules)
```

`get_card_by_id` returns a frozen `Card` dataclass with fields `name`, `cost`,
`color_indicator`, `subtypes`, `types`, `supertypes`, `expansion`, `image_url`,
`power`, `loyalty`, `toughness`, `rules`, and `multiverse_id`.

`get_card_by_id` raises a `ValueError` if no card with the given `multiverse_id`
exists or if the Gatherer endpoint returns an HTTP 3xx+ redirect or error
response (requests are made with `allow_redirects=False`).

## Links

- [Documentation]
- [Changelog]

[build_badge]: https://github.com/spapanik/pygatherer/actions/workflows/build.yml/badge.svg
[build_url]: https://github.com/spapanik/pygatherer/actions/workflows/build.yml
[lint_badge]: https://github.com/spapanik/pygatherer/actions/workflows/lint.yml/badge.svg
[lint_url]: https://github.com/spapanik/pygatherer/actions/workflows/lint.yml
[tests_badge]: https://github.com/spapanik/pygatherer/actions/workflows/tests.yml/badge.svg
[tests_url]: https://github.com/spapanik/pygatherer/actions/workflows/tests.yml
[licence_badge]: https://img.shields.io/pypi/l/pygatherer
[licence_url]: https://github.com/spapanik/pygatherer/blob/main/LICENSE.md
[codecov_badge]: https://codecov.io/github/spapanik/pygatherer/graph/badge.svg?token=Q20F84BW72
[codecov_url]: https://codecov.io/github/spapanik/pygatherer
[readthedocs_badge]: https://app.readthedocs.org/projects/pygatherer/badge/?version=latest
[readthedocs_url]: https://pygatherer.readthedocs.io/en/latest/
[pypi_badge]: https://img.shields.io/pypi/v/pygatherer
[pypi_url]: https://pypi.org/project/pygatherer
[pepy_badge]: https://pepy.tech/badge/pygatherer
[pepy_url]: https://pepy.tech/project/pygatherer
[yam_badge]: https://img.shields.io/badge/build%20automation-yamk-success
[yam_url]: https://github.com/spapanik/yamk
[ruff_badge]: https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/charliermarsh/ruff/main/assets/badge/v1.json
[ruff_url]: https://github.com/charliermarsh/ruff
[Documentation]: https://pygatherer.readthedocs.io/en/stable/
[Changelog]: https://pygatherer.readthedocs.io/en/stable/CHANGELOG/
[uv]: https://github.com/astral-sh/uv
[installation guide]: https://github.com/spapanik/pygatherer/blob/main/docs/installation.md
