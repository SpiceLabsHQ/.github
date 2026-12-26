# Changelog

## [1.2.0](https://github.com/SpiceLabsHQ/.github/compare/pr-hygiene-v1.1.2...pr-hygiene-v1.2.0) (2026-12-26)


### Features

* **deps:** update marocchino/sticky-pull-request-comment action to v4 ([#312](https://github.com/SpiceLabsHQ/.github/issues/312)) ([68f4b36](https://github.com/SpiceLabsHQ/.github/commit/68f4b363f335f747145dce4532a21c9e7434d731))


### Bug Fixes

* **deps:** update all non-major dependencies ([#307](https://github.com/SpiceLabsHQ/.github/issues/307)) ([3f6f470](https://github.com/SpiceLabsHQ/.github/commit/3f6f47025f84e0372d82d37aea69cc7b01af50e7))
* **deps:** update amannn/action-semantic-pull-request action to v6.1.3 ([#304](https://github.com/SpiceLabsHQ/.github/issues/304)) ([8496608](https://github.com/SpiceLabsHQ/.github/commit/849660860093daa8bd83d295f8067e4c1ca72aee))
* **deps:** update marocchino/sticky-pull-request-comment action to v4.0.2 ([#315](https://github.com/SpiceLabsHQ/.github/issues/315)) ([e3fd545](https://github.com/SpiceLabsHQ/.github/commit/e3fd545f71ae696f89a3b4d00ab008e35f407180))
* **deps:** update sigstore/cosign-installer action to v4.1.3 ([#293](https://github.com/SpiceLabsHQ/.github/issues/293)) ([47c8b2d](https://github.com/SpiceLabsHQ/.github/commit/47c8b2d5ca64100b148822722aa67aba24c39b22))

## [1.1.2](https://github.com/SpiceLabsHQ/.github/compare/pr-hygiene-v1.1.1...pr-hygiene-v1.1.2) (2026-09-26)


### Performance Improvements

* **ci-floor:** run each floor check as one job ([#253](https://github.com/SpiceLabsHQ/.github/issues/253)) ([bc3b403](https://github.com/SpiceLabsHQ/.github/commit/bc3b4037bca61847a0934a6b9b2c7c696453e421))

## [1.1.1](https://github.com/SpiceLabsHQ/.github/compare/pr-hygiene-v1.1.0...pr-hygiene-v1.1.1) (2026-08-22)


### Bug Fixes

* **deps:** route workflow action pins through per-package pins files ([#218](https://github.com/SpiceLabsHQ/.github/issues/218)) ([ad15be1](https://github.com/SpiceLabsHQ/.github/commit/ad15be11a8225abd28234d1c0f385888365a8059))

## [1.1.0](https://github.com/SpiceLabsHQ/.github/compare/pr-hygiene-v1.0.0...pr-hygiene-v1.1.0) (2026-07-29)


### Features

* **pepper-pr-review:** stamp the reviewed head SHA on review output (DEV-721) ([#170](https://github.com/SpiceLabsHQ/.github/issues/170)) ([4b0b0ab](https://github.com/SpiceLabsHQ/.github/commit/4b0b0ab2a0e5779c4f4ba4dcd0984617a0213ae6))
* **pr-hygiene:** retune size warning for an AI-first reviewer ([#139](https://github.com/SpiceLabsHQ/.github/issues/139)) ([9027ca6](https://github.com/SpiceLabsHQ/.github/commit/9027ca6493a28e071dcf9d6a066bc77ee8de51af))

## 1.0.0 (2026-07-03)

Baseline release establishing per-workflow versioning ([DEV-408]). Functionally
identical to the legacy shared `v1` tag as of commit `60a48c1`. From here on,
`pr-hygiene` versions independently: immutable tags `pr-hygiene-vX.Y.Z` plus the
floating major alias `pr-hygiene-v1`.

[DEV-408]: https://linear.app/spicelabshq/issue/DEV-408
