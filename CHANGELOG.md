## [3.0.1](https://github.com/CoCreateJS/cron/compare/v3.0.0...v3.0.1) (2026-12-10)


### Bug Fixes

* update dependencies and release automation ([fbeb317](https://github.com/CoCreateJS/cron/commit/fbeb3177c6b942b72dfbbe91e56fb4b898d84531))

# [3.0.0](https://github.com/CoCreateJS/cron/compare/v2.0.2...v3.0.0) (2026-12-04)


* feat!: use camelCase identity fields ([337f5e2](https://github.com/CoCreateJS/cron/commit/337f5e2419ea0e455d33c9ff47293288e04c0a01))


### Bug Fixes

* align CRUD methods with DB namespace ([688d0ec](https://github.com/CoCreateJS/cron/commit/688d0ecf6cc91d087747ca541219acc283847301))
* **cron:** use platform organizationId for scopes ([6c00fd2](https://github.com/CoCreateJS/cron/commit/6c00fd2a365fd55d6a41701f6051493b08ca80f9))
* standardize execute database payloads ([d2273b2](https://github.com/CoCreateJS/cron/commit/d2273b2100337511c36d5a953429a6ce16eb54ab))
* use the server event interface for scheduled actions ([b618fa5](https://github.com/CoCreateJS/cron/commit/b618fa5cb030dd2be8fab5a1244fb6a74fc30a02))


### BREAKING CHANGES

* Replace organization_id and user_id contracts with organizationId and userId.

## [2.0.2](https://github.com/CoCreateJS/cron/compare/v2.0.1...v2.0.2) (2026-11-07)


### Bug Fixes

* bump CoCreate dependency versions ([5da392d](https://github.com/CoCreateJS/cron/commit/5da392d7b8534701fe1eecf8016b6044396a9ef4))

## [2.0.1](https://github.com/CoCreateJS/cron/compare/v2.0.0...v2.0.1) (2026-11-05)


### Bug Fixes

* upgrade CoCreate dependencies to v2 ([629442c](https://github.com/CoCreateJS/cron/commit/629442cb7462668e2de02ca5082ae1a5253d63e9))

# [2.0.0](https://github.com/CoCreateJS/cron/compare/v1.4.3...v2.0.0) (2026-11-02)


* refactor!: rename cron scheduler to server cron ([7b4439e](https://github.com/CoCreateJS/cron/commit/7b4439e6415c9ce3d70971ec090ba4d32af3005c))


### Bug Fixes

* add Deno specific entries to .gitignore ([510f8f5](https://github.com/CoCreateJS/cron/commit/510f8f53c20587c0813ba210f5c95ac243c713ea))
* add dependencies section to package.json ([e0898eb](https://github.com/CoCreateJS/cron/commit/e0898eb457c10c81dd766d9e04f9b8bb34ceb510))
* bump [@cocreate](https://github.com/cocreate) dependencies ([1a2afe6](https://github.com/CoCreateJS/cron/commit/1a2afe6fa6864be75133ae72dc0dcdb9cd1070ff))
* bump versions ([52cf171](https://github.com/CoCreateJS/cron/commit/52cf17162392fe618d8b0476fd44a2dd0a87263f))
* bump versions ([bf9063a](https://github.com/CoCreateJS/cron/commit/bf9063a425541e909251bba896d368df9a1dcd7b))
* instance renamed to vm ([697f996](https://github.com/CoCreateJS/cron/commit/697f99667195a4c7289dce5ed835f6f3f5e379d4))
* remove trailing slash from node_modules entry in .gitignore ([211a236](https://github.com/CoCreateJS/cron/commit/211a236fab418184f65ee9b55094ce56c2ed5e04))
* replace legacy $filter field with filter ([6a8e8c4](https://github.com/CoCreateJS/cron/commit/6a8e8c434c8e5f7b6506e30588e009fb98f573bd))
* update git url ([4da0aea](https://github.com/CoCreateJS/cron/commit/4da0aea8d8c7b8b282ab06fd813ceeea79ad9ff4))
* update GitHub Actions to use latest versions and sync package.json description ([d5b7285](https://github.com/CoCreateJS/cron/commit/d5b72859a462394bd5cf923a2a7aadaefc6d3c41))
* update log message format for consistency ([aa1b52a](https://github.com/CoCreateJS/cron/commit/aa1b52a5c96692c5606c2f3f9631569e2082a7ff))


### Features

* bump all dependencies ([b051fbb](https://github.com/CoCreateJS/cron/commit/b051fbb48dd515dbe1b23aa45fa0517006c1ab29))
* overhaul cron job scheduling engine with native parsing and enhanced features ([1a03dca](https://github.com/CoCreateJS/cron/commit/1a03dcaa6d983539e835a5afa94aa3dbae49d78c))


### BREAKING CHANGES

* Rename the package to @cocreate/server-cron and update repository and documentation identifiers.

## [1.4.3](https://github.com/CoCreateJS/cron-jobs/compare/v1.4.2...v1.4.3) (2026-07-19)


### Bug Fixes

* set default branch to main ([9565fda](https://github.com/CoCreateJS/cron-jobs/commit/9565fdae70fa3888c1af949f06b6f001a8f48afc))

## [1.4.2](https://github.com/CoCreateJS/cron-jobs/compare/v1.4.1...v1.4.2) (2026-07-18)


### Bug Fixes

* remove unused dependency 'node-html-parser' from package.json ([c7de8bb](https://github.com/CoCreateJS/cron-jobs/commit/c7de8bb0e5f31410c985015d3855cf71f7e95ef2))

## [1.4.1](https://github.com/CoCreateJS/cron-jobs/compare/v1.4.0...v1.4.1) (2026-07-17)


### Bug Fixes

* bump dependencies ([451a7a3](https://github.com/CoCreateJS/cron-jobs/commit/451a7a3c0d66927317089705a61f155541a58417))

# [1.4.0](https://github.com/CoCreateJS/cron-jobs/compare/v1.3.0...v1.4.0) (2026-07-17)


### Features

* update automated workflow and release configuration for improved semantic release handling ([25d37c4](https://github.com/CoCreateJS/cron-jobs/commit/25d37c4fd2d2fb3ed40de34556fe13db627baa3a))

# [1.3.0](https://github.com/CoCreateJS/cron-jobs/compare/v1.2.1...v1.3.0) (2026-07-14)


### Bug Fixes

* remove unnecessary console logs in init function for cleaner output ([50dac43](https://github.com/CoCreateJS/cron-jobs/commit/50dac43f973b7b90144233522d8a950ec6ce5057))
* removed post install ([101e9b3](https://github.com/CoCreateJS/cron-jobs/commit/101e9b379fba70b711b46bb4a046c892bdf21c2a))
* semantic version handling. Reorganize .gitignore for improved clarity and structure ([f211fa3](https://github.com/CoCreateJS/cron-jobs/commit/f211fa30c0c6dc3f90576ad28e15856f5abc45bd))
* update .gitignore to include package-lock.json and pnpm-lock.yaml ([4ca6545](https://github.com/CoCreateJS/cron-jobs/commit/4ca65451c8bd2f9d3c6562fc4908f54c69f3e1f5))
* update module export to ES6 syntax in release.config.js ([96909f4](https://github.com/CoCreateJS/cron-jobs/commit/96909f4deff179f2cb02170816680a8248fcf96e))


### Features

* add cron-parser dependency and implement cron job scheduling logic ([b80a44d](https://github.com/CoCreateJS/cron-jobs/commit/b80a44d0dd2ec4b7f7d41e171b9babacb0a1e13a))

## [1.2.1](https://github.com/CoCreateJS/cron-jobs/compare/v1.2.0...v1.2.1) (2025-05-01)


### Bug Fixes

* update [@cocreate](https://github.com/cocreate) dependencies ([9418a17](https://github.com/CoCreateJS/cron-jobs/commit/9418a171dc21b548996205fc2b4fd311ff78f270))
* webpack.config and devdependencies ([699bdd7](https://github.com/CoCreateJS/cron-jobs/commit/699bdd7cf7ca0fa57f41f18773374b57f73a3b15))

# [1.2.0](https://github.com/CoCreateJS/cron-jobs/compare/v1.1.0...v1.2.0) (2024-11-04)


### Bug Fixes

* prettier.config options ([3db36ce](https://github.com/CoCreateJS/cron-jobs/commit/3db36cee22950a23d31c3cf14e1b6ee18b306b61))


### Features

* add prettier.config.js and format files ([3e154a6](https://github.com/CoCreateJS/cron-jobs/commit/3e154a66de8550584bc8f42b49fa7a71c4d83095))

# [1.1.0](https://github.com/CoCreateJS/cron-jobs/compare/v1.0.0...v1.1.0) (2024-09-21)


### Bug Fixes

* improved handling of platform db and organization db ([8edf03d](https://github.com/CoCreateJS/cron-jobs/commit/8edf03d83689dc7bbfe884e8db8c655934a3e36f))


### Features

* getNextExecutionTime ([4ffc1aa](https://github.com/CoCreateJS/cron-jobs/commit/4ffc1aa899942b63b80fa281a6d687947cb8b50d))

# 1.0.0 (2024-09-08)


### Features

* Initial Release ([30546ea](https://github.com/CoCreateJS/cron-jobs/commit/30546eadd3c2bce7605e65f1673d0152ea2b2622))
