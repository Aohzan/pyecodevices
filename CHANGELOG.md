# Changelog

<!-- version list -->

## v1.8.0 (2026-12-31)

### Continuous Integration

- Auto-merge dependabot minor and patch updates
  ([#11](https://github.com/Aohzan/pyecodevices/pull/11),
  [`b33fe9c`](https://github.com/Aohzan/pyecodevices/commit/b33fe9ce39d3f0a5ba62d5ad7d2b9c39ecf54a73))

- Merge Dependabot updates from the CI with RELEASE_TOKEN
  ([#15](https://github.com/Aohzan/pyecodevices/pull/15),
  [`019192d`](https://github.com/Aohzan/pyecodevices/commit/019192d03a000d6b2815676c72b9ffbd89f21f7e))

### Features

- Tolerate corrupted teleinfo bytes and select teleinfo inputs
  ([#21](https://github.com/Aohzan/pyecodevices/pull/21),
  [`007fbe7`](https://github.com/Aohzan/pyecodevices/commit/007fbe7dd0e751b33e97670fa2e5de6bb49c79ee))


## v1.7.2 (2026-10-27)

### Bug Fixes

- Annotate the optional credentials and session
  ([#10](https://github.com/Aohzan/pyecodevices/pull/10),
  [`bfb1f81`](https://github.com/Aohzan/pyecodevices/commit/bfb1f81155a97eb4eb72537d5e4e54582799bf3b))


## v1.7.1 (2026-10-27)

### Bug Fixes

- Use asyncio.timeout instead of async_timeout
  ([`5f68f39`](https://github.com/Aohzan/pyecodevices/commit/5f68f39da92540eef413807f52720782b4d279ef))

### Build System

- Package with pyproject.toml and uv
  ([`c981403`](https://github.com/Aohzan/pyecodevices/commit/c9814039b14434c925a28048096fa0fda31861ed))

### Continuous Integration

- Keep actions and dependencies up to date with Dependabot
  ([`9bab28b`](https://github.com/Aohzan/pyecodevices/commit/9bab28bc32f6de267f53831ae31b7d4f64dc2bbf))

- Release to PyPI with python-semantic-release
  ([`b150099`](https://github.com/Aohzan/pyecodevices/commit/b150099327a5c1f3ac912d1339212371e58bb6e1))


## 1.7.0

- Fix deprecations warning

## 1.6.0

- Add logging

## 1.5.1

- Fix keys

## 1.5.0

- Add index for jours bleu,blanc,rouge

## 1.4.0

- Add port property
  
## 1.3.0

- Add information for teleinfo inputs

## 1.2.1

- Make async requests

## 1.1.0

- Use XML API of the Eco-Devices to get more information

## 1.0.0

- Initial release
