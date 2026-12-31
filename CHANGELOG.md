# Changelog

---
## [1.2.5](https://github.com/jdx/renovate-config/compare/v1.2.4..v1.2.5) - 2026-12-31

### ⚙️ Miscellaneous Tasks

- **(release)** sign in to Claude without a stored API key (#92) by [@jdx](https://github.com/jdx) in [#92](https://github.com/jdx/renovate-config/pull/92)
- replace jactionlint with arbitre (#82) by [@jdx](https://github.com/jdx) in [#82](https://github.com/jdx/renovate-config/pull/82)
- use the hk arbitre builtin (#84) by [@jdx](https://github.com/jdx) in [#84](https://github.com/jdx/renovate-config/pull/84)
- set minimum_release_age = "0s" for hk, arbitre (#85) by [@jdx](https://github.com/jdx) in [#85](https://github.com/jdx/renovate-config/pull/85)
- restore the release label when updating a release PR (#86) by [@jdx](https://github.com/jdx) in [#86](https://github.com/jdx/renovate-config/pull/86)
- hold major updates for review (#91) by [@jdx](https://github.com/jdx) in [#91](https://github.com/jdx/renovate-config/pull/91)

---
## [1.2.4](https://github.com/jdx/renovate-config/compare/v1.2.3..v1.2.4) - 2026-12-15

### 🐛 Bug Fixes

- **(mise-lock)** install uv when a pipx dependency graph needs it (#78) by [@jdx](https://github.com/jdx) in [#78](https://github.com/jdx/renovate-config/pull/78)

---
## [1.2.3](https://github.com/jdx/renovate-config/compare/v1.2.2..v1.2.3) - 2026-12-04

### 🐛 Bug Fixes

- **(aube-lock)** leave mise's lockfile sidecars alone (#76) by [@jdx](https://github.com/jdx) in [#76](https://github.com/jdx/renovate-config/pull/76)

### ⚙️ Miscellaneous Tasks

- require mise 2026.12.0 with mise-action's min_version (#74) by [@jdx](https://github.com/jdx) in [#74](https://github.com/jdx/renovate-config/pull/74)

---
## [1.2.2](https://github.com/jdx/renovate-config/compare/v1.2.1..v1.2.2) - 2026-12-01

### ⚙️ Miscellaneous Tasks

- add GitHub Actions workflow lockfile by [@claude](https://github.com/claude) in [67a7c76](https://github.com/jdx/renovate-config/commit/67a7c76a532fcc2e6a071f4a6e9348e8c628bb70)
- load hk config from hk: modules and bump hk to 2.15.0 (#72) by [@jdx](https://github.com/jdx) in [#72](https://github.com/jdx/renovate-config/pull/72)
- install new mise releases immediately so downloads retry GitHub's status 618 (#73) by [@jdx](https://github.com/jdx) in [#73](https://github.com/jdx/renovate-config/pull/73)

### New Contributors

* @claude made their first contribution

---
## [1.2.1](https://github.com/jdx/renovate-config/compare/v1.2.0..v1.2.1) - 2026-11-27

### 🐛 Bug Fixes

- keep automerge working for mise "latest" tools and digest pins (#69) by [@jdx](https://github.com/jdx) in [#69](https://github.com/jdx/renovate-config/pull/69)

### ⚙️ Miscellaneous Tasks

- **(entire)** remove trail runners by [@jdx](https://github.com/jdx) in [5d3cb06](https://github.com/jdx/renovate-config/commit/5d3cb0692afe452cc4234fb220aff170979cd5c2)

---
## [1.2.0](https://github.com/jdx/renovate-config/compare/v1.1.0..v1.2.0) - 2026-11-13

### 🚀 Features

- spread renovate schedules across weekdays by repository by [@jdx](https://github.com/jdx) in [697f7a8](https://github.com/jdx/renovate-config/commit/697f7a81f45e79d295c91aed39c1246c3eaf7e87)

### ⚙️ Miscellaneous Tasks

- **(release)** shorten minimum release age to 2 days by [@jdx](https://github.com/jdx) in [a406d97](https://github.com/jdx/renovate-config/commit/a406d970bdb33f60b105cb78c02c815e7e2e4d9e)
- stop restoring caches in release jobs (#44) by [@jdx](https://github.com/jdx) in [#44](https://github.com/jdx/renovate-config/pull/44)
- use client-id for create-github-app-token (#46) by [@jdx](https://github.com/jdx) in [#46](https://github.com/jdx/renovate-config/pull/46)

---
## [1.1.0](https://github.com/jdx/renovate-config/compare/v1.0.2..v1.1.0) - 2026-10-13

### 🚀 Features

- add Go module settings (#39) by [@jdx](https://github.com/jdx) in [#39](https://github.com/jdx/renovate-config/pull/39)

### ⚙️ Miscellaneous Tasks

- **(ci)** lint workflows with jactionlint (#37) by [@jdx](https://github.com/jdx) in [#37](https://github.com/jdx/renovate-config/pull/37)
- **(ci)** switch to jactionlint v2 (#40) by [@jdx](https://github.com/jdx) in [#40](https://github.com/jdx/renovate-config/pull/40)

---
## [1.0.2](https://github.com/jdx/renovate-config/compare/v1.0.1..v1.0.2) - 2026-10-06

### 🐛 Bug Fixes

- keep lockfile regeneration working when mise.lock is stale (#34) by [@jdx](https://github.com/jdx) in [#34](https://github.com/jdx/renovate-config/pull/34)

### ⚙️ Miscellaneous Tasks

- **(entire)** store checkpoints in a private repository by [@jdx](https://github.com/jdx) in [3574f0c](https://github.com/jdx/renovate-config/commit/3574f0cfc6639f3411b63779a49a2f93aa252b24)
- **(entire)** commit codex session hooks by [@jdx](https://github.com/jdx) in [3d8e284](https://github.com/jdx/renovate-config/commit/3d8e28464371186f01247209e322fa99cc530d96)
- **(entire)** commit claude session hooks by [@jdx](https://github.com/jdx) in [41a0a4d](https://github.com/jdx/renovate-config/commit/41a0a4dc5141e94de8afc98592a267bcd8566542)
- **(entire)** restore lower-cost trail findings by [@jdx](https://github.com/jdx) in [567d5c0](https://github.com/jdx/renovate-config/commit/567d5c0d9755258665f13a6aeae84a75e2e05cef)
- do not delay jdx/workflows releases (#33) by [@jdx](https://github.com/jdx) in [#33](https://github.com/jdx/renovate-config/pull/33)

---
## [1.0.1](https://github.com/jdx/renovate-config/compare/v1.0.0..v1.0.1) - 2026-09-28

### 🐛 Bug Fixes

- stop other managers from relocking mise dependency sidecars (#30) by [@jdx](https://github.com/jdx) in [#30](https://github.com/jdx/renovate-config/pull/30)

### ⚙️ Miscellaneous Tasks

- use the newest jdx tools and aube without a release-age delay (#28) by [@jdx](https://github.com/jdx) in [#28](https://github.com/jdx/renovate-config/pull/28)

---
## [1.0.0] - 2026-09-23

### 🚀 Features

- **(mise-lock)** regenerate mise.lock on renovate branches (#19) by [@jdx](https://github.com/jdx) in [#19](https://github.com/jdx/renovate-config/pull/19)
- enable cloneSubmodules for repos with git submodules by [@jdx](https://github.com/jdx) in [a500d39](https://github.com/jdx/renovate-config/commit/a500d39c0db31da9945c63264f33a38cd993e8d3)
- keep aube-lock.yaml in sync on Renovate branches (#8) by [@jdx](https://github.com/jdx) in [#8](https://github.com/jdx/renovate-config/pull/8)
- disable the dependency dashboard (#24) by [@jdx](https://github.com/jdx) in [#24](https://github.com/jdx/renovate-config/pull/24)
- release the reusable workflows as versioned tags by [@jdx](https://github.com/jdx) in [6c0f4a7](https://github.com/jdx/renovate-config/commit/6c0f4a76d015f0dc02a96b29696a8fa5c83674ad)

### 🐛 Bug Fixes

- **(lock)** recover when renovate moves the branch mid-run (#21) by [@jdx](https://github.com/jdx) in [#21](https://github.com/jdx/renovate-config/pull/21)
- **(mise-lock)** commit .mise/locks sidecars with the lockfile (#25) by [@jdx](https://github.com/jdx) in [#25](https://github.com/jdx/renovate-config/pull/25)
- fixing schedule by [@jdx](https://github.com/jdx) in [b5dbe79](https://github.com/jdx/renovate-config/commit/b5dbe793be89d0673c33d560d530c4a70e56dad1)
- fix by [@jdx](https://github.com/jdx) in [b10fc5a](https://github.com/jdx/renovate-config/commit/b10fc5a652fefe3e72f57346bf4ddc6cf1377d6f)
- fix by [@jdx](https://github.com/jdx) in [0dbd156](https://github.com/jdx/renovate-config/commit/0dbd156b32858ba3b8d428c6d9bbe710a8e23b96)
- widen schedule window from 4am to 9am on friday by [@jdx](https://github.com/jdx) in [13c8700](https://github.com/jdx/renovate-config/commit/13c8700ab44a0fac0e41e31aa6a3d2fe3408b451)
- allow renovate to run anytime on friday by [@jdx](https://github.com/jdx) in [3c1bb29](https://github.com/jdx/renovate-config/commit/3c1bb296ed4f61adaf946e67ca552c83cc1ddd7a)
- use valid cron syntax for friday schedule by [@jdx](https://github.com/jdx) in [63ff75f](https://github.com/jdx/renovate-config/commit/63ff75fcc39669d03f5843e0fef751b5cd47b02b)
- skip release age for owned packages (#6) by [@jdx](https://github.com/jdx) in [#6](https://github.com/jdx/renovate-config/pull/6)
- regenerate mise npm lockfiles (#7) by [@jdx](https://github.com/jdx) in [#7](https://github.com/jdx/renovate-config/pull/7)
- drop aube postUpgradeTasks rule in favor of the workflow (#9) by [@jdx](https://github.com/jdx) in [#9](https://github.com/jdx/renovate-config/pull/9)
- regenerate derived files on Renovate branches (#11) by [@jdx](https://github.com/jdx) in [#11](https://github.com/jdx/renovate-config/pull/11)

### 🔍 Other Changes

- init by [@jdx](https://github.com/jdx) in [74588b0](https://github.com/jdx/renovate-config/commit/74588b0962557da9756b34fc84fb59488f007f1a)
- Create README.md by [@jdx](https://github.com/jdx) in [dd9a7c5](https://github.com/jdx/renovate-config/commit/dd9a7c537b9d174808d0c774b31d17effa2a81af)
- only update saturday mornings by [@jdx](https://github.com/jdx) in [098d631](https://github.com/jdx/renovate-config/commit/098d631039a9c114dc92209acba95b09b6e131e1)
- enable lockfile maintenance by [@jdx](https://github.com/jdx) in [710fdc4](https://github.com/jdx/renovate-config/commit/710fdc43ced734c4413e901eb4ca1546d02392c7)
- wip by [@jdx](https://github.com/jdx) in [0970752](https://github.com/jdx/renovate-config/commit/09707525c573601183759715d404293b0522b7ea)
- wip by [@jdx](https://github.com/jdx) in [c861213](https://github.com/jdx/renovate-config/commit/c861213e9f5a666e20da1acbe8c8c94a3182da27)
- wip by [@jdx](https://github.com/jdx) in [750e36d](https://github.com/jdx/renovate-config/commit/750e36dce76f6f4d64ab4f308c4c8fd3abf748bd)
- wip by [@jdx](https://github.com/jdx) in [bf74575](https://github.com/jdx/renovate-config/commit/bf745759c7e7b41b70379fcf01002cf834506977)
- wip by [@jdx](https://github.com/jdx) in [f260aa5](https://github.com/jdx/renovate-config/commit/f260aa53674c74adf3b18660dc2331fe37a58f3c)
- Add renovate.json by [@renovate[bot]](https://github.com/renovate[bot]) in [672052a](https://github.com/jdx/renovate-config/commit/672052a8aa1530592efc92cd01955be9ad5c2a08)
- Merge pull request #1 from jdx/renovate/configure by [@jdx](https://github.com/jdx) in [#1](https://github.com/jdx/renovate-config/pull/1)
- daily by [@jdx](https://github.com/jdx) in [b708039](https://github.com/jdx/renovate-config/commit/b7080392da0299242df811b594d5441e948246df)
- wip by [@jdx](https://github.com/jdx) in [2f84fda](https://github.com/jdx/renovate-config/commit/2f84fda8c81b85c0e7f438bf882bc499afe6c2c1)
- wip by [@jdx](https://github.com/jdx) in [e300f83](https://github.com/jdx/renovate-config/commit/e300f83d8eb65134dce61e2ee93eb19b3dd520ae)
- disable lockfile maintenance by [@jdx](https://github.com/jdx) in [22a1b99](https://github.com/jdx/renovate-config/commit/22a1b995607010ae10fbb0fe0c6f137e0ef22df6)
- Update default.json by [@jdx](https://github.com/jdx) in [fd63675](https://github.com/jdx/renovate-config/commit/fd63675e321bb015e70814ef374b07140c826f4e)
- Update default.json by [@jdx](https://github.com/jdx) in [9fcb756](https://github.com/jdx/renovate-config/commit/9fcb756a500ea91172cd06d1d428b9265ad231c7)
- Update default.json by [@jdx](https://github.com/jdx) in [d0c0346](https://github.com/jdx/renovate-config/commit/d0c0346d004823ca7c32bc49ca7e9551ab2f041b)
- pin github action digests by [@jdx](https://github.com/jdx) in [1b5fea8](https://github.com/jdx/renovate-config/commit/1b5fea8532d2a571745ddb6ab1ee8e41bd089128)
- Ignore taiki-e/install-action pinning updates (#2) by [@jdx](https://github.com/jdx) in [#2](https://github.com/jdx/renovate-config/pull/2)
- Adopt Renovate upgrade best practices by [@jdx](https://github.com/jdx) in [935608d](https://github.com/jdx/renovate-config/commit/935608d04bffae38a57fe16bfaa7c5252d919da7)
- wip by [@jdx](https://github.com/jdx) in [dc8e868](https://github.com/jdx/renovate-config/commit/dc8e86819aa1971eb778d2fc03eb9aea7d70993c)
- wip by [@jdx](https://github.com/jdx) in [ac06923](https://github.com/jdx/renovate-config/commit/ac06923a4fe60b9ae7e9698a42c995ae9be12d18)
- Require 7-day minimum release age for dependencies (#4) by [@jdx](https://github.com/jdx) in [#4](https://github.com/jdx/renovate-config/pull/4)
- Apply minimumReleaseAge to lockFileMaintenance (#5) by [@jdx](https://github.com/jdx) in [#5](https://github.com/jdx/renovate-config/pull/5)
- Update actions/checkout action to v7.0.1 (#12) by [@renovate[bot]](https://github.com/renovate[bot]) in [#12](https://github.com/jdx/renovate-config/pull/12)
- Update jdx/mise-action action to v4.2.1 (#13) by [@renovate[bot]](https://github.com/renovate[bot]) in [#13](https://github.com/jdx/renovate-config/pull/13)

### ⚙️ Miscellaneous Tasks

- **(pre-commit)** added pre-commit by [@jdx](https://github.com/jdx) in [d07f798](https://github.com/jdx/renovate-config/commit/d07f7983b7032293ed78551c5a82d3d85d28f0ee)
- **(renovate)** update jdx-owned crates immediately (#15) by [@jdx](https://github.com/jdx) in [#15](https://github.com/jdx/renovate-config/pull/15)
- **(renovate)** group non-major updates by ecosystem and stop rebase churn (#22) by [@jdx](https://github.com/jdx) in [#22](https://github.com/jdx/renovate-config/pull/22)
- increase prHourlyLimit to 10 by [@jdx](https://github.com/jdx) in [986a4ab](https://github.com/jdx/renovate-config/commit/986a4abbb818ef535b4fcaaa74e8c6b914c790de)
- move renovate day from friday to tuesday (#10) by [@jdx](https://github.com/jdx) in [#10](https://github.com/jdx/renovate-config/pull/10)
- add entire trail runners (#20) by [@jdx](https://github.com/jdx) in [#20](https://github.com/jdx/renovate-config/pull/20)
- treat usage-rs as a jdx crate (#23) by [@jdx](https://github.com/jdx) in [#23](https://github.com/jdx/renovate-config/pull/23)
- remove Entire trail runners (#26) by [@jdx](https://github.com/jdx) in [#26](https://github.com/jdx/renovate-config/pull/26)

### New Contributors

* @jdx made their first contribution in [#27](https://github.com/jdx/renovate-config/pull/27)
* @renovate[bot] made their first contribution in [#18](https://github.com/jdx/renovate-config/pull/18)

<!-- generated by git-cliff -->
