# Changelog

## [0.4.2](https://github.com/dryvist/tofu-aws-templates/compare/v0.4.1...v0.4.2) (2026-12-30)


### CI

* state the own-repository condition in the repair caller ([#70](https://github.com/dryvist/tofu-aws-templates/issues/70)) ([bbaa70d](https://github.com/dryvist/tofu-aws-templates/commit/bbaa70d4c932e30fc36f2ac2f3df7a066e9a130d))

## [0.4.1](https://github.com/dryvist/tofu-aws-templates/compare/v0.4.0...v0.4.1) (2026-12-25)


### CI

* call the shared workflows at v4 ([#67](https://github.com/dryvist/tofu-aws-templates/issues/67)) ([f266f8f](https://github.com/dryvist/tofu-aws-templates/commit/f266f8fbfff05e0a7b0b93fdf869bb123117df17))

## [0.4.0](https://github.com/dryvist/tofu-aws-templates/compare/v0.3.2...v0.4.0) (2026-12-23)


### Features

* **ci:** run the OpenTofu tests with the shared workflow ([#65](https://github.com/dryvist/tofu-aws-templates/issues/65)) ([bc45a25](https://github.com/dryvist/tofu-aws-templates/commit/bc45a25b29bd127257fc2afdb0a3f44f4b8d66b5))

## [0.3.2](https://github.com/dryvist/tofu-aws-templates/compare/v0.3.1...v0.3.2) (2026-12-22)


### Bug Fixes

* drop a retired account name from the first-party owner list ([#63](https://github.com/dryvist/tofu-aws-templates/issues/63)) ([a713ae5](https://github.com/dryvist/tofu-aws-templates/commit/a713ae5dff60bce19aa76983034d72dde56a1eaf))

## [0.3.1](https://github.com/dryvist/tofu-aws-templates/compare/v0.3.0...v0.3.1) (2026-12-12)


### Bug Fixes

* **ci:** drop unused id-token: write from ci-fix.yml ([#24](https://github.com/dryvist/tofu-aws-templates/issues/24)) ([02ae44d](https://github.com/dryvist/tofu-aws-templates/commit/02ae44d810111b15d66ff75f736a209a168111ff))
* **foundation:** broaden tofu-admin to bucket-level s3:* (deny DeleteBucket) ([#7](https://github.com/dryvist/tofu-aws-templates/issues/7)) ([8668884](https://github.com/dryvist/tofu-aws-templates/commit/86688845e954e82f9db323dce092ff60ac5491dd))


### CI

* add cc-ci-fix caller (Claude auto-fix on CI failure) ([#11](https://github.com/dryvist/tofu-aws-templates/issues/11)) ([cf851a7](https://github.com/dryvist/tofu-aws-templates/commit/cf851a7e1c687b3c5b8c7db74c474f2681377598))
* adopt org Merge Gate caller ([#22](https://github.com/dryvist/tofu-aws-templates/issues/22)) ([6c90120](https://github.com/dryvist/tofu-aws-templates/commit/6c90120ad9cc10a1b9ded3fa0d60ff9a9d827d18))
* adopt the org gate profile and terraform pre-commit set ([#27](https://github.com/dryvist/tofu-aws-templates/issues/27)) ([9416b3c](https://github.com/dryvist/tofu-aws-templates/commit/9416b3c56d0122f5c86c347d51b6dc9001c3bc47))
* disable daily cap for cc-ci-fix validation (daily_run_limit 0) ([#14](https://github.com/dryvist/tofu-aws-templates/issues/14)) ([e32b9b0](https://github.com/dryvist/tofu-aws-templates/commit/e32b9b0ace259021384348d013ab5c7058f1a3d2))
* drop extra_tools so cc-ci-fix applies the fmt fix via Edit (web-flow signable) ([#15](https://github.com/dryvist/tofu-aws-templates/issues/15)) ([ccdadbd](https://github.com/dryvist/tofu-aws-templates/commit/ccdadbddb63abf646aa6d04949331f3c60a82adf))
* lean on the org CI gate's defaults ([#25](https://github.com/dryvist/tofu-aws-templates/issues/25)) ([1db4127](https://github.com/dryvist/tofu-aws-templates/commit/1db4127e51bf47025aeea9cd76e6fba7989aadf4))
* pin first-party workflow refs by commit SHA ([#30](https://github.com/dryvist/tofu-aws-templates/issues/30)) ([84e97df](https://github.com/dryvist/tofu-aws-templates/commit/84e97dfa6f5e83e6a8d16bbb2cd3aa37acd9538e))
* re-enable zizmor gate and SHA-pin setup-opentofu and setup-tflint ([#23](https://github.com/dryvist/tofu-aws-templates/issues/23)) ([fc68456](https://github.com/dryvist/tofu-aws-templates/commit/fc684568511f52949a42f0d948ed54654b529713))
* release with release-please and the shared release workflow ([#59](https://github.com/dryvist/tofu-aws-templates/issues/59)) ([8a1cdd2](https://github.com/dryvist/tofu-aws-templates/commit/8a1cdd20978007077c4f0bf805b3402398f3baa8))
* route cc-ci-fix through suite-ci (canonical workflow_run pattern) ([#13](https://github.com/dryvist/tofu-aws-templates/issues/13)) ([526504a](https://github.com/dryvist/tofu-aws-templates/commit/526504a71a851031bce5edffc4d6cdc51797f44b))
* run the local tofu test workflow only when OpenTofu files change ([#28](https://github.com/dryvist/tofu-aws-templates/issues/28)) ([02f770a](https://github.com/dryvist/tofu-aws-templates/commit/02f770a7a205426ce15caf151a82214fe71d8473))
