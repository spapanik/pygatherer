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

In a virtual environment, install the PyPI release with [uv].

```console
$ uv pip install pygatherer
```

To install from a checkout of `main`, run `uv pip install .` in the repository
root with Python 3.11 or later.

## Usage

Pass an integer Multiverse ID to `get_card_by_id` to look up a specific printing.
For example, `382866` identifies Black Lotus from Vintage Masters.

```python
from pygatherer import get_card_by_id  # PyPI 0.7.0

try:
    card = get_card_by_id(382866)
except ValueError:
    print("Gatherer did not return a card.")
else:
    print(f"{card.name} ({card.expansion})")
```

If you installed from `main`, replace the import with
`from pygatherer.cards import get_card_by_id`.

Gatherer currently redirects requests for this ID. `get_card_by_id` raises
`ValueError` on HTTP redirects, so the example reports a failed lookup even
though the ID is valid.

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
[licence_url]: https://pygatherer.readthedocs.io/en/stableLICENSE/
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
[uv]: https://github.com/astral-sh/uv
[Documentation]: https://pygatherer.readthedocs.io/en/stable/
[Changelog]: https://pygatherer.readthedocs.io/en/stable/CHANGELOG/
