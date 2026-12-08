# Changelog

## [1.2.1](https://github.com/SpaceParrots/vex/compare/v1.2.0...v1.2.1) (2026-12-08)


### Miscellaneous Chores

* release 1.2.1 ([#77](https://github.com/SpaceParrots/vex/issues/77)) ([a1cd6d3](https://github.com/SpaceParrots/vex/commit/a1cd6d32c4000317ac48e94e1a71b1387904aa73))

## [1.2.0](https://github.com/SpaceParrots/vex/compare/v1.1.1...v1.2.0) (2026-11-16)


### Features

* **cli:** read query documents and variables from a file or stdin ([#69](https://github.com/SpaceParrots/vex/issues/69)) ([95b95f7](https://github.com/SpaceParrots/vex/commit/95b95f7b87a276453d449a550af82f7b71b87f64))


### Bug Fixes

* **deps:** bump MCP SDK to 1.32 and vitest to 4.1 to clear open security advisories ([#68](https://github.com/SpaceParrots/vex/issues/68)) ([0bbb8e1](https://github.com/SpaceParrots/vex/commit/0bbb8e1fb237e8fcb3c612847180f39fbe12680c))
* **deps:** upgrade zod to 4.6 to clear the memory-exhaustion advisory ([#73](https://github.com/SpaceParrots/vex/issues/73)) ([1a77a2d](https://github.com/SpaceParrots/vex/commit/1a77a2ddfb1ab596c64eee660362f27eede2f47a))
* **env:** verify the API key in env status with an authenticated probe ([#71](https://github.com/SpaceParrots/vex/issues/71)) ([eb25bba](https://github.com/SpaceParrots/vex/commit/eb25bba57300fe0a55260fdfc577c6b50c829ba7))

## [1.1.1](https://github.com/SpaceParrots/vex/compare/v1.1.0...v1.1.1) (2026-07-14)


### Bug Fixes

* **mcp:** resolve the schema resource against the current env and re-read it per request ([#36](https://github.com/SpaceParrots/vex/issues/36)) ([4e30602](https://github.com/SpaceParrots/vex/commit/4e30602eb52bf68ac7999b0d0ed9e4cd29399bcb))

## [1.1.0](https://github.com/SpaceParrots/vex/compare/v1.0.0...v1.1.0) (2026-07-14)


### Features

* UX overhaul — project-linked envs, mcp install, asset uploads, permission-aware errors ([#34](https://github.com/SpaceParrots/vex/issues/34)) ([0d910bd](https://github.com/SpaceParrots/vex/commit/0d910bd42cb343653c6a2d4406cde05aa7969a37))

## [1.0.0](https://github.com/SpaceParrots/vex/compare/v0.2.0...v1.0.0) (2026-06-24)


### ⚠ BREAKING CHANGES

* **mcp:** MCP tool names changed (e.g. vex_get_customers -> vex_customers with action=list). CLI command names are unchanged.

### Features

* **mcp:** consolidate tools into action-dispatch tools and add lean mode ([#29](https://github.com/SpaceParrots/vex/issues/29)) ([ae59e75](https://github.com/SpaceParrots/vex/commit/ae59e7512a4ae63a15caa4c2c73259e0d332a502))


### Bug Fixes

* **deps:** bump vitest to 3.2.6 and tighten Node engine requirement ([#30](https://github.com/SpaceParrots/vex/issues/30)) ([f87247c](https://github.com/SpaceParrots/vex/commit/f87247cdb3c1128b38f910b006e5f3191160fb16))

## [0.2.0](https://github.com/SpaceParrots/vex/compare/v0.1.1...v0.2.0) (2026-06-24)


### Features

* **env:** add env param to all execution tools via envAwareTool ([8a747c7](https://github.com/SpaceParrots/vex/commit/8a747c7c282c3a1f069be2c38b5f225932218faf))
* **env:** add global --env flag to the CLI ([c1629d4](https://github.com/SpaceParrots/vex/commit/c1629d4a5481e86e75d92bbbf1591682dc8e4c85))
* **env:** add per-call env-context resolver with precedence chain ([2c24151](https://github.com/SpaceParrots/vex/commit/2c2415165e9b478a37f9bf89479970d7b00f7a34))
* **env:** add vex_current_env tool and 'vex env current' command ([0655346](https://github.com/SpaceParrots/vex/commit/06553460e5939ad9cd3b546895ca4ce229467ffa))
* **env:** per-call environment targeting + visibility ([e1109b5](https://github.com/SpaceParrots/vex/commit/e1109b54c329606bc01eac7f0701b6e385461988))
* **env:** per-call environment targeting and visibility tool ([e1109b5](https://github.com/SpaceParrots/vex/commit/e1109b54c329606bc01eac7f0701b6e385461988))
* **env:** resolve getClient through env-context ([42a5ce3](https://github.com/SpaceParrots/vex/commit/42a5ce3383ee9feb2704fb86b2d5a80a21bec3d1))


### Bug Fixes

* **env:** consistent not-found errors with available list; env current surfaces real errors ([c28fb09](https://github.com/SpaceParrots/vex/commit/c28fb09946f0245ec7d6345b1b751949b1fd1b58))
* **mcp:** escape backticks in env-targeting server instructions ([a53b5c9](https://github.com/SpaceParrots/vex/commit/a53b5c91bffcfb622fa07eb13b7cb2cdeecaf5bc))
* **release:** keep v-prefixed tags without component name ([#21](https://github.com/SpaceParrots/vex/issues/21)) ([d076bfb](https://github.com/SpaceParrots/vex/commit/d076bfbbc1c460a946adab1c474ce487eae6de82))
