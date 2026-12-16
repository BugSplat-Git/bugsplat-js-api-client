# [16.1.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v16.0.0...v16.1.0) (2026-12-16)


### Features

* **crash:** environment on CrashDetails and CrashesApiRow ([#181](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/181)) ([96a2cb4](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/96a2cb41f31b01362b65b1d68efe862fd0f2d733)), closes [#73](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/73)

# [16.0.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v15.8.0...v16.0.0) (2026-12-15)


* feat!: rename UserFeedbackOptions.title to group ([#184](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/184)) ([2aadc95](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/2aadc9587ff78b57ead4f8bdb747e8c4a5a339c8))


### BREAKING CHANGES

* `UserFeedbackOptions.title` is now `UserFeedbackOptions.group`. Pass `group` where you passed `title` to `postUserFeedback`.

Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>

* feat: send the feedback group as group, not title

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_01KepLhxeGV8ZuHjQDzeS3fR

# [15.8.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v15.7.0...v15.8.0) (2026-10-05)


### Features

* add ClickUp to DefectTrackerType ([#182](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/182)) ([7fd6d19](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/7fd6d1907fd3d9f99fe87b152f2cd13acd925553))

# [15.7.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v15.6.0...v15.7.0) (2026-08-26)


### Features

* add SymbolDetailsApiClient for /api/v2/symbols ([#180](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/180)) ([187a1da](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/187a1dac2c7829fcdbd11a5fce14c7aae9383502))

# [15.6.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v15.5.1...v15.6.0) (2026-08-13)


### Features

* surface the authorize status so a rate limited login is recognizable ([#178](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/178)) ([b18b807](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/b18b807068b1b7e5433f8c25cf539c0c4c41099f))

## [15.5.1](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v15.5.0...v15.5.1) (2026-08-07)


### Bug Fixes

* reject login when the authorize response carries no access_token ([#176](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/176)) ([1d2d8ae](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/1d2d8aee0c2da23c141bc55a9eed4ce9ce8cb1f2)), closes [#142](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/142)

# [15.5.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v15.4.0...v15.5.0) (2026-08-03)


### Features

* surface upload failures as typed BugSplatApiError with status ([#174](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/174)) ([c1fb5c0](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/c1fb5c01cd04b42533f1d691002e0192877ac281))

# [15.4.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v15.3.0...v15.4.0) (2026-07-27)


### Bug Fixes

* **versions:** make sharedSize optional on VersionsApiResponseRow ([f76c039](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/f76c039beab0d847c1703e6da9b5a9bcea257d40))


### Features

* **versions:** add sharedSize to VersionsApiRow and VersionsColumn ([3f59e96](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/3f59e96ca92823d320f7fd836fabf15dca9a88a8))

# [15.3.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v15.2.2...v15.3.0) (2026-07-20)


### Features

* surface nUploaded metric fields on dashboard and versions responses ([#170](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/170)) ([32bb974](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/32bb974efcf7d602cc28cc10a83ee9f5579c6c5e)), closes [BugSplat-Git/webroot#1824](https://github.com/BugSplat-Git/webroot/issues/1824) [BugSplat-Git/bugsplat-web-app#3180](https://github.com/BugSplat-Git/bugsplat-web-app/issues/3180) [BugSplat-Git/webroot#1824](https://github.com/BugSplat-Git/webroot/issues/1824)

## [15.2.2](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v15.2.1...v15.2.2) (2026-07-20)


### Bug Fixes

* **deps:** resolve Dependabot security alerts via lockfile updates ([#172](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/172)) ([f072907](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/f0729073f0791539fca419b92c618c5a41b80071))

## [15.2.1](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v15.2.0...v15.2.1) (2026-07-13)


### Bug Fixes

* post user feedback via multipart /post/feedback/ endpoint ([#171](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/171)) ([ffba25d](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/ffba25db0480be5ac8f70d5f081df5bb80935434))

# [15.2.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v15.1.0...v15.2.0) (2026-06-08)


### Features

* surface 429s as typed BugSplatRateLimitError ([#168](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/168)) ([d7afcb1](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/d7afcb1330cf26be6a453557f04658da850ea419))

# [15.1.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v15.0.0...v15.1.0) (2026-05-05)


### Features

* pass debugguid through Module from crash details response ([#165](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/165)) ([87ff821](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/87ff82194cf5b83c7b0c0c6a13b1d62bbb254245)), closes [BugSplat-Git/bugsplat-web-app#3109](https://github.com/BugSplat-Git/bugsplat-web-app/issues/3109)

# [15.0.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v14.5.0...v15.0.0) (2026-04-01)


* feat!: add typed column parameters to QueryFilter, QueryFilterGroup, and TableDataRequest ([#163](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/163)) ([e1314c9](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/e1314c92e72089c125f52bb13f22ffa90f5e4000))


### BREAKING CHANGES

* QueryFilter, QueryFilterGroup, and TableDataRequest now require a generic
type parameter specifying valid column names. This prevents invalid column names (e.g. using
'date' instead of 'crashTime') from being passed to filter, sort, and group operations.

Co-authored-by: Claude Opus 4.6 (1M context) <noreply@anthropic.com>

# [14.5.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v14.4.0...v14.5.0) (2026-03-09)


### Features

* add UserFeedback crash type and feedback submission helper ([#162](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/162)) ([a50c684](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/a50c684838171d1cbfc8d34c8e4a2f9006a4c58f))

# [14.4.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v14.3.1...v14.4.0) (2026-03-04)


### Features

* add crash count fields to versions API client ([#160](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/160)) ([35aa34a](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/35aa34ac2b9a6fb21f5b15ce9b049edd3ef4e0a6))

## [14.3.1](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v14.3.0...v14.3.1) (2026-03-02)


### Bug Fixes

* add lastCrashTime to DashboardApiResponse ([#159](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/159)) ([937a292](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/937a29284be9881946687175ddb436902fc513e4))

# [14.3.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v14.2.0...v14.3.0) (2026-02-27)


### Features

* add totalThrottled fields to DashboardApiResponse ([#158](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/158)) ([d2e443f](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/d2e443fd37837652ef8dead189f44849e67ca2eb))

# [14.2.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v14.1.2...v14.2.0) (2026-02-24)


### Features

* add DashboardApiClient for BFF endpoint ([#157](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/157)) ([0747109](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/0747109b9ffad5c8c5bd54cb81ade54b006ec73c))

## [14.1.2](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v14.1.1...v14.1.2) (2026-02-06)


### Bug Fixes

* support nested group parentheses in QueryFilterGroup serializer ([#156](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/156)) ([d653472](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/d653472cc673b04d6d1e75d827143a3e92677692)), closes [#155](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/155)

## [14.1.1](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v14.1.0...v14.1.1) (2026-01-06)


### Bug Fixes

* added URI encoding to versions endpoints ([#154](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/154)) ([f7690e2](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/f7690e2149374be57b4d8997c655af2602360262))

# [14.1.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v14.0.0...v14.1.0) (2025-12-03)


### Features

* support for IN, IN_NUMERIC, NOT_IN, and NOT_IN_NUMERIC ([#153](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/153)) ([3eacc5b](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/3eacc5b9b511f45f3a69b8029cc7da2ed5e28f1d))

# [14.0.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v13.1.0...v14.0.0) (2025-11-03)


* fix!: remove oauth2 scope ([#151](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/151)) ([898c309](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/898c3095bce68497f94c68e0fefb1be63845bcf3))


### BREAKING CHANGES

* improves crashes, summary, and version API error transparency.

# [13.1.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v13.0.1...v13.1.0) (2025-09-11)


### Features

* crash details by group ([#150](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/150)) ([7fbdc02](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/7fbdc029d77bd180b253a529684602bfbc88706e))

## [13.0.1](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v13.0.0...v13.0.1) (2025-08-15)


### Bug Fixes

* add ignored status for crash details ([#149](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/149)) ([ff4dcfb](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/ff4dcfb36ab748e24c0af8c510c5f901497fbe23))

# [13.0.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v12.0.0...v13.0.0) (2025-07-16)


### Bug Fixes

* migrate to summary v2 endpoint ([#148](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/148)) ([e7a3fb8](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/e7a3fb82eaba6439c37bcd5d33e7f8e7292f9279))


### BREAKING CHANGES

* summary time frame is now filtered by startDate and endDate not firstReport and lastReport

# [12.0.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v11.1.0...v12.0.0) (2025-06-09)


### Bug Fixes

* update to new notes API ([#147](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/147)) ([39c63a9](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/39c63a9e14d4441dcdabdae038c974fa17081595))


### BREAKING CHANGES

* moves postNotes from crashesApiClient to crashApiClient

# [11.1.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v11.0.0...v11.1.0) (2025-04-30)


### Features

* issue client ([#146](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/146)) ([ea5f36d](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/ea5f36dd5b7ca3158c0fdc60f25e2feb377c8499))

# [11.0.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v10.0.0...v11.0.0) (2025-04-03)


* feat!: crash attributes ([#143](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/143)) ([f8be05f](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/f8be05f94653eae6c101cb0179ddeee4f47b7ebd))


### BREAKING CHANGES

* removes md5, no longer used

# [10.0.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v9.5.0...v10.0.0) (2025-01-30)


* fix!: retire usage of uid in users endpoint ([#141](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/141)) ([bfb7cdc](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/bfb7cdc75fa7fe52386ea63fe1e4892bbbac1939))


### BREAKING CHANGES

* users are removed by email instead of uid

# [9.5.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v9.4.0...v9.5.0) (2024-12-18)


### Features

* add dumpfileSize to crash API ([#139](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/139)) ([aef3f98](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/aef3f98de22d64ca20a1220e4dd9078f39835ebb))

# [9.4.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v9.3.2...v9.4.0) (2024-11-18)


### Features

* add status events ([#137](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/137)) ([7bd115d](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/7bd115d076245fffb6df001493071021abf6ecb6))

## [9.3.2](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v9.3.1...v9.3.2) (2024-11-14)


### Bug Fixes

* last modified date format ([#136](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/136)) ([ebb6cd8](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/ebb6cd84fa2cad49e2957681a58d7a29a50c51a3))

## [9.3.1](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v9.3.0...v9.3.1) (2024-11-06)


### Bug Fixes

* allow numbers as query filter values ([#135](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/135)) ([9643acd](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/9643acd52eaf1142c31e0e70ad46adabb91111ae))

# [9.3.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v9.2.1...v9.3.0) (2024-11-05)


### Features

* crash status ([#134](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/134)) ([6385b36](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/6385b36ff7c43e5fa6592f6c4f3c33fa51627f17))

## [9.2.1](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v9.2.0...v9.2.1) (2024-10-29)


### Bug Fixes

* bump braces in the npm_and_yarn group across 1 directory ([#133](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/133)) ([3b4b88f](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/3b4b88f1dab12bdcaf28e07e63f4972dea2837b6))

# [9.2.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v9.1.0...v9.2.0) (2024-10-16)


### Features

* delete crashes ([#131](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/131)) ([8c72123](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/8c72123c55e1efb447fac33a5726b19f797016df))

# [9.1.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v9.0.0...v9.1.0) (2024-10-11)


### Features

* add favro support ([#130](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/130)) ([3dd275a](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/3dd275a4823c987f9597e37c344428ae4e296157))

# [9.0.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v8.6.0...v9.0.0) (2024-08-27)


* fix!: deprecate old api/crash/data endpoint (#129) ([3421cad](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/3421cad62c5c1ef75bdff12b7d3c19ad98667660)), closes [#129](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/129)


### BREAKING CHANGES

* new api/crash/details does not return addtionalFiles

# [8.6.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v8.5.0...v8.6.0) (2024-08-08)


### Features

* add gitlab defect tracker type ([#128](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/128)) ([7f87b40](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/7f87b40ec81f1175d3ae0eec2665a1e071c2bd8d))

# [8.5.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v8.4.2...v8.5.0) (2024-08-05)


### Features

* defect tracker type for monday.com ([#127](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/127)) ([27cdd5c](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/27cdd5c1d828cceeb810ec93537db0c723652e3e))

## [8.4.2](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v8.4.1...v8.4.2) (2024-06-14)


### Bug Fixes

* can't find cancel ([8bac7ac](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/8bac7acc8dad557db64f98f3e4ec7d869b9a48cf))

## [8.4.1](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v8.4.0...v8.4.1) (2024-06-14)


### Bug Fixes

* leaky symbol upload streams ([#124](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/124)) ([f8b7164](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/f8b7164d3e346070ecce432073780fd19de4dc3f))
* safe cancel upload stream ([#126](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/126)) ([1330b03](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/1330b033079f791a605c1b8895b8bf24ae9f9e77))

# [8.4.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v8.3.2...v8.4.0) (2024-05-15)


### Features

* better hook for handling auth errors ([#123](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/123)) ([1bf4a2d](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/1bf4a2da34e37f6df193ec80571fb3a36abaabf7))

## [8.3.2](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v8.3.1...v8.3.2) (2024-04-20)


### Bug Fixes

* handle missing additional info ([#122](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/122)) ([ea3af3c](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/ea3af3cb4c6ba7ca8bc94b5ff8377a98e0fa852f))

## [8.3.1](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v8.3.0...v8.3.1) (2024-04-04)


### Bug Fixes

* import paths ([c504c2f](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/c504c2f0faec79d8a7be7ba4f127901747fc90e2))

# [8.3.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v8.2.0...v8.3.0) (2024-04-04)


### Features

* attributes ([#121](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/121)) ([f2cf741](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/f2cf74172310514654204852a750ff218407cfb8))

# [8.2.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v8.1.3...v8.2.0) (2024-03-28)


### Features

* add ssoGroups ([#120](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/120)) ([6b696df](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/6b696df7d014b2d390da043962bca758f39d2b18))

## [8.1.3](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v8.1.2...v8.1.3) (2024-03-11)


### Bug Fixes

* add stackKey to CrashDetails ([#119](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/119)) ([87c25e7](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/87c25e7f12f38a0e3ca0e8a76a05da6c47caaa4b))

## [8.1.2](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v8.1.1...v8.1.2) (2024-01-19)


### Bug Fixes

* mac crashTypeId ([#118](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/118)) ([afcb629](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/afcb629653a42f10559b933d5777aa1ec50a8c03))

## [8.1.1](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v8.1.0...v8.1.1) (2024-01-19)


### Bug Fixes

* post with crashTypeId ([#117](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/117)) ([737e2c3](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/737e2c37bd1c09d295f6d7aba213c494e5b80900))

# [8.1.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v8.0.2...v8.1.0) (2024-01-17)


### Features

* users ([#116](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/116)) ([c730962](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/c730962eca5605f765554f0dd3fcddb61a62ae03))

## [8.0.2](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v8.0.1...v8.0.2) (2023-11-02)


### Bug Fixes

* don't treat zip files as windows symbols ([#115](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/115)) ([4235535](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/423553509064acf0f6d42b78acd53d87c34ceaf0))

## [8.0.1](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v8.0.0...v8.0.1) (2023-10-13)


### Bug Fixes

* gzip upload headers for symsrv ([#113](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/113)) ([6670bcb](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/6670bcb1b9214752402e9a1410e2e7a5391ed5a1))

# [8.0.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v7.3.1...v8.0.0) (2023-10-09)


* feat!: s3 symserv upload support (#112) ([e26c066](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/e26c06612e54549489431c6198d917a90f32bbbd)), closes [#112](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/112)


### BREAKING CHANGES

* drop support for fs.ReadableStream, as it's not browser-compatible. Use ReadStream.toWeb(...) to convert to web-compatible ReadableStream.

## [7.3.1](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v7.3.0...v7.3.1) (2023-08-07)


### Bug Fixes

* symbol upload moduleName ([#111](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/111)) ([1728d40](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/1728d40623a28a0e7370b7e9319848d3e25871f4))

# [7.3.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v7.2.0...v7.3.0) (2023-07-26)


### Features

* expose body for file downloads ([#110](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/110)) ([57b079b](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/57b079b07118070ebb6497f4a715787882fe06fa))

# [7.2.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v7.1.0...v7.2.0) (2023-07-25)


### Features

* delete versions ([#109](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/109)) ([ece4208](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/ece4208a0745e011bf4226c80d53bf353b5b2a64))

# [7.1.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v7.0.1...v7.1.0) (2023-06-09)


### Features

* add batch reprocess support ([#107](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/107)) ([14f9359](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/14f935925d061eaa22cf6b7573be1981e920d17a))

## [7.0.1](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v7.0.0...v7.0.1) (2023-05-23)


### Bug Fixes

* parse crashTypeId as number ([#106](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/106)) ([91515b0](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/91515b004a210fd4f51ba4a84485ef57e7a4dce7))

# [7.0.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v6.1.0...v7.0.0) (2023-05-23)


### Bug Fixes

* add crashTypeId to CrashesApiRow ([#105](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/105)) ([97861c2](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/97861c2d448fe7cb8f7cf5881c296cde09c393ba))
* remove deprecated key crash properties ([#104](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/104)) ([4d63c8a](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/4d63c8af49e275cbe64eb7276b51f0684bcbb77d))


### BREAKING CHANGES

* isSubBucket, isSubKeyedStack, and subKeyDepth have been removed from KeyCrashPageData

# [6.1.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v6.0.1...v6.1.0) (2023-04-12)


### Features

* add processor field to crash upload ([#101](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/101)) ([251b44e](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/251b44ec92b7f9a1c6fea8b15b5095081eda126e))

## [6.0.1](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v6.0.0...v6.0.1) (2023-03-28)


### Bug Fixes

* should call oauth login with correct route ([#100](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/100)) ([4195f83](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/4195f833d396582f5657db555bb33467f8cecbad)), closes [#99](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/99)

# [6.0.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v5.0.0...v6.0.0) (2023-02-09)


* feat!: rename ApiDataFilter to QueryFilter (#98) ([993bf70](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/993bf70b4a089580c6b61160a4f139715784510e)), closes [#98](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/98)


### BREAKING CHANGES

* rename of public type

# [5.0.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v4.3.0...v5.0.0) (2023-02-06)


* feat!: remove EventStream (#97) ([136aad9](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/136aad9a93af3b2716f2a9ca990b00ee001e2b61)), closes [#97](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/97) [#29](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/29) [#96](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/96)


### BREAKING CHANGES

* removes EventStream

# [4.3.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v4.2.0...v4.3.0) (2023-02-03)


### Features

* update KeyCrashPageData ([#95](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/95)) ([986832d](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/986832dfb1b9072207d1a367290868dbe33bb7c4))

# [4.2.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v4.1.0...v4.2.0) (2023-02-02)


### Features

* add page data for crash and key crash ([#94](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/94)) ([c818fd1](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/c818fd10c108ceee9c7ec4fbea2c569dc1e3e0f5))

# [4.1.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v4.0.0...v4.1.0) (2023-01-29)


### Features

* add key crash client ([#93](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/93)) ([3768787](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/376878776631496b2e84ce3cc076334835bcf569))

# [4.0.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v3.0.0...v4.0.0) (2023-01-09)


* feat!: allow body reuse (#92) ([498f448](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/498f448988c03a8b5249309ec330c92d257f382a)), closes [#92](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/92)


### BREAKING CHANGES

* api client now returns Response instead of BugSplatResponse to allow cloning. BugSplatResponse `json` no longer returns type `any`.

# [3.0.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v2.1.3...v3.0.0) (2022-11-15)


* feat!: require node 18 (#88) ([01b9907](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/01b9907efa31368d24d071eed4ff242b12667f13)), closes [#88](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/88)


### BREAKING CHANGES

* requires Node.js 18 or later

## [2.1.3](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v2.1.2...v2.1.3) (2022-11-15)


### Bug Fixes

* better messages for 4xx errors ([#87](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/87)) ([115486e](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/115486e59353be23bab3a3c204597863302edcd3))

## [2.1.2](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v2.1.1...v2.1.2) (2022-11-10)


### Bug Fixes

* set retired and fullDumps correctly ([#86](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/86)) ([632e027](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/632e0271aabed7b7c818e1c107f997f968c7884a))

## [2.1.1](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v2.1.0...v2.1.1) (2022-10-19)


### Bug Fixes

* better error for invalid client id or client secret ([#84](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/84)) ([16b349a](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/16b349a44bbc651da4084e2306b801f4ac23f33a))

# [2.1.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v2.0.0...v2.1.0) (2022-10-13)


### Features

* add summary client ([#82](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/82)) ([ff1a9b3](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/ff1a9b3a94828450d0d309703afdc3e870f8befc))

# [2.0.0](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v1.1.6...v2.0.0) (2022-04-21)


### Features

* replace Symbols API Client with Versions API Client ([#76](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/76)) ([cd0fe3b](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/cd0fe3b18ae9e117b1fcc165e40a1c6c39d1a817)), closes [#75](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/75)


### BREAKING CHANGES

* we've merged the Symbols and Versions APIs to a single Versions API and thus have removed the Symbols API client.

## [1.1.6](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v1.1.5...v1.1.6) (2021-12-09)


### Bug Fixes

* add sortOrder to table-data-request ([#67](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/67)) ([80e2bde](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/80e2bde40cbc47168c5aea16ba77277c7722f192)), closes [#64](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/64)

## [1.1.5](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v1.1.4...v1.1.5) (2021-11-27)


### Bug Fixes

* add groupByCount to CrashesApiRow ([#65](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/65)) ([9caa770](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/9caa77028987ab58e95b1e8205fcef63825f8eb7)), closes [#64](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/64)

## [1.1.4](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v1.1.3...v1.1.4) (2021-11-22)


### Bug Fixes

* crashesApiRow id, stackKeyId should be type number ([#63](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/63)) ([3b98da9](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/3b98da9edd6e94802cf6f47d188b7b7192766965)), closes [#62](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/62)

## [1.1.3](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v1.1.2...v1.1.3) (2021-11-22)


### Bug Fixes

* expose TableDataFormDataBuilder ([#61](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/61)) ([a72b4a9](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/a72b4a9f1352ed5b2ea6311f2fdf422a114fb67e)), closes [#60](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/60)

## [1.1.2](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v1.1.1...v1.1.2) (2021-11-22)


### Bug Fixes

* throw more useful error if OAuthClientCredentialsApiClient fails to authenticate ([#58](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/58)) ([6c0cd4c](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/6c0cd4c69a752ad6ef28c6c3ff6ce7dff273e2a1)), closes [#52](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/52)

## [1.1.1](https://github.com/BugSplat-Git/bugsplat-js-api-client/compare/v1.1.0...v1.1.1) (2021-11-19)


### Bug Fixes

* Adds Buffer to UploadableFile union type ([#54](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/54)) ([0e023fb](https://github.com/BugSplat-Git/bugsplat-js-api-client/commit/0e023fbfed9b93cec7a0f18ed4ab3f0756143a3a)), closes [#53](https://github.com/BugSplat-Git/bugsplat-js-api-client/issues/53)
