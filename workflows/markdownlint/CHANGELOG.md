# Changelog

## [1.3.0](https://github.com/SpiceLabsHQ/.github/compare/markdownlint-v1.2.1...markdownlint-v1.3.0) (2026-12-10)


### Features

* **deps:** update davidanson/markdownlint-cli2-action action to v25 ([#290](https://github.com/SpiceLabsHQ/.github/issues/290)) ([142195f](https://github.com/SpiceLabsHQ/.github/commit/142195f7d372a7b5e6b3aca5b5277a1d572c1a0c))


### Bug Fixes

* **deps:** update davidanson/markdownlint-cli2-action action to v25.1.0 ([#305](https://github.com/SpiceLabsHQ/.github/issues/305)) ([96042c9](https://github.com/SpiceLabsHQ/.github/commit/96042c912eadf034a06a364bd66c5d2e323efdd9))

## [1.2.1](https://github.com/SpiceLabsHQ/.github/compare/markdownlint-v1.2.0...markdownlint-v1.2.1) (2026-08-22)


### Bug Fixes

* **deps:** route workflow action pins through per-package pins files ([#218](https://github.com/SpiceLabsHQ/.github/issues/218)) ([ad15be1](https://github.com/SpiceLabsHQ/.github/commit/ad15be11a8225abd28234d1c0f385888365a8059))

## [1.2.0](https://github.com/SpiceLabsHQ/.github/compare/markdownlint-v1.1.0...markdownlint-v1.2.0) (2026-07-29)


### Features

* **pepper-pr-review:** stamp the reviewed head SHA on review output (DEV-721) ([#170](https://github.com/SpiceLabsHQ/.github/issues/170)) ([4b0b0ab](https://github.com/SpiceLabsHQ/.github/commit/4b0b0ab2a0e5779c4f4ba4dcd0984617a0213ae6))

## [1.1.0](https://github.com/SpiceLabsHQ/.github/compare/markdownlint-v1.0.0...markdownlint-v1.1.0) (2026-07-05)


### Features

* **markdownlint:** add reusable org-wide markdownlint workflow (DEV-517) ([#109](https://github.com/SpiceLabsHQ/.github/issues/109)) ([e6abd7b](https://github.com/SpiceLabsHQ/.github/commit/e6abd7bad63de54f02b5c0333e0ce1c5cdc34ce5))

## 1.0.0 (2026-07-05)

Initial release of the reusable `markdownlint` workflow ([DEV-517]). Extracted
from Eng-Cookbook's standalone `markdownlint.yml` so markdown linting is defined
once org-wide instead of copy-pasted per repo. Runs `markdownlint-cli2` over
caller-scoped `globs` (default `**/*.md`) with a caller-supplied, tolerated-absent
`.markdownlint-cli2.jsonc`. Consumed via the floating major alias
`markdownlint-v1`.

[DEV-517]: https://linear.app/spicelabshq/issue/DEV-517
