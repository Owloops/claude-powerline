## [1.34.1](https://github.com/Owloops/claude-powerline/compare/v1.34.0...v1.34.1) (2026-12-28)


### Bug Fixes

* **formatters:** preserve Windows drive letters and trailing slashes in fish paths and avoid 100c/h burn rate ([5c4a991](https://github.com/Owloops/claude-powerline/commit/5c4a9913bf455285b37d66a2f5f0331702c85c6b))
* **pricing:** price prefixed model ids as the model they name ([2338b4f](https://github.com/Owloops/claude-powerline/commit/2338b4f1c5924df1abfb589546a1537063e774e3))
* **pricing:** price unknown models as the newest of their family ([08b8191](https://github.com/Owloops/claude-powerline/commit/08b8191a2f3311d3c27de7c8d45db48e71a61b38)), closes [#169](https://github.com/Owloops/claude-powerline/issues/169)

# [1.34.0](https://github.com/Owloops/claude-powerline/compare/v1.33.0...v1.34.0) (2026-11-28)


### Features

* **segments:** add colorBy pace to block and weekly ([119e959](https://github.com/Owloops/claude-powerline/commit/119e95940a888cf4d47e823bdeb85e9e94dd758a))
* **segments:** add warningThreshold and criticalThreshold to context, block and weekly ([eb9954d](https://github.com/Owloops/claude-powerline/commit/eb9954d78977c91d461758213f904e350a9aa208)), closes [#163](https://github.com/Owloops/claude-powerline/issues/163)
* **tui:** color block and weekly text by usage level ([cd9b08a](https://github.com/Owloops/claude-powerline/commit/cd9b08ac6284e143d2ff11ecb1d4b59ce1058c17))

# [1.33.0](https://github.com/Owloops/claude-powerline/compare/v1.32.9...v1.33.0) (2026-11-22)


### Features

* **types:** describe the current statusline fields in ClaudeHookData ([c5471ad](https://github.com/Owloops/claude-powerline/commit/c5471ad0b3160f417b98cd34c2c8ef12ba04d7c4))

## [1.32.9](https://github.com/Owloops/claude-powerline/compare/v1.32.8...v1.32.9) (2026-11-22)


### Bug Fixes

* **segments:** keep one unusable transcript line from ending a read ([e8f0ad9](https://github.com/Owloops/claude-powerline/commit/e8f0ad98d5aad3bcc7ae0652421a79ead58e07c2))


### Performance Improvements

* **segments:** stop metrics and cacheTimer from reading whole transcripts ([01ab1bd](https://github.com/Owloops/claude-powerline/commit/01ab1bd31d1cea3565441b134b2315590de0745b))

## [1.32.8](https://github.com/Owloops/claude-powerline/compare/v1.32.7...v1.32.8) (2026-11-06)


### Bug Fixes

* **context:** group the token count the same under every locale and runtime ([cd971d0](https://github.com/Owloops/claude-powerline/commit/cd971d0545eb8f3dd2cd42815acba22ba607ef97))

## [1.32.7](https://github.com/Owloops/claude-powerline/compare/v1.32.6...v1.32.7) (2026-11-06)


### Bug Fixes

* **colors:** map two-channel colors to yellow, cyan and magenta in basic ANSI ([da24491](https://github.com/Owloops/claude-powerline/commit/da24491d4784ad21a081b785e6246a555e393c9d)), closes [#ffff00](https://github.com/Owloops/claude-powerline/issues/ffff00) [#00](https://github.com/Owloops/claude-powerline/issues/00) [#ffff00](https://github.com/Owloops/claude-powerline/issues/ffff00) [#00](https://github.com/Owloops/claude-powerline/issues/00) [#00d7d7](https://github.com/Owloops/claude-powerline/issues/00d7d7)
* **session:** keep official cost when transcript usage is missing ([8fc11c4](https://github.com/Owloops/claude-powerline/commit/8fc11c45347c7022c384e73fb875ab8355701d32))
* **tui:** honor cacheTimer options in grid cells when not enabled ([7a0c306](https://github.com/Owloops/claude-powerline/commit/7a0c3066c3f9b9e7a6e726636425f6af41319edc))
* **tui:** honor thinking, agent and directory options in grid cells ([fec259b](https://github.com/Owloops/claude-powerline/commit/fec259be5d52e08c283173efa8592571929fbc14))
* **wrap:** drop the separator column from minimal segment widths ([e412d87](https://github.com/Owloops/claude-powerline/commit/e412d87d54b75726fa0d2e5f4eedf24313368fde))


### Performance Improvements

* **context:** read the transcript from its end ([3bb4f4f](https://github.com/Owloops/claude-powerline/commit/3bb4f4f0ae542df49c283c804d625002d2f653f1)), closes [#128](https://github.com/Owloops/claude-powerline/issues/128) [#128](https://github.com/Owloops/claude-powerline/issues/128)

## [1.32.6](https://github.com/Owloops/claude-powerline/compare/v1.32.5...v1.32.6) (2026-11-02)


### Bug Fixes

* **cacheTimer:** ignore local command entries when anchoring ([e8d4efc](https://github.com/Owloops/claude-powerline/commit/e8d4efc9a957889b0c93f3ce51fde216444b7862))
* **colors:** expand 3-digit hex shorthand in color conversion ([9bfbf15](https://github.com/Owloops/claude-powerline/commit/9bfbf155dff5ae406b5a7613e0a0e2ccee322152))
* **context:** ignore usage from before /compact in transcript fallback ([471c603](https://github.com/Owloops/claude-powerline/commit/471c603eea55d0f1b51397c50f484eb33165f341))
* **directory:** keep the dot of hidden dirs in fish-style paths ([b6c4060](https://github.com/Owloops/claude-powerline/commit/b6c40601aef347d8346bb95f2f1570b8a750e67c))
* **directory:** show folder name for basename style with trailing slash ([8192ac6](https://github.com/Owloops/claude-powerline/commit/8192ac6cfc52fd8cbcf75a57410b8d737812ec25))
* **metrics:** count only prompts the user sent ([788357c](https://github.com/Owloops/claude-powerline/commit/788357c9866f8e1108ee981dd6922b8abcb6ab2f))
* **metrics:** skip bash mode output too ([3b4b13f](https://github.com/Owloops/claude-powerline/commit/3b4b13f59943465cc6b1e8c04cf6cb59d34df1e2))
* **tui:** color the weekly bar from 50% like the weekly segment ([d48546e](https://github.com/Owloops/claude-powerline/commit/d48546e5289e73ceaeb98b6cb8e625d308de9d66))
* **tui:** measure wide characters as two terminal columns ([d545a26](https://github.com/Owloops/claude-powerline/commit/d545a266ccbf54d2cb3c3b87a4f579844ca57a3f))
* **tui:** show the original repo path in --worktree sessions ([bcb4fcb](https://github.com/Owloops/claude-powerline/commit/bcb4fcbf7c35af5bfd99d7c98b530ab7beff553c))

## [1.32.5](https://github.com/Owloops/claude-powerline/compare/v1.32.4...v1.32.5) (2026-10-24)


### Bug Fixes

* **tui:** build the git head parts and segment text from one ahead/behind token ([12e387e](https://github.com/Owloops/claude-powerline/commit/12e387ed1967f9c7aebb2af30153c89dca8b0f5d))
* **tui:** show conflict count in git working tree counts ([1f11397](https://github.com/Owloops/claude-powerline/commit/1f113972f2e37b75446941beef8a46a0f87681d8))
* **tui:** space the git behind count from the status icon ([d66ee23](https://github.com/Owloops/claude-powerline/commit/d66ee237d546e5a2b8633c0aca58de11b5c7c62a))

## [1.32.4](https://github.com/Owloops/claude-powerline/compare/v1.32.3...v1.32.4) (2026-10-17)


### Bug Fixes

* **budget:** pick warning marker from the displayed percentage ([7b4ce56](https://github.com/Owloops/claude-powerline/commit/7b4ce56fe32ebdf90f374189ecfa87778f081b60))
* **metrics:** pick the response time unit from the rounded value ([794ed7d](https://github.com/Owloops/claude-powerline/commit/794ed7d876af4f59705c43ff389f53905c38096f))
* **metrics:** roll response times that round to 60s over to minutes ([ea1f8bd](https://github.com/Owloops/claude-powerline/commit/ea1f8bd6393e48d617f54e5ba083da95129bfcf6))
* **segments:** keep block and weekly bars in range past 100% ([720e661](https://github.com/Owloops/claude-powerline/commit/720e66145f4d1800bf6ff5d9ff25360e73dbec7e))
* **tui:** color block and weekly bars by the rounded percentage ([a35384b](https://github.com/Owloops/claude-powerline/commit/a35384b3afc98ce5b5bb10377d173e9df930f3fd))

## [1.32.3](https://github.com/Owloops/claude-powerline/compare/v1.32.2...v1.32.3) (2026-10-10)


### Bug Fixes

* **directory:** ignore trailing separators on home and project dirs ([882e2ae](https://github.com/Owloops/claude-powerline/commit/882e2ae206b79c72d234f8b7b8b7a4341b42d8db))

## [1.32.2](https://github.com/Owloops/claude-powerline/compare/v1.32.1...v1.32.2) (2026-10-10)


### Bug Fixes

* **directory:** match home and project dirs on whole path segments ([3d57563](https://github.com/Owloops/claude-powerline/commit/3d575634763e6006e391674a22108c1b0830f6c2))
* **format:** promote to next unit when rounding reaches the boundary ([c2d262d](https://github.com/Owloops/claude-powerline/commit/c2d262d385b241e40d3482e0d9fd2e3fea65ba90))
* **git:** run git in the repo the working dir is in ([5e23c9d](https://github.com/Owloops/claude-powerline/commit/5e23c9dc48fa30fe44160cbeb4dabc7edcc40b49))
* **git:** show the branch name in a repo with no commits ([fd389ac](https://github.com/Owloops/claude-powerline/commit/fd389ac95b9915346fd898c137b09a7c379b6554))

## [1.32.1](https://github.com/Owloops/claude-powerline/compare/v1.32.0...v1.32.1) (2026-09-26)


### Bug Fixes

* **pricing:** share one in-flight GitHub fetch across concurrent callers ([497b428](https://github.com/Owloops/claude-powerline/commit/497b428077b698e26bbb8acfb75ccff1a950d06e))
* **session:** count forked agent transcripts ([d6ad457](https://github.com/Owloops/claude-powerline/commit/d6ad457ed4e0eac208a49840476b3b4bfe609567)), closes [#54](https://github.com/Owloops/claude-powerline/issues/54)


### Performance Improvements

* **session:** read only what transcripts gained since the last render ([00015a6](https://github.com/Owloops/claude-powerline/commit/00015a645cbd650232af7a919085df97585aecd5))
* **today:** read only what transcripts gained since the last render ([12fbb4d](https://github.com/Owloops/claude-powerline/commit/12fbb4dbb80103f953760a0489f1361d455e1966))

# [1.32.0](https://github.com/Owloops/claude-powerline/compare/v1.31.0...v1.32.0) (2026-09-23)


### Features

* **display:** make the autoWrap width reserve configurable ([12fcd0b](https://github.com/Owloops/claude-powerline/commit/12fcd0bea3abb8dc87bc27488fb1f68e10fde92b))
* **display:** size the tui panel from widthReserve too ([f10f453](https://github.com/Owloops/claude-powerline/commit/f10f453228af6c18a657dd3fc23ee35086216717))
* **segments:** add showPace option to block/weekly ([579250e](https://github.com/Owloops/claude-powerline/commit/579250e75d1ec3dbe080b281a423fc2760b64e01))


### Performance Improvements

* **claude:** keep only the fields consumers read from transcript lines ([61544cb](https://github.com/Owloops/claude-powerline/commit/61544cb2942cbb4a56adaacaa005c82b534058f0))
* **claude:** memoise parsed transcripts within a render ([1ab88ab](https://github.com/Owloops/claude-powerline/commit/1ab88ab8dd19198c48130cefa2e34b1b92e02ae6))
* **claude:** read only the first line when matching agent transcripts ([0de8741](https://github.com/Owloops/claude-powerline/commit/0de8741f857b0c5661749bbe28944962576cd6db))
* **pricing:** import node:https only when pricing is actually fetched ([d87afac](https://github.com/Owloops/claude-powerline/commit/d87afac48905226d0b766b10c18ee6c0e521ec84))
* **terminal-width:** read the width via ioctl instead of spawning stty ([39566f6](https://github.com/Owloops/claude-powerline/commit/39566f6677f3b542e25fb5a0c4340dd91f7b32b9))
* **terminal-width:** read tty from /proc instead of spawning ps ([46f8022](https://github.com/Owloops/claude-powerline/commit/46f8022ededffc1ad02595bc24c467db7d3d9bb4))

# [1.31.0](https://github.com/Owloops/claude-powerline/compare/v1.30.3...v1.31.0) (2026-09-12)


### Bug Fixes

* **month:** drop moon icon and pacing toggles pending follow-up PR ([ac384cb](https://github.com/Owloops/claude-powerline/commit/ac384cbb830d1a544f34e023bb9d437f87585f61)), closes [#112](https://github.com/Owloops/claude-powerline/issues/112)
* **tui:** gate today/month fetches behind their enabled flags ([fd115e6](https://github.com/Owloops/claude-powerline/commit/fd115e606d2b72d30ceef8be1586b29f5891e010))
* **usage:** cache per-day totals and share one scan between today and month ([8272bb6](https://github.com/Owloops/claude-powerline/commit/8272bb6ed71daf89a941f4007e1c2ff81fc20090))


### Features

* **month:** add monthly usage segment with budget-reactive color ([ef5a3aa](https://github.com/Owloops/claude-powerline/commit/ef5a3aaa57c640298453773007968b80717ec5a4))
* **tui:** add month to the fixed layout, drop reactive budget color ([54fb55b](https://github.com/Owloops/claude-powerline/commit/54fb55b8a16f235939356e725f1e80ba27d80548))


### Performance Improvements

* **month:** share a day-bucketed usage window with today ([6aac246](https://github.com/Owloops/claude-powerline/commit/6aac246d67a3b7bfc7d07ec3f1312f1bc808c30a))

## [1.30.3](https://github.com/Owloops/claude-powerline/compare/v1.30.2...v1.30.3) (2026-08-31)


### Bug Fixes

* **cache:** remove unused getFileModificationDate import ([0ecb4b3](https://github.com/Owloops/claude-powerline/commit/0ecb4b3aa14c851be14589b6048f02ef07b453ec))

## [1.30.2](https://github.com/Owloops/claude-powerline/compare/v1.30.1...v1.30.2) (2026-08-31)


### Bug Fixes

* **context:** model current_usage as nullable in hook payload ([4f1ef1d](https://github.com/Owloops/claude-powerline/commit/4f1ef1dbd0ef0ffefb2fd35ef6def8c185891d7a))
* **context:** use Claude Code's context_window_size when current_usage is absent ([808ff7b](https://github.com/Owloops/claude-powerline/commit/808ff7b1e124c7d93a5edd3dfde3a14cdabf7e83))
* **pricing:** price 1h cache writes at the cache_write_1h rate ([19875b7](https://github.com/Owloops/claude-powerline/commit/19875b78d7fa336905996e44147f798b7159044e)), closes [#104](https://github.com/Owloops/claude-powerline/issues/104)
* **session:** deduplicate transcript entries when summing session usage ([f7a107c](https://github.com/Owloops/claude-powerline/commit/f7a107c46882d9bbd8ff1fd420ae96fc7e636071)), closes [#103](https://github.com/Owloops/claude-powerline/issues/103) [#106](https://github.com/Owloops/claude-powerline/issues/106)
* **tui:** honor session costSource in TUI renderers ([10dd03a](https://github.com/Owloops/claude-powerline/commit/10dd03ac6421c32965348c0306bda1a00f45afbf)), closes [#105](https://github.com/Owloops/claude-powerline/issues/105)

## [1.30.1](https://github.com/Owloops/claude-powerline/compare/v1.30.0...v1.30.1) (2026-08-10)


### Bug Fixes

* **tui:** accept git.worktree in grid cells ([5c99c49](https://github.com/Owloops/claude-powerline/commit/5c99c4965ba523f68101358e8b1b2c776661bee2)), closes [#95](https://github.com/Owloops/claude-powerline/issues/95) [#100](https://github.com/Owloops/claude-powerline/issues/100)

# [1.30.0](https://github.com/Owloops/claude-powerline/compare/v1.29.0...v1.30.0) (2026-08-10)


### Features

* **segments:** add outputStyle segment showing the active output style ([87f6461](https://github.com/Owloops/claude-powerline/commit/87f64617ec142e569bbac70635dd82d00763bb97))

# [1.29.0](https://github.com/Owloops/claude-powerline/compare/v1.28.0...v1.29.0) (2026-07-28)


### Bug Fixes

* **cache:** include agent transcripts in the invalidation mtime check ([2029576](https://github.com/Owloops/claude-powerline/commit/2029576402de73227a8bd316008c9b7f65a7c0c4)), closes [#98](https://github.com/Owloops/claude-powerline/issues/98)


### Features

* **git:** add showWorktree to surface the indicator without showRepoName ([8cf7981](https://github.com/Owloops/claude-powerline/commit/8cf7981a6d36bc196fc67a9df2fdea311f52f984)), closes [#94](https://github.com/Owloops/claude-powerline/issues/94)

# [1.28.0](https://github.com/Owloops/claude-powerline/compare/v1.27.1...v1.28.0) (2026-07-14)


### Features

* **models:** prettify Fable and Mythos model names ([d71e236](https://github.com/Owloops/claude-powerline/commit/d71e2362a07f79a9e25cc7f4da81d4c3ec159579))

## [1.27.1](https://github.com/Owloops/claude-powerline/compare/v1.27.0...v1.27.1) (2026-07-11)


### Bug Fixes

* **tui:** honor cache timer remaining mode ([d7c68cf](https://github.com/Owloops/claude-powerline/commit/d7c68cf1a68fe79349e9a3900446820878ca669b))

# [1.27.0](https://github.com/Owloops/claude-powerline/compare/v1.26.0...v1.27.0) (2026-05-25)


### Features

* **cache-timer:** add remaining displayMode + TTL autodetect ([#85](https://github.com/Owloops/claude-powerline/issues/85)) ([45b2119](https://github.com/Owloops/claude-powerline/commit/45b2119d839f9db1ec4f23d33f3fdbf4f63899b1))
* **segments:** add showUnits option to session/today tokens display ([#88](https://github.com/Owloops/claude-powerline/issues/88)) ([3375292](https://github.com/Owloops/claude-powerline/commit/3375292161d7c0f3a4945d6ef5227409efd5d3cb)), closes [#87](https://github.com/Owloops/claude-powerline/issues/87)

# [1.26.0](https://github.com/Owloops/claude-powerline/compare/v1.25.2...v1.26.0) (2026-04-28)


### Features

* **agent:** add agent.name segment for subagent sessions ([20926b4](https://github.com/Owloops/claude-powerline/commit/20926b457a3a4b114802e7dd2b4caa5ddef64d6f))
* **budget:** add showPercentage / showValue toggles on BudgetItemConfig ([2a86786](https://github.com/Owloops/claude-powerline/commit/2a8678694a03dbd9c16661849568a9e3de0938c7)), closes [#73](https://github.com/Owloops/claude-powerline/issues/73)
* **cache-timer:** add cacheTimer segment showing time since last turn ([820ff6c](https://github.com/Owloops/claude-powerline/commit/820ff6cadb6bb15f71dcf08ad08d8a606c1e1c99))
* **config:** add showIcons / per-segment showIcon option ([50e803f](https://github.com/Owloops/claude-powerline/commit/50e803fb5b66c08b022919135a5e84b4a87b4834)), closes [#72](https://github.com/Owloops/claude-powerline/issues/72)
* **directory:** show repo path in --worktree sessions ([6020bd0](https://github.com/Owloops/claude-powerline/commit/6020bd05ef0b4333ac88fa0fa73f42cb3df8e582))
* **theme:** add optional bold to segment color entries ([1f1ff29](https://github.com/Owloops/claude-powerline/commit/1f1ff291140124ee9b0efb5a2a9f3368d1c66c73))
* **thinking:** combined extended-thinking segment with effort ([be4e705](https://github.com/Owloops/claude-powerline/commit/be4e7050ce7d677ba8fe66da13518788e554eee0))

## [1.25.2](https://github.com/Owloops/claude-powerline/compare/v1.25.1...v1.25.2) (2026-04-20)


### Bug Fixes

* add powerline studio section with demo gif ([f5d41ee](https://github.com/Owloops/claude-powerline/commit/f5d41ee1c413973685a69a1f3d4861f2d5f15d72))

## [1.25.1](https://github.com/Owloops/claude-powerline/compare/v1.25.0...v1.25.1) (2026-04-14)


### Bug Fixes

* rename git.info to git.headVal for consistency ([#80](https://github.com/Owloops/claude-powerline/issues/80)) ([086beb4](https://github.com/Owloops/claude-powerline/commit/086beb4f518fc7545005c5d3b032867856eae615))

# [1.25.0](https://github.com/Owloops/claude-powerline/compare/v1.24.4...v1.25.0) (2026-04-14)


### Features

* add browser-safe entry point and TUI grid helpers ([#78](https://github.com/Owloops/claude-powerline/issues/78)) ([65d52d1](https://github.com/Owloops/claude-powerline/commit/65d52d15f85dc481f5d2165050771e894fadb957))

## [1.24.4](https://github.com/Owloops/claude-powerline/compare/v1.24.3...v1.24.4) (2026-04-08)


### Bug Fixes

* **block:** remove transcript fallback, use native rate limits only ([6697e5d](https://github.com/Owloops/claude-powerline/commit/6697e5dca6c58eaba06ab4ffb61771d96156a955))

## [1.24.3](https://github.com/Owloops/claude-powerline/compare/v1.24.2...v1.24.3) (2026-04-08)


### Bug Fixes

* **tui:** remove hardcoded custom colors from templates and restrict part colors to custom theme ([2248025](https://github.com/Owloops/claude-powerline/commit/2248025e6a17916ed7b2d61a6b6ce7b6ef285cb3))

## [1.24.2](https://github.com/Owloops/claude-powerline/compare/v1.24.1...v1.24.2) (2026-04-08)


### Bug Fixes

* **docs:** replace em dashes with standard punctuation in README ([10a516a](https://github.com/Owloops/claude-powerline/commit/10a516afa29b975d468058a6ef8d774853aab06a))

## [1.24.1](https://github.com/Owloops/claude-powerline/compare/v1.24.0...v1.24.1) (2026-04-08)


### Bug Fixes

* **tui:** crash when custom theme has fg-only color entries ([04745a5](https://github.com/Owloops/claude-powerline/commit/04745a55e59e28965d01ce8faf11ba2f0c494ab9))

# [1.24.0](https://github.com/Owloops/claude-powerline/compare/v1.23.5...v1.24.0) (2026-04-08)


### Features

* CSS Grid-like layout engine for TUI panels ([#76](https://github.com/Owloops/claude-powerline/issues/76)) ([776e377](https://github.com/Owloops/claude-powerline/commit/776e3776fec22d2a00d17e1b8cccd4d01a6b5c45))

## [1.23.5](https://github.com/Owloops/claude-powerline/compare/v1.23.4...v1.23.5) (2026-04-02)


### Bug Fixes

* **docs:** replace per-theme screenshots with unified theme and style images ([74a52fd](https://github.com/Owloops/claude-powerline/commit/74a52fd69249f72e43ac6db2465b8b755240f3f2))

## [1.23.4](https://github.com/Owloops/claude-powerline/compare/v1.23.3...v1.23.4) (2026-04-02)


### Bug Fixes

* **docs:** remove redundant features section from readme ([4a09117](https://github.com/Owloops/claude-powerline/commit/4a0911735cb7a24b08b84737229e01c2872c9962))

## [1.23.3](https://github.com/Owloops/claude-powerline/compare/v1.23.2...v1.23.3) (2026-04-02)


### Bug Fixes

* **plugin:** verify binary before use and add theme previews ([848582f](https://github.com/Owloops/claude-powerline/commit/848582f9fe14cc4387659e4c8ba3152b2581e7ee))

## [1.23.2](https://github.com/Owloops/claude-powerline/compare/v1.23.1...v1.23.2) (2026-04-02)


### Bug Fixes

* **docs:** correct plugin install commands in readme ([a4f6256](https://github.com/Owloops/claude-powerline/commit/a4f62569e62986473015fc69a8dd44cb2e328e4e))

## [1.23.1](https://github.com/Owloops/claude-powerline/compare/v1.23.0...v1.23.1) (2026-04-02)


### Bug Fixes

* **plugin:** add marketplace.json for plugin discovery ([b99ea4e](https://github.com/Owloops/claude-powerline/commit/b99ea4e76ce114966efad10ba54f61f9fe8ae8f5))

# [1.23.0](https://github.com/Owloops/claude-powerline/compare/v1.22.1...v1.23.0) (2026-04-02)


### Features

* **plugin:** add setup wizard with /powerline command ([249b8ae](https://github.com/Owloops/claude-powerline/commit/249b8ae68a6125ee2f8d974e147328b57a09bae0))

## [1.22.1](https://github.com/Owloops/claude-powerline/compare/v1.22.0...v1.22.1) (2026-04-02)


### Bug Fixes

* **context:** prefer native used_percentage from hook data ([25dc1ec](https://github.com/Owloops/claude-powerline/commit/25dc1ec7663ffe17fd0663846283296b3bbb30a6))

# [1.22.0](https://github.com/Owloops/claude-powerline/compare/v1.21.2...v1.22.0) (2026-04-01)


### Bug Fixes

* **style:** apply prettier formatting to rate limits changes ([dab2d78](https://github.com/Owloops/claude-powerline/commit/dab2d78836ec3895173819896e553fad6bcd0899))


### Features

* **segment:** add native rate limits support and weekly segment ([03e65d6](https://github.com/Owloops/claude-powerline/commit/03e65d6dfbeaa853026050ca86caa0ab42559c59))

## [1.21.2](https://github.com/Owloops/claude-powerline/compare/v1.21.1...v1.21.2) (2026-03-30)


### Bug Fixes

* **pricing:** use actual cache pricing from litellm and drop legacy claude-3 models ([775ef07](https://github.com/Owloops/claude-powerline/commit/775ef074a866641526c498eafbaf4e2bbaf43733))

## [1.21.1](https://github.com/Owloops/claude-powerline/compare/v1.21.0...v1.21.1) (2026-03-23)


### Bug Fixes

* **build:** migrate from tsup to tsdown ([b076793](https://github.com/Owloops/claude-powerline/commit/b0767939b671518a5cd22e59515338525a63f61e))
* **lint:** wire up eslint-plugin-prettier ([c204128](https://github.com/Owloops/claude-powerline/commit/c204128749769ad07db071791124067bfabe8d9f))
* **style:** apply prettier formatting and clean up tsconfig ([4d2622d](https://github.com/Owloops/claude-powerline/commit/4d2622d2ea3f37f95a55f213fa400c30f869b1e5))

# [1.21.0](https://github.com/Owloops/claude-powerline/compare/v1.20.1...v1.21.0) (2026-03-23)


### Features

* **segment:** add session id segment ([#69](https://github.com/Owloops/claude-powerline/issues/69)) ([27ab7f7](https://github.com/Owloops/claude-powerline/commit/27ab7f733d877549e3f9fb3bc441ca298e4e4212))

## [1.20.1](https://github.com/Owloops/claude-powerline/compare/v1.20.0...v1.20.1) (2026-03-18)


### Bug Fixes

* **pricing:** add opus 4.5/4.6 and sonnet 4.6 to offline pricing and fuzzy match ([#71](https://github.com/Owloops/claude-powerline/issues/71)) ([9ce358c](https://github.com/Owloops/claude-powerline/commit/9ce358c1b7f8a904851c24634f464dd74795876d))

# [1.20.0](https://github.com/Owloops/claude-powerline/compare/v1.19.6...v1.20.0) (2026-03-18)


### Features

* add TUI panel display mode ([#70](https://github.com/Owloops/claude-powerline/issues/70)) ([74c7b63](https://github.com/Owloops/claude-powerline/commit/74c7b63493703fdb772886252a692e772c06435e))

## [1.19.6](https://github.com/Owloops/claude-powerline/compare/v1.19.5...v1.19.6) (2026-03-12)


### Bug Fixes

* **context:** default percentageMode based on display style ([8efe45f](https://github.com/Owloops/claude-powerline/commit/8efe45f5eeb767caa2551b224e9b8268ce8e541c))

## [1.19.5](https://github.com/Owloops/claude-powerline/compare/v1.19.4...v1.19.5) (2026-03-12)


### Bug Fixes

* **context:** add configurable percentageMode for remaining vs used display ([d811c31](https://github.com/Owloops/claude-powerline/commit/d811c3158901e5d608cadb959a509376618fb5ae))

## [1.19.4](https://github.com/Owloops/claude-powerline/compare/v1.19.3...v1.19.4) (2026-03-12)


### Bug Fixes

* **git:** correct gitDir resolution and operation detection in worktrees ([#63](https://github.com/Owloops/claude-powerline/issues/63)) ([5d6f694](https://github.com/Owloops/claude-powerline/commit/5d6f694a5d34e9f6b9eafa3c78945ab9e8f3f3a1))

## [1.19.3](https://github.com/Owloops/claude-powerline/compare/v1.19.2...v1.19.3) (2026-03-12)


### Bug Fixes

* **context:** add explicit autocompactBuffer default to config files ([3070dc2](https://github.com/Owloops/claude-powerline/commit/3070dc28080ee8daf3c322ad240a2576539a6036))
* **context:** make autocompact buffer configurable via segment config ([d42b60d](https://github.com/Owloops/claude-powerline/commit/d42b60da199fd74e81e3642c96f7d2bca03bc6a4))

## [1.19.2](https://github.com/Owloops/claude-powerline/compare/v1.19.1...v1.19.2) (2026-03-12)


### Bug Fixes

* **context:** use autocompact buffer instead of 0.75 factor for usable context ([#64](https://github.com/Owloops/claude-powerline/issues/64)) ([5e34e69](https://github.com/Owloops/claude-powerline/commit/5e34e696ac3fe2cad7c1fdcd7453cf6e4eaecec0))

## [1.19.1](https://github.com/Owloops/claude-powerline/compare/v1.19.0...v1.19.1) (2026-03-12)


### Bug Fixes

* fish-style directory shows full path for projects outside $HOME ([#67](https://github.com/Owloops/claude-powerline/issues/67)) ([83faa43](https://github.com/Owloops/claude-powerline/commit/83faa4363033844dc6f2f99baca5b78da8c6bb81)), closes [#66](https://github.com/Owloops/claude-powerline/issues/66)

# [1.19.0](https://github.com/Owloops/claude-powerline/compare/v1.18.0...v1.19.0) (2026-02-27)


### Features

* add env segment to display environment variables ([#59](https://github.com/Owloops/claude-powerline/issues/59)) ([e5e9d71](https://github.com/Owloops/claude-powerline/commit/e5e9d716a7890231c882bf7b618ea6e88d49cb99)), closes [#42](https://github.com/Owloops/claude-powerline/issues/42)

# [1.18.0](https://github.com/Owloops/claude-powerline/compare/v1.17.2...v1.18.0) (2026-02-27)


### Features

* **context:** add blocks-line display style ([#61](https://github.com/Owloops/claude-powerline/issues/61)) ([d9cde4c](https://github.com/Owloops/claude-powerline/commit/d9cde4cdb5510709660be1cbcdb4d27f1b7bef04))

## [1.17.2](https://github.com/Owloops/claude-powerline/compare/v1.17.1...v1.17.2) (2026-02-18)


### Bug Fixes

* **usage:** include subagent tokens in usage calculations ([#56](https://github.com/Owloops/claude-powerline/issues/56)) ([181b045](https://github.com/Owloops/claude-powerline/commit/181b04546d9a8535c39af600447209544f402f2c))

## [1.17.1](https://github.com/Owloops/claude-powerline/compare/v1.17.0...v1.17.1) (2026-02-18)


### Bug Fixes

* **session:** look in <session-uuid>/subagents/ for agent transcripts ([#54](https://github.com/Owloops/claude-powerline/issues/54)) ([2c3cb27](https://github.com/Owloops/claude-powerline/commit/2c3cb277bb8922fd9bdee3848282d739bb08b346)), closes [#53](https://github.com/Owloops/claude-powerline/issues/53)

# [1.17.0](https://github.com/Owloops/claude-powerline/compare/v1.16.1...v1.17.0) (2026-02-18)


### Bug Fixes

* check both ~/.config/claude and ~/.claude paths independently ([#51](https://github.com/Owloops/claude-powerline/issues/51)) ([7b8e031](https://github.com/Owloops/claude-powerline/commit/7b8e031216fc44628db4be2c9016e45eff6a68cc)), closes [#47](https://github.com/Owloops/claude-powerline/issues/47)
* **ci:** use GH_TOKEN to bypass branch protection for automated pushes ([#55](https://github.com/Owloops/claude-powerline/issues/55)) ([fcf6619](https://github.com/Owloops/claude-powerline/commit/fcf661922532831209617362435d3113f02c1a42))
* **tests:** use path.join in config test mocks for cross-platform compat ([#52](https://github.com/Owloops/claude-powerline/issues/52)) ([36e2f72](https://github.com/Owloops/claude-powerline/commit/36e2f72e6f0a1332d42ee912842ad6445b75c691))


### Features

* **context:** add 8 bar display styles for context segment ([01aaa74](https://github.com/Owloops/claude-powerline/commit/01aaa746b18bc5af3070fa24895696e2eb98267e))

## [1.16.1](https://github.com/Owloops/claude-powerline/compare/v1.16.0...v1.16.1) (2026-01-15)


### Bug Fixes

* various display improvements ([#43](https://github.com/Owloops/claude-powerline/issues/43)) ([c3d5cc7](https://github.com/Owloops/claude-powerline/commit/c3d5cc7a1aeb3dcee2da49a7ebfeb13cf92dbdba))

# [1.16.0](https://github.com/Owloops/claude-powerline/compare/v1.15.0...v1.16.0) (2026-01-08)


### Features

* **config:** support both --arg=value and --arg value CLI syntax ([#40](https://github.com/Owloops/claude-powerline/issues/40)) ([0914abe](https://github.com/Owloops/claude-powerline/commit/0914abe4856adb8d8bc21ad2a85e85df6a05aeed))

# [1.15.0](https://github.com/Owloops/claude-powerline/compare/v1.14.0...v1.15.0) (2026-01-08)


### Features

* **context:** add progress bar display style option ([#41](https://github.com/Owloops/claude-powerline/issues/41)) ([3640179](https://github.com/Owloops/claude-powerline/commit/3640179ab429d1272c470788addcd8a956775f29))

# [1.14.0](https://github.com/Owloops/claude-powerline/compare/v1.13.3...v1.14.0) (2026-01-08)


### Features

* **context:** color-code context usage by percentage thresholds ([0faca87](https://github.com/Owloops/claude-powerline/commit/0faca87c3ebc2d11271ab7dbc49092f566883a26))

## [1.13.3](https://github.com/Owloops/claude-powerline/compare/v1.13.2...v1.13.3) (2026-01-08)


### Bug Fixes

* **model:** parse provider model ids to friendly display names ([214e53b](https://github.com/Owloops/claude-powerline/commit/214e53b11bc1cc9aa1ad272e68b60011e2fcec5b))

## [1.13.2](https://github.com/Owloops/claude-powerline/compare/v1.13.1...v1.13.2) (2025-12-18)


### Bug Fixes

* **display:** add configurable padding option for segment spacing ([e48169b](https://github.com/Owloops/claude-powerline/commit/e48169b87d52e4a262c13813cfbc7beb1686b4c5))

## [1.13.1](https://github.com/Owloops/claude-powerline/compare/v1.13.0...v1.13.1) (2025-12-16)


### Bug Fixes

* **config:** expand tilde in --config path ([fdba077](https://github.com/Owloops/claude-powerline/commit/fdba077b0cc2787dd373af6f2b3fcf0cca886b37))

# [1.13.0](https://github.com/Owloops/claude-powerline/compare/v1.12.0...v1.13.0) (2025-12-16)


### Features

* **context:** use native context_window data from Claude Code 2.0.65+ ([#31](https://github.com/Owloops/claude-powerline/issues/31)) ([cb19f48](https://github.com/Owloops/claude-powerline/commit/cb19f48b6893ea4da0864d8f5c579dd4139e1a0f))

# [1.12.0](https://github.com/Owloops/claude-powerline/compare/v1.11.2...v1.12.0) (2025-12-11)


### Features

* **directory:** add fish-style path abbreviation option ([5a3e1b6](https://github.com/Owloops/claude-powerline/commit/5a3e1b69d64a63a310f4f79b27912b544eaa05d5))

## [1.11.2](https://github.com/Owloops/claude-powerline/compare/v1.11.1...v1.11.2) (2025-12-09)


### Bug Fixes

* **text-mode:** use S and V symbols for session and version segments ([c78da54](https://github.com/Owloops/claude-powerline/commit/c78da542fdd6395fe16b7c1f19c59dff83ed08d2))

## [1.11.1](https://github.com/Owloops/claude-powerline/compare/v1.11.0...v1.11.1) (2025-12-09)


### Bug Fixes

* **autowrap:** reserve 20% terminal width for right-side ui elements ([9ae542d](https://github.com/Owloops/claude-powerline/commit/9ae542dd07b82c86184134a8e6befa5c566684bf))

# [1.11.0](https://github.com/Owloops/claude-powerline/compare/v1.10.1...v1.11.0) (2025-12-07)


### Features

* add gruvbox theme ([8f1ef4c](https://github.com/Owloops/claude-powerline/commit/8f1ef4c0e407b7e0b0c1c25239553bff3d2620d4))

## [1.10.1](https://github.com/Owloops/claude-powerline/compare/v1.10.0...v1.10.1) (2025-12-07)


### Bug Fixes

* include subagent costs in session segment calculation ([e03a08a](https://github.com/Owloops/claude-powerline/commit/e03a08a1734fa46bfd2a16a0fa47f72dcaad227c))

# [1.10.0](https://github.com/Owloops/claude-powerline/compare/v1.9.19...v1.10.0) (2025-12-07)


### Bug Fixes

* resolve eslint no-control-regex error ([ef0503b](https://github.com/Owloops/claude-powerline/commit/ef0503b7e83e70be03e6943bed6a2cb2efd3b825))


### Features

* add auto-wrap layout based on terminal width ([1bc0a93](https://github.com/Owloops/claude-powerline/commit/1bc0a930d82075fa45d4b2a29a12cd9f47a138ef))

## [1.9.19](https://github.com/Owloops/claude-powerline/compare/v1.9.18...v1.9.19) (2025-11-16)


### Bug Fixes

* **display:** add text charset mode for terminals without nerd fonts ([3e3943a](https://github.com/Owloops/claude-powerline/commit/3e3943ae2081e4b27ca064ed9d61e3cdf6f5d229))

## [1.9.18](https://github.com/Owloops/claude-powerline/compare/v1.9.17...v1.9.18) (2025-11-16)


### Bug Fixes

* **git:** prevent lock file creation with GIT_OPTIONAL_LOCKS ([#26](https://github.com/Owloops/claude-powerline/issues/26)) ([876f793](https://github.com/Owloops/claude-powerline/commit/876f7931cbb0453be9690509bd9d3c9c59518860))

## [1.9.17](https://github.com/Owloops/claude-powerline/compare/v1.9.16...v1.9.17) (2025-10-16)


### Bug Fixes

* **colors:** implement NO_COLOR and FORCE_COLOR standards compliance ([6fbc322](https://github.com/Owloops/claude-powerline/commit/6fbc32221f7a2989c88efd067a6cc413a437b5c3))

## [1.9.16](https://github.com/Owloops/claude-powerline/compare/v1.9.15...v1.9.16) (2025-10-16)


### Bug Fixes

* **pricing:** add haiku 4.5 and sonnet 4.5 model support ([a82f557](https://github.com/Owloops/claude-powerline/commit/a82f5571f2aac67978a60355033622a4d86085bc))

## [1.9.15](https://github.com/Owloops/claude-powerline/compare/v1.9.14...v1.9.15) (2025-09-22)


### Bug Fixes

* demo gif ([60f13f1](https://github.com/Owloops/claude-powerline/commit/60f13f177d94ee53d982f5d8eeff0c8568c3fcee))

## [1.9.14](https://github.com/Owloops/claude-powerline/compare/v1.9.13...v1.9.14) (2025-09-12)


### Bug Fixes

* ensure budget limit percentages display consistently across session and block segments ([9ad393f](https://github.com/Owloops/claude-powerline/commit/9ad393fb749275a2f49a89cc7419605b54bd3343))

## [1.9.13](https://github.com/Owloops/claude-powerline/compare/v1.9.12...v1.9.13) (2025-09-04)


### Bug Fixes

* remove font installer and document nerd fonts as requirement ([1ffdbba](https://github.com/Owloops/claude-powerline/commit/1ffdbba9ebd3ef38e7f8243c67d75ab285473d59))

## [1.9.12](https://github.com/Owloops/claude-powerline/compare/v1.9.11...v1.9.12) (2025-09-02)


### Bug Fixes

* add capsule style with pill-shaped segments ([46ace72](https://github.com/Owloops/claude-powerline/commit/46ace720cac0202f47d8eac58d6893ae838dff85))

## [1.9.11](https://github.com/Owloops/claude-powerline/compare/v1.9.10...v1.9.11) (2025-09-02)


### Bug Fixes

* add git repository detection from subdirectories ([fe0b89c](https://github.com/Owloops/claude-powerline/commit/fe0b89ca3cb19adb4808f336f97bc8df3f887aa6))

## [1.9.10](https://github.com/Owloops/claude-powerline/compare/v1.9.9...v1.9.10) (2025-09-01)


### Bug Fixes

* add sea build in gitignore ([96bd0e4](https://github.com/Owloops/claude-powerline/commit/96bd0e488701db5455d96295bb85613ecdc58cd4))

## [1.9.9](https://github.com/Owloops/claude-powerline/compare/v1.9.8...v1.9.9) (2025-08-27)


### Bug Fixes

* add live demo gif and improve readme organization ([7c02c18](https://github.com/Owloops/claude-powerline/commit/7c02c18a40718a651fa40e960ea81c20b086ec19))

## [1.9.8](https://github.com/Owloops/claude-powerline/compare/v1.9.7...v1.9.8) (2025-08-27)


### Bug Fixes

* remove redundancy and improve documentation clarity ([23d5a21](https://github.com/Owloops/claude-powerline/commit/23d5a21649b35675f59617f3708633d92fcda13c))

## [1.9.7](https://github.com/Owloops/claude-powerline/compare/v1.9.6...v1.9.7) (2025-08-27)


### Bug Fixes

* improve readme structure and organization ([5677258](https://github.com/Owloops/claude-powerline/commit/56772583fb05d1d39f97fb06f2776004523a4f48))

## [1.9.6](https://github.com/Owloops/claude-powerline/compare/v1.9.5...v1.9.6) (2025-08-27)


### Bug Fixes

* add configurable model context limits to fix sonnet 1m context percentages ([8e12362](https://github.com/Owloops/claude-powerline/commit/8e12362ca71844a2513d38c77184de459dd3b36d))

## [1.9.5](https://github.com/Owloops/claude-powerline/compare/v1.9.4...v1.9.5) (2025-08-25)


### Bug Fixes

* add color depth-optimized theme variants for terminal compatibility ([8d37da5](https://github.com/Owloops/claude-powerline/commit/8d37da5b799127b86e4dd8d546f6a3f1b042345a))
* isolate test environment variables for CI compatibility ([ed0b292](https://github.com/Owloops/claude-powerline/commit/ed0b2929bc9121fd6e05ca45eb869114b1d9a0d8))

## [1.9.4](https://github.com/Owloops/claude-powerline/compare/v1.9.3...v1.9.4) (2025-08-22)


### Bug Fixes

* include cache tokens in burn rate calculation ([3050149](https://github.com/Owloops/claude-powerline/commit/30501492a643380b44c5093d1c2a6df3c5cad694))

## [1.9.3](https://github.com/Owloops/claude-powerline/compare/v1.9.2...v1.9.3) (2025-08-22)


### Bug Fixes

* performance report doc ([85afa34](https://github.com/Owloops/claude-powerline/commit/85afa34a35e0dd7191495ea539011307f49ddcd2))

## [1.9.2](https://github.com/Owloops/claude-powerline/compare/v1.9.1...v1.9.2) (2025-08-22)


### Bug Fixes

* add unified budget system with cost and token limits for all segments ([fe80730](https://github.com/Owloops/claude-powerline/commit/fe8073007fa2a8877a53de9d60c1f353a608e148))

## [1.9.1](https://github.com/Owloops/claude-powerline/compare/v1.9.0...v1.9.1) (2025-08-22)


### Bug Fixes

* add explicit ccusage and official cost data options for session segment ([968db3e](https://github.com/Owloops/claude-powerline/commit/968db3e62377d2789860fe8b437759c0c9e7e50a))
* improve stale cache lock detection for better performance ([83eef85](https://github.com/Owloops/claude-powerline/commit/83eef85d6a4b44f91af087e14e6edf26b9ec69ed))


### Reverts

* Revert "feat: use authentic hook data and remove pricing service" ([b492350](https://github.com/Owloops/claude-powerline/commit/b492350dc0123dd70b0ee2a149d89b2d28415d26))

# [1.9.0](https://github.com/Owloops/claude-powerline/compare/v1.8.0...v1.9.0) (2025-08-22)


### Features

* use authentic hook data and remove pricing service ([be45e23](https://github.com/Owloops/claude-powerline/commit/be45e234a742096e1e63d22f813bbafa2cceee8c))

# [1.8.0](https://github.com/Owloops/claude-powerline/compare/v1.7.10...v1.8.0) (2025-08-21)


### Features

* add 24h ttl for pricing cache ([7bb06a1](https://github.com/Owloops/claude-powerline/commit/7bb06a1f67d41044fd439ebf9c32bd899383ddfe))

## [1.7.10](https://github.com/Owloops/claude-powerline/compare/v1.7.9...v1.7.10) (2025-08-21)


### Bug Fixes

* remove git caching for real-time data ([415bfda](https://github.com/Owloops/claude-powerline/commit/415bfda71ae8eef6d08a92ceeda49d179d91253f))

## [1.7.9](https://github.com/Owloops/claude-powerline/compare/v1.7.8...v1.7.9) (2025-08-21)


### Bug Fixes

* improve git cache invalidation to track remote refs ([53dc664](https://github.com/Owloops/claude-powerline/commit/53dc664a7888b421a598466687156d78cf9290e4))

## [1.7.8](https://github.com/Owloops/claude-powerline/compare/v1.7.7...v1.7.8) (2025-08-21)


### Bug Fixes

* add hook data total cost as a fallback ([8906cf7](https://github.com/Owloops/claude-powerline/commit/8906cf7b8744b704ef19ba114b39212ff53f0e9c))

## [1.7.7](https://github.com/Owloops/claude-powerline/compare/v1.7.6...v1.7.7) (2025-08-21)


### Bug Fixes

* add hook data optimization for metrics segment with lines added/removed tracking ([27ecf72](https://github.com/Owloops/claude-powerline/commit/27ecf72ad3a0617dc381f97188b992c35336dcc8))

## [1.7.6](https://github.com/Owloops/claude-powerline/compare/v1.7.5...v1.7.6) (2025-08-21)


### Bug Fixes

* optimize version segment to use hook data instead of external command ([40fa808](https://github.com/Owloops/claude-powerline/commit/40fa808d44d63f720e466fbb5d8fa5b8d9021c15))
* version tests ([dc354fe](https://github.com/Owloops/claude-powerline/commit/dc354fe2b6b6716e5ca0414ff8e0ef66fb22470a))

## [1.7.5](https://github.com/Owloops/claude-powerline/compare/v1.7.4...v1.7.5) (2025-08-21)


### Bug Fixes

* optimize today segment with efficient file and time filters ([5e281f2](https://github.com/Owloops/claude-powerline/commit/5e281f20968bcc868df7fff8af225a0821d59fb0))

## [1.7.4](https://github.com/Owloops/claude-powerline/compare/v1.7.3...v1.7.4) (2025-08-21)


### Bug Fixes

* optimize git operations with hybrid sequential/parallel execution strategy ([c626e40](https://github.com/Owloops/claude-powerline/commit/c626e40dacf4fdad9018bcb0a6e1c1113e4834d6))

## [1.7.3](https://github.com/Owloops/claude-powerline/compare/v1.7.2...v1.7.3) (2025-08-21)


### Bug Fixes

* version caching ([35c98d8](https://github.com/Owloops/claude-powerline/commit/35c98d80669b8414bbd1201afdd2e9fab7124814))

## [1.7.2](https://github.com/Owloops/claude-powerline/compare/v1.7.1...v1.7.2) (2025-08-21)


### Bug Fixes

* benchmark table, defaults and segments test ([23a989b](https://github.com/Owloops/claude-powerline/commit/23a989b5b87e739652aa2da1440079fceaf4663e))
* default config benchmark in readme ([6c598ed](https://github.com/Owloops/claude-powerline/commit/6c598edc313336e1c03613dcb066c2de95074030))

## [1.7.1](https://github.com/Owloops/claude-powerline/compare/v1.7.0...v1.7.1) (2025-08-21)


### Bug Fixes

* implement smart cache invalidation and optimize pricing lookups ([92b16af](https://github.com/Owloops/claude-powerline/commit/92b16af6f774b5cd8230b2927814a5a70a51b026))
* tests and add benchmark script ([3e2c6db](https://github.com/Owloops/claude-powerline/commit/3e2c6dbe605a09ce885cd7e59e0569b7dd8649f1))

# [1.7.0](https://github.com/Owloops/claude-powerline/compare/v1.6.9...v1.7.0) (2025-08-21)


### Features

* optimize segment caching with memory-only for time-sensitive data and dual caching for stable data ([a1c0051](https://github.com/Owloops/claude-powerline/commit/a1c0051739b5b26f09aeeb325615e0b36e1b1a14))

## [1.6.9](https://github.com/Owloops/claude-powerline/compare/v1.6.8...v1.6.9) (2025-08-21)


### Bug Fixes

* invalid json in example settings usage ([#13](https://github.com/Owloops/claude-powerline/issues/13)) ([be985f1](https://github.com/Owloops/claude-powerline/commit/be985f1f397000a91f851d4e3129473ae75839cd))

## [1.6.8](https://github.com/Owloops/claude-powerline/compare/v1.6.7...v1.6.8) (2025-08-20)


### Bug Fixes

* improve git branch detection with fallback for older versions ([8b7fd90](https://github.com/Owloops/claude-powerline/commit/8b7fd90b60c73d6adce1f997130bec433a3d7ebd))

## [1.6.7](https://github.com/Owloops/claude-powerline/compare/v1.6.6...v1.6.7) (2025-08-19)


### Bug Fixes

* improve README segment configuration readability with separators ([8f11c3a](https://github.com/Owloops/claude-powerline/commit/8f11c3a12c73430120bfd6c311a0ba104098f8b0))

## [1.6.6](https://github.com/Owloops/claude-powerline/compare/v1.6.5...v1.6.6) (2025-08-19)


### Bug Fixes

* move time formatting functions to utils/formatters ([a8d5943](https://github.com/Owloops/claude-powerline/commit/a8d5943ceb33e3b40a79f86f3168753965cbd070))

## [1.6.5](https://github.com/Owloops/claude-powerline/compare/v1.6.4...v1.6.5) (2025-08-19)


### Bug Fixes

* improve powerline renderer maintainability with dedicated segment methods ([0b491b1](https://github.com/Owloops/claude-powerline/commit/0b491b15d8fef16f3d8b16b2d8e7f1c7f222e3a4))

## [1.6.4](https://github.com/Owloops/claude-powerline/compare/v1.6.3...v1.6.4) (2025-08-19)


### Bug Fixes

* modernize networking, optimize build config, and clean up exports ([7a8ec28](https://github.com/Owloops/claude-powerline/commit/7a8ec28cb759d31ee90b017e610b952980bf6c47))

## [1.6.3](https://github.com/Owloops/claude-powerline/compare/v1.6.2...v1.6.3) (2025-08-19)


### Bug Fixes

* optimize bundle size with minify, treeshake, and node18 target ([4a72b44](https://github.com/Owloops/claude-powerline/commit/4a72b443565fb5280e9006748c330bc69e063e7a))

## [1.6.2](https://github.com/Owloops/claude-powerline/compare/v1.6.1...v1.6.2) (2025-08-17)


### Bug Fixes

* update npm downloads badge to correct package name ([9e70dac](https://github.com/Owloops/claude-powerline/commit/9e70dacfeeb49c1a87559cfdfc1942147c5b88cd))

## [1.6.1](https://github.com/Owloops/claude-powerline/compare/v1.6.0...v1.6.1) (2025-08-17)


### Bug Fixes

* streamline documentation and remove unused cli flags ([eaae545](https://github.com/Owloops/claude-powerline/commit/eaae54540a7d17fc4646be8b331750861d9d63ac))

# [1.6.0](https://github.com/Owloops/claude-powerline/compare/v1.5.6...v1.6.0) (2025-08-15)


### Features

* add comprehensive segments demo and improve defaults ([08e8590](https://github.com/Owloops/claude-powerline/commit/08e85906c3173da35a8839722bc1854bab55f508))

## [1.5.6](https://github.com/Owloops/claude-powerline/compare/v1.5.5...v1.5.6) (2025-08-15)


### Bug Fixes

* enhance example config with comprehensive segment showcase ([8993ba4](https://github.com/Owloops/claude-powerline/commit/8993ba46138beb004b09cf3ca5d6febd66928389))

## [1.5.5](https://github.com/Owloops/claude-powerline/compare/v1.5.4...v1.5.5) (2025-08-15)


### Bug Fixes

* add support for transparent backgrounds in custom themes ([2889535](https://github.com/Owloops/claude-powerline/commit/288953574bc5e2762e5a3260a08ff13803fb1ddf))
* restore original config colors ([7b5a379](https://github.com/Owloops/claude-powerline/commit/7b5a37992e14ee322a1545424b40550f8e2e1778))

## [1.5.4](https://github.com/Owloops/claude-powerline/compare/v1.5.3...v1.5.4) (2025-08-15)


### Bug Fixes

* add ttl cache to version segment for update detection ([340d1b5](https://github.com/Owloops/claude-powerline/commit/340d1b59017757cd8eba5672dc93a71eb4172607))
* add version segment to display claude version ([ed60aa5](https://github.com/Owloops/claude-powerline/commit/ed60aa504b5b034ce969eedf49c8a45a5f218242)), closes [#8](https://github.com/Owloops/claude-powerline/issues/8)

## [1.5.3](https://github.com/Owloops/claude-powerline/compare/v1.5.2...v1.5.3) (2025-08-14)


### Bug Fixes

* resolve cost calculation discrepancies and move burn rates to block segment ([bc0eb51](https://github.com/Owloops/claude-powerline/commit/bc0eb511381d3c045057023ab3b2b56a77bdf6ee))
* update test expectations for dynamic block time calculations ([a209ed0](https://github.com/Owloops/claude-powerline/commit/a209ed0ad6efffa8017dfbb633264aeb0324cfce))

## [1.5.2](https://github.com/Owloops/claude-powerline/compare/v1.5.1...v1.5.2) (2025-08-14)


### Bug Fixes

* standardize directory basename option to showBasename ([b5646f1](https://github.com/Owloops/claude-powerline/commit/b5646f1587ca57d4c42a553ff8e0b35b999c90df))

## [1.5.1](https://github.com/Owloops/claude-powerline/compare/v1.5.0...v1.5.1) (2025-08-14)


### Bug Fixes

* streamline documentation by removing unused troubleshooting section ([d5272ee](https://github.com/Owloops/claude-powerline/commit/d5272ee85788338ab0f339d453ce8fb0698dac4f))

# [1.5.0](https://github.com/Owloops/claude-powerline/compare/v1.4.5...v1.5.0) (2025-08-14)


### Features

* add today and block usage segments with timezone fixes ([fa2e552](https://github.com/Owloops/claude-powerline/commit/fa2e55225bb8a054b3281ff8c0064a83068bc4c5))

## [1.4.5](https://github.com/Owloops/claude-powerline/compare/v1.4.4...v1.4.5) (2025-08-14)


### Bug Fixes

* enhance claude path discovery with multi-path and environment support ([04b6e6f](https://github.com/Owloops/claude-powerline/commit/04b6e6f04ee77d8b0f625419b55f9a53a0bc8b01))

## [1.4.4](https://github.com/Owloops/claude-powerline/compare/v1.4.3...v1.4.4) (2025-08-14)


### Bug Fixes

* simplify config loader and add comprehensive tests ([3e61806](https://github.com/Owloops/claude-powerline/commit/3e618068efde80c16e7f175f9d9cae8f22c1708a))

## [1.4.3](https://github.com/Owloops/claude-powerline/compare/v1.4.2...v1.4.3) (2025-08-14)


### Bug Fixes

* improve performance and reliability with caching and timeouts ([4b3bc15](https://github.com/Owloops/claude-powerline/commit/4b3bc15b8948293385e53e286441753d55221c10))

## [1.4.2](https://github.com/Owloops/claude-powerline/compare/v1.4.1...v1.4.2) (2025-08-13)


### Bug Fixes

* add contributors documentation for community contributions ([f006a47](https://github.com/Owloops/claude-powerline/commit/f006a470c2b3cc1b0f076952c12510af8f53c9e9))

## [1.4.1](https://github.com/Owloops/claude-powerline/compare/v1.4.0...v1.4.1) (2025-08-13)


### Bug Fixes

* improve metrics accuracy and directory/git context handling ([e722f46](https://github.com/Owloops/claude-powerline/commit/e722f467bc1a8b9f37588bb41341c63c60081edc))

# [1.4.0](https://github.com/Owloops/claude-powerline/compare/v1.3.2...v1.4.0) (2025-08-13)


### Features

* add metrics segment with response time and burn rate calculations ([1c1a7b5](https://github.com/Owloops/claude-powerline/commit/1c1a7b5a39f8cac363e87286f999ae911662a7fc))

## [1.3.2](https://github.com/Owloops/claude-powerline/compare/v1.3.1...v1.3.2) (2025-08-13)


### Bug Fixes

* filter pricing data to core models only ([eb5e5d5](https://github.com/Owloops/claude-powerline/commit/eb5e5d51f7d22a8a86d7389a3a2c69f1015823d7))

## [1.3.1](https://github.com/Owloops/claude-powerline/compare/v1.3.0...v1.3.1) (2025-08-13)


### Bug Fixes

* improve stdin error message ([c582628](https://github.com/Owloops/claude-powerline/commit/c5826280d5d2cb86f8a613c516352625f2be48b1))
* remove deprecated features ([6b3bae0](https://github.com/Owloops/claude-powerline/commit/6b3bae00333cf101e3387f371866131bb6148b95))

# [1.3.0](https://github.com/Owloops/claude-powerline/compare/v1.2.1...v1.3.0) (2025-08-13)


### Bug Fixes

* clean state visuals ([6706b32](https://github.com/Owloops/claude-powerline/commit/6706b32f3843d9223d6f68a40a89bda458f47b8d))
* empty tokens test ([0dcf9eb](https://github.com/Owloops/claude-powerline/commit/0dcf9eb73ed884bef4facd4e2c7de56b32a5ab60))
* restructure codebase with segments/utils folders, external pricing system, and improved session tracking without ccusage dependency ([39bc3d7](https://github.com/Owloops/claude-powerline/commit/39bc3d782fb6d41bf0b9837329cf2c28dffdaa0f))


### Features

* add context segment and reorganize types ([2fb3062](https://github.com/Owloops/claude-powerline/commit/2fb3062b888a93e6f96a06155c0336cc39e7ccd7))

## [1.2.1](https://github.com/Owloops/claude-powerline/compare/v1.2.0...v1.2.1) (2025-08-13)


### Bug Fixes

* skip external calls when segments disabled ([7544b72](https://github.com/Owloops/claude-powerline/commit/7544b7260a44d8f01ed25436d0334e047efbfa7d))

# [1.2.0](https://github.com/Owloops/claude-powerline/compare/v1.1.15...v1.2.0) (2025-08-13)


### Features

* add debug logging for troubleshooting ([bff8483](https://github.com/Owloops/claude-powerline/commit/bff8483d3840810fab27f1844df198f6016142c7))

## [1.1.15](https://github.com/Owloops/claude-powerline/compare/v1.1.14...v1.1.15) (2025-08-13)


### Bug Fixes

* eliminate git error messages and improve tty user experience ([98a28aa](https://github.com/Owloops/claude-powerline/commit/98a28aae419e741da058e7a615cfa34832e5c23a))

## [1.1.14](https://github.com/Owloops/claude-powerline/compare/v1.1.13...v1.1.14) (2025-08-13)


### Bug Fixes

* add claude interface screenshot with setup clarifications ([669c818](https://github.com/Owloops/claude-powerline/commit/669c818bf6066206512eeff55bba0db0d3f715c4))
* usage flag now respects configuration priority order ([7656185](https://github.com/Owloops/claude-powerline/commit/76561854b58d0f655d61bbbf43e7eb4acc4b929c))

## [1.1.13](https://github.com/Owloops/claude-powerline/compare/v1.1.12...v1.1.13) (2025-08-12)


### Bug Fixes

* add custom segments documentation with shell composition ([c447d04](https://github.com/Owloops/claude-powerline/commit/c447d04aa263d41792017c0c6e9cdbf9379f2c96))

## [1.1.12](https://github.com/Owloops/claude-powerline/compare/v1.1.11...v1.1.12) (2025-08-12)


### Bug Fixes

* resolve style options empty output and improve type safety ([589c1c9](https://github.com/Owloops/claude-powerline/commit/589c1c99c76d2be7dcf0d8d0f013deca7da05ae3))

## [1.1.11](https://github.com/Owloops/claude-powerline/compare/v1.1.10...v1.1.11) (2025-08-12)


### Bug Fixes

* replace synchronous stdin reading with native stream/consumers for npx compatibility ([39d45d6](https://github.com/Owloops/claude-powerline/commit/39d45d69da90d9185f6cfcb816bf7f83ece7c7da))

## [1.1.10](https://github.com/Owloops/claude-powerline/compare/v1.1.9...v1.1.10) (2025-08-12)


### Bug Fixes

* replace get-stdin with native fs.readFileSync for better maintainability ([50ba1ff](https://github.com/Owloops/claude-powerline/commit/50ba1ffc90470e5d9e9cf9631e296bf3c4613641))

## [1.1.9](https://github.com/Owloops/claude-powerline/compare/v1.1.8...v1.1.9) (2025-08-12)


### Bug Fixes

* document live config reload and clean up roadmap ([8944e59](https://github.com/Owloops/claude-powerline/commit/8944e59538aa7a751832df373dd8df4bc0d9b703))

## [1.1.8](https://github.com/Owloops/claude-powerline/compare/v1.1.7...v1.1.8) (2025-08-12)


### Bug Fixes

* remove leftover statement from readme ([0ca0c31](https://github.com/Owloops/claude-powerline/commit/0ca0c31ece08aa5779680cbb2baaa094bbcce175))

## [1.1.7](https://github.com/Owloops/claude-powerline/compare/v1.1.6...v1.1.7) (2025-08-12)


### Bug Fixes

* implement missing --usage cli option and reorganize documentation ([952a408](https://github.com/Owloops/claude-powerline/commit/952a408c044ed7f2653339ba3aaa7775c43ad9a4))

## [1.1.6](https://github.com/Owloops/claude-powerline/compare/v1.1.5...v1.1.6) (2025-08-12)


### Bug Fixes

* add popular themes with validation and modernize readme showcase ([e1a513d](https://github.com/Owloops/claude-powerline/commit/e1a513d465df7ffaf7d5ca6435924c86bd2594a0))

## [1.1.5](https://github.com/Owloops/claude-powerline/compare/v1.1.4...v1.1.5) (2025-08-12)


### Bug Fixes

* refactor theme system with minimal style and built-in themes ([47c4d37](https://github.com/Owloops/claude-powerline/commit/47c4d374a5e2619a75e8ac5c34283b5801b18279))
* update tests for new theme system structure ([e4ffbc3](https://github.com/Owloops/claude-powerline/commit/e4ffbc332e896bb24aa8d11bcfd0d6b7a6e2c9b8))

## [1.1.4](https://github.com/Owloops/claude-powerline/compare/v1.1.3...v1.1.4) (2025-08-12)


### Bug Fixes

* resolve windows git segment path handling issues ([f5fc23e](https://github.com/Owloops/claude-powerline/commit/f5fc23eb16be6e54a53590628a52a628893708f5))

## [1.1.3](https://github.com/Owloops/claude-powerline/compare/v1.1.2...v1.1.3) (2025-08-12)


### Bug Fixes

* improve powerline arrow color transitions and prevent bleeding ([1a46bd0](https://github.com/Owloops/claude-powerline/commit/1a46bd0645ed8f349af11340994614e7ca40deee))

## [1.1.2](https://github.com/Owloops/claude-powerline/compare/v1.1.1...v1.1.2) (2025-08-11)


### Bug Fixes

* correct model segment color mapping and improve today segment visibility ([c573e9e](https://github.com/Owloops/claude-powerline/commit/c573e9ef453b54a51ec95a683c2780bf459aebaa))

## [1.1.1](https://github.com/Owloops/claude-powerline/compare/v1.1.0...v1.1.1) (2025-08-11)


### Bug Fixes

* use today segment by default instead of block segment for immediate data display ([c55d7e5](https://github.com/Owloops/claude-powerline/commit/c55d7e5945e180c00d16a26d077d9c8c79d962f9))

# [1.1.0](https://github.com/Owloops/claude-powerline/compare/v1.0.1...v1.1.0) (2025-08-10)


### Bug Fixes

* update tests to match new default configuration structure ([bccca4d](https://github.com/Owloops/claude-powerline/commit/bccca4dc7e0ea454db638983db6fac336d16b841))


### Features

* add session block tracking, token breakdown display, and enhanced theming ([b2e15ec](https://github.com/Owloops/claude-powerline/commit/b2e15ec9b8e91aa578bccbe8e8cf65bac83ccde1))

## [1.0.1](https://github.com/Owloops/claude-powerline/compare/v1.0.0...v1.0.1) (2025-08-10)


### Bug Fixes

* update package references and expand font options ([d019e8e](https://github.com/Owloops/claude-powerline/commit/d019e8e1be60a5c84d47eccf3eb65d6a94483f2f))

# 1.0.0 (2025-08-10)


### Bug Fixes

* update github workflow to use main branch ([85ac20b](https://github.com/Owloops/claude-powerline/commit/85ac20b93f6d68026fb0b63764456e3c26d525e5))
* update semantic-release to use main branch ([376aea4](https://github.com/Owloops/claude-powerline/commit/376aea4973ef1512b138ed996b0765322effc4ee))


### Features

* initial implementation of vim-style powerline statusline for claude code ([96c5210](https://github.com/Owloops/claude-powerline/commit/96c5210d6c014c2fb4371be00a3d746ee842009c))
