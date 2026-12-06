# Sources manifest

Provenance record for content bundled in **Craftline** (`craftline`), formerly UIUX Abhishek DevKit and UIUX Abhishek Design. Third-party files remain the work of their authors under the licenses shown; original project content is listed separately at the end. See [NOTICE.md](NOTICE.md).

## Upstream sources

| Source | Author | License | Bundled version | Bundled path |
| --- | --- | --- | --- | --- |
| [Impeccable](https://github.com/pbakaus/impeccable) | Paul Bakaus | Apache-2.0 + [NOTICE](LICENSES/IMPECCABLE_NOTICE.md) | 4.1.1 (upstream front matter); exact commit not recorded | `references/impeccable/` (40 Markdown files) |
| [platform-design-skills](https://github.com/ehmo/platform-design-skills) | ehmo | MIT | Derived content within Impeccable 4.1.1 | `references/impeccable/reference/ios.md`, `android.md` |
| [Apple Design](https://github.com/emilkowalski/skills) | Emil Kowalski | MIT | Exact commit not recorded | `references/apple-design/` (1 Markdown file) |

The initial import came from locally installed copies of Impeccable and Apple Design. Local home-directory paths are intentionally left out. Each original entry-point `SKILL.md` was renamed to `SOURCE_SKILL.md`, and other Markdown documents keep their relative locations. Executable scripts, binaries and non-Markdown assets were excluded, so full upstream tooling is not reproduced.

## License and notice files

| File | Source | Retrieved |
| --- | --- | --- |
| `LICENSES/IMPECCABLE_APACHE-2.0.txt` | Impeccable `LICENSE` | Initial import |
| `LICENSES/IMPECCABLE_NOTICE.md` | Impeccable `NOTICE.md` at commit `3e38e595c708` | 2026-11-03 |
| `LICENSES/PLATFORM_DESIGN_SKILLS_MIT.txt` | platform-design-skills `LICENSE` (`main`) | 2026-11-03 |
| `LICENSES/APPLE_DESIGN_MIT.txt` | emilkowalski/skills license | Initial import |

The same files are mirrored in `plugin/skills/craftline/LICENSES/` so they travel with installed copies.

## Included third-party files (SHA-256)

Paths are relative to `plugin/skills/craftline/references/`.

All files below stay in the repository and in Skills CLI installs. The release ZIPs (Claude Chat upload and Claude Code plugin), built by `tools/package_skill.py`, leave out the nine "Never load" files from `SKILL.md`: `impeccable/reference/live.md`, `live-setup.md`, `hooks.md`, `doctor.md`, `visualize.md`, `routing.md`, `init.md`, `craft.md` and `degraded/` (four files). They only drive Impeccable tooling that isn't bundled. Shipping a subset of an Apache-2.0 work is permitted (Section 4), and every ZIP keeps `LICENSE`, `NOTICE.md` and `LICENSES/`, including Impeccable's NOTICE.

**Modified file (Apache-2.0 §4(b)):** `impeccable/SOURCE_SKILL.md`. On 2026-11-24 Abhishek Rampal modified `SOURCE_SKILL.md` for Craftline: he removed its YAML front matter (`name`, `description`, `version`, `user-invocable`, `argument-hint`, `license` and `allowed-tools`, which only serve Impeccable's own tooling and whose tool wildcards the Claude plugin directory refused) and replaced it with a one-line attribution note. The body text is unchanged. Its checksum below is of the modified file.

- `apple-design/SOURCE_SKILL.md  77bb63b7043bb93aca2ff4ab040c249484eef35682bb6ff7163433c31d30adc7`
- `impeccable/SOURCE_SKILL.md  dc4f3e74fff0d0dfd0ed6987cc206a16e43e5567b7aecff201ef2262710906e0`
- `impeccable/reference/adapt.md  ec58806f16fc7ba29bccef08f2e158cd00be077ce05d45e943a59bd26dc6dc55`
- `impeccable/reference/adapt.native.md  17c583cf8ad41266ea1e787b666b9d91fe13469d3d0f6af57c08e0146f9b17ac`
- `impeccable/reference/android.md  058f81f256134841875fd3183e06b37a023de0c877fd2b9eecd97011640791fe`
- `impeccable/reference/animate.md  94b4ce6299fea93d9f256b2d25705961a76bc5ea940c56db4145686ebc99df1b`
- `impeccable/reference/audit.md  57402ef6fd9d0745f8c60d778f77da83a8b16edf751fa1013598a0f6e5f0f541`
- `impeccable/reference/audit.native.md  010ecb4ef79d6e063280791cd2d5e6a689f4f7a3d66c60d7d43f04e7b2067966`
- `impeccable/reference/bolder.md  4879f38b23d0a251a63cbb0327e660296194cd2e71eb4da3236c6ebfe5807746`
- `impeccable/reference/clarify.md  6c382f8283756e8a693d832b750f7e4cbff1ca5bdcc3825b2b4ef4da9f21876a`
- `impeccable/reference/colorize.md  d1fbd55074abb2251bdaa03749d34acc42c38e46e47549f18f5848df57d43c42`
- `impeccable/reference/craft-floor.md  96e2e6bd4fcf9a2c6da65fb029f96d9176308fae2efd9d8653d3b8d838960e07`
- `impeccable/reference/craft.md  9205e222bc6565b37fb504ceec93233c2d2a456802b69d16e6b1c44723907c4c`
- `impeccable/reference/critique.md  75f47b538e00bd40d67b2fd6d2ea2f024b20748386e683e76a26f53e6576365c`
- `impeccable/reference/degraded/asset-producer.md  df8eb799aa2038f7255f0fa565ab4ae037270313c7dc25167113e7955c9e7f64`
- `impeccable/reference/degraded/documenter.md  97a09e350c383cb2f6bba027b83bedffd12a23b1b439ad4a045a48953eb19365`
- `impeccable/reference/degraded/finish-reviewer.md  c70d4bd77fe9142bbe7e3b412d3ca44443e0914bdb323577dc2acb59e8d72078`
- `impeccable/reference/degraded/manual-edit-applier.md  9aae8d5bfb72a8cf3473dca74d5046e28002c0b43a7f9b3c14cd0f1a06c8deb4`
- `impeccable/reference/delight.md  56500b1f9d2fcec8324d7f448d813048b5831a46d3feeb1055bd3eb17ec3660f`
- `impeccable/reference/distill.md  b2f60e0154bf0e687badc46d8c8420e2118a9a6e21162050722be779dc02cb6d`
- `impeccable/reference/doctor.md  916a54e3b198d227f5e1322fe5cd9e13c7a2d4e11a6884f66fcb31377d86f8ed`
- `impeccable/reference/document.md  87b3db688c7963898bda8096f7868fed05ec5a0a80d14298e8b906b70cdf9c42`
- `impeccable/reference/extract.md  bfc51972fbf387566dc9e29c8b1af479a66ab401fdbce659fae9e6a5a9d85316`
- `impeccable/reference/harden.md  8a1c872773996dfa1c1eb765ac7ed8e8d41f99d4f12f090b4725b694e85eaa62`
- `impeccable/reference/hooks.md  fb0d664a41ffccdd923e4f9beef5a335100cb37ca02283d2ac41f0c7c862e831`
- `impeccable/reference/init.md  d7b4254e9b40857deafcd8194e4e7c55f6009c06d92899f1f0df697d8999900c`
- `impeccable/reference/ios.md  40c87038b5f75147a5952a96237acf312a327bf70c1bcd8e0a5f064625ae9668`
- `impeccable/reference/layout.md  54e66bfb19d5d7b8d9feb7e05384ae2aa2432b9788355501f288d2575646fe98`
- `impeccable/reference/live-setup.md  e3728926aab72ad980272587b31dabd60f7592c4a1ceeb96d4ef7f1ca4824bcd`
- `impeccable/reference/live.md  ab4d9040e9f37b1aef1f22319593280c7d2ba5a442e0d9eb12a8097bbbc505fe`
- `impeccable/reference/new-work.md  b57dc5dc24acfbb448e7f014d228fad0623b90cd25e41097f55f0d35076555f5`
- `impeccable/reference/onboard.md  9a2c08ee2516d2ee87129e7ebe6a0895f9990c9852d1f6fa7e70be9a6a88a659`
- `impeccable/reference/operate.md  a9d2203acd45ca33a13d5c68b02b23ed512425ac15f0e8438318ed124b43729d`
- `impeccable/reference/optimize.md  6d368b679a0ed1815812815de65863b5840d419589dfbda06224c01149240287`
- `impeccable/reference/overdrive.md  a9856cb40da6519b1334bcfc75a4fbe83bef39ca86ee6f3effcb2a96794c627c`
- `impeccable/reference/polish.md  ec8139122245d0b71f078c4960b9abec72bbca80f46db04e83323593416018fe`
- `impeccable/reference/quieter.md  ee6d6d127c1c2ab3526d529a8e3698be2185b5e346ac617f37501de2c0698b97`
- `impeccable/reference/routing.md  534a8653a4bd9f0d437eca1b4bf807f9adca1a7d584d38cf8bb161d3ef7fdffc`
- `impeccable/reference/shape.md  a55f016c046cb6a27c55bd7f346375aeb506a755c4fbca19a5f92dbd42309c23`
- `impeccable/reference/typeset.md  2031c995a3d4b4f1c74535c055ca21ac133034ced477905da543b714802adc10`
- `impeccable/reference/visualize.md  5f25be0799f7936b900443ed515fe58827fcb966dd92ab5f5edef0119f8f62c2`

## Original project content

| Content | Origin | License |
| --- | --- | --- |
| `references/frontend/` (9 guides), `references/workflows/` (2 guides), `templates/` (2 templates) | *UIUX Abhishek Design Frontend Engineering Expansion* pack (named after the project's former name), supplied by the maintainer on 2026-11-03 (`uiuxabhishek-frontend-expansion.zip`, SHA-256 `4a86b38a1efa79b8dfd0760eec70ff2ba2e53b80c9b417a869525c7521a83db1`) | MIT (© Abhishek Rampal) |
| `references/workflows/git-workflow.md`, `references/workflows/git-recovery-and-release.md` | Universal Git & Repository Workflow, written for this project on 2026-11-04 (no third-party text) | MIT (© Abhishek Rampal) |
| `references/frontend/forms.md`, `security.md`, `seo-and-metadata.md`, `figma-to-code.md`, `cross-platform-native.md` | Frontend capability guides written for this project on 2026-11-24 (no third-party text) | MIT (© Abhishek Rampal) |
| `references/workflows/ticket-delivery.md`, `templates/ticket-delivery-report.md` | Provider-neutral ticket lifecycle and report, split out of `azure-devops-delivery.md` and generalized from `ado-delivery-report.md` on 2026-11-24 | MIT (© Abhishek Rampal) |
| `references/workflows/agent-plans.md` | Head-only rules for planning and dispatching Claude Code agents, moved out of SKILL.md §5 on 2026-11-24 | MIT (© Abhishek Rampal) |
| `references/workflows/sonarqube.md`, `references/workflows/sonarqube-lookup-and-setup.md`, `plugin/agents/sonar-engineer.md` | SonarQube quality-gate guide and agent, written for this project on 2026-11-25 from the maintainer's own project experience and checked against SonarQube Server 2026.4–2026.5 documentation; lookups, file analysis and CLI/MCP setup added the same day from the maintainer's own SonarQube skill and checked against the SonarQube CLI and MCP server documentation (facts only; no Sonar documentation text copied) | MIT (© Abhishek Rampal) |
| `references/craftforce/` (15 playbooks), `plugin/agents/task-implementer.md`, `plugin/agents/spec-reviewer.md`, `plugin/agents/session-diagnostician.md` | Craftforce process layer (brainstorm → worktree → plan → agent or inline execution with review → verified finish, plus debugging, review handling, parallel agents, skill writing and session diagnosis), written for this project on 2026-11-24 from the maintainer's outline of the 15 capabilities (no third-party text). The outline's session-start hook and browser visual companion were deliberately not built (Markdown only) | MIT (© Abhishek Rampal) |
| `references/design/` (22 guides) | Craftline's own design guidance, written for this project on 2026-12-06 by clean-room authors from the maintainer's specification and design rules, without access to the previously bundled third-party design guide; checked by an 8-word overlap scan against it (no third-party text) | MIT (© Abhishek Rampal) |
| `references/workflows/store-release.md` | App Store and Google Play release workflow, written for this project on 2026-12-04 from the maintainer's own specification (no third-party text) | MIT (© Abhishek Rampal) |
| `references/extensions/` (14 files: the index, shared rules, one guide per extension agent, `deslop.md` and `exploratory-qa.md`), `plugin/agents/craft-graph.md`, `craft-memory.md`, `craft-cave.md`, `craft-clip.md`, `craft-code-setup.md`, `craft-video.md`, `craft-voice.md`, `craft-agent-reach.md`, `craft-cli.md`, `craft-reverse.md` | Extension capabilities and agents, written for this project on 2026-11-30 from the maintainer's own specification (no third-party text) | MIT (© Abhishek Rampal) |
| `plugin/agents/` (agent files), `plugin/README.md`, `plugin/.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` | Claude Code plugin agents, directory README and manifests written for this project on 2026-11-24 (no third-party text) | MIT (© Abhishek Rampal) |

The pack describes itself as framework-independent guides written for this project, with application-specific files from an earlier private archive excluded. It contains no third-party text, source code, URLs or credentials. Changes made during integration:

- Removed stack- and domain-specific identifiers (named framework/library stack, a fixed `development` branch, domain-specific tenancy terms).
- Removed duplicated gate and review steps from `azure-devops-delivery.md` in favor of links to `testing.md` and `review-and-release.md`; `review-and-release.md` now points to `templates/pr-description.md`.
- Converted cross-references to relative Markdown links.
- 2026-11-04: moved the generic Git preflight, staging, commit and push steps of `azure-devops-delivery.md` into the shared `git-workflow.md`, which ADO now links to; the Azure-specific ticket, PR and comment steps are unchanged.
- 2026-11-05 (2.0.1): `git-workflow.md` and `azure-devops-delivery.md` no longer fetch or write refs in `audit`, `plan` or ADO dry runs, and they honor "don't fetch" and "offline" in every mode.
- 2026-11-24 (2.1.0): the provider-neutral lifecycle moved from `azure-devops-delivery.md` to `ticket-delivery.md`, which now also covers GitHub Issues, Jira and Linear; the ADO file keeps only Azure specifics. `templates/ado-delivery-report.md` became `templates/ticket-delivery-report.md`.
- Not imported: the pack's `PACKAGE_MANIFEST.json`, `README.md` and `integration/` instructions (installer metadata, merged into `SKILL.md` routing instead).

Checksums (paths relative to `plugin/skills/craftline/`):

- `references/craftforce/brainstorming.md  43de965e43d01b45273d48a5fd293f614d95703c98fc0dfae9dcbb52ef2d141c`
- `references/craftforce/diagnosing-craftforce.md  798841e33aba2e7a66373bbc249835a92e9eef368017adeaf60a5a263dc3d30a`
- `references/craftforce/dispatching-parallel-agents.md  d564e483d4562fe82800c4fea7d85e4278c24aba8ae6dbc08a49dafaa4ea4aae`
- `references/craftforce/executing-plans.md  a9a7c1aae49a0d1fedec3561032e40d7f0a6f47c0d0ed0c89cab52eea38c7298`
- `references/craftforce/finishing-a-development-branch.md  35a3bef60992922ffdf2175b65e2da635b586fc2cb32acbf68ebfeffdefac5b5`
- `references/craftforce/receiving-code-review.md  0112397e7fe261d63c110fd22817c150bfad69ba94325a080221f189ede2345f`
- `references/craftforce/requesting-code-review.md  34b4a1030b1ab23247d7945ec77aaa4d747f8b5c5a6371f0a4326def6c29b841`
- `references/craftforce/subagent-driven-development.md  41c6da017dc9eb5a6231de65f1c8686a07e325d5482ac9bc1d3f2e54859e26b8`
- `references/craftforce/systematic-debugging.md  373643b8c9648e837c44665e54c30d61610b0baaf98d6b0f7478b50bca9e4957`
- `references/craftforce/test-driven-development.md  6ebbf74b191929601aeb5f4f1bbdcf81d418c1c1827fbe9ac83962f4422c4eaf`
- `references/craftforce/using-craftforce.md  ddce677a407cb47cafb4fe4adafe9cb417c3d169b293bef9d8c400a2ec94d98b`
- `references/craftforce/using-git-worktrees.md  a314d878032866d6af7e4a683c95dd940e5b207d5851d1611afd935e0991c8c3`
- `references/craftforce/verification-before-completion.md  6092220badc76f9e52c5e5716d7269fc59bb36845e252d1d21af049340250789`
- `references/craftforce/writing-plans.md  dc740160efc3225db2b6977cbee7c0e565b52a88791e0dfd5dc2684247cc9984`
- `references/craftforce/writing-skills.md  56ef7c43b299e79eda6c22cad97721e43ceb4ebe6e02825e3d6ca8435637f835`
- `references/design/android.md  d652910a79b94a46328410ef6e0565f3e7b5590e309364101ac954532a310249`
- `references/design/animate.md  429eaaaa35f7517619ba36ac0e48efddfba0c1607946c407ad7f062341440357`
- `references/design/audit-native.md  db68e52e4d8ba8021601d25d4c2b32801bbdf0ed5175905d886809b9236a473f`
- `references/design/audit.md  cad50333098a5263482e135aaa6cc0ee20135e4dcdd1820a0c80acfe7d803554`
- `references/design/color.md  2d346df5ea02babc176773cb06d444ad74b28d625c853a3c6426336306ee3642`
- `references/design/critique.md  6d0be0293ac5f4af800028964ce0f400e4488a77352f17255cf9638304f92e3c`
- `references/design/design-system.md  1596058f7256c61a8cdc29ee63d62f61087238fabf09594ccb9941a30fcc6f94`
- `references/design/harden.md  5015bfee054e35f1d46c480c9f9d714ea225e8bf0993aa705b9f20f26d53ac7d`
- `references/design/ios.md  541b0d9e2bece3914053fbad14669adaed28c041ded8ea5a83039605d8510c20`
- `references/design/layout.md  2af979a153797e19ee8bd30d035a68df6dbcbceaeb11e135ff97319e11fe389c`
- `references/design/native-adaptation.md  dad010a645cdfd904f4336a907654a6e71ea8307fd5efa5e63541cab4a494f2a`
- `references/design/new-work.md  2b83bfd50ee28d69ccedf164788991325e516c79d4727b69cffa20dcd58d7af7`
- `references/design/onboarding.md  7433466b270ea95e58bd57aa7b998d78b7e307cfe2130cb09717f81b9029b73b`
- `references/design/polish.md  4bfa2b5692a8f5fec7d0bc2b2e0ccc1fd4c6cda3fedcf6ac421bbf73f6dc0107`
- `references/design/product-ui.md  a82e9cc2ad0ceb3f9b892c4c53238114cabf25435c3272e57487c419439e21ec`
- `references/design/quality-floor.md  ca6c8a46d8b774badf22ef223d9e758b1dff3abdb206206972bd3994e5dbd980`
- `references/design/refine.md  4edb1aa51d9514c1f87bfcb4906a2189d816e965cc75a6dbde3e8d1ee4507932`
- `references/design/responsive.md  ac5e89a42cf0bfc65c7dc2d38e05a373f18f727f1037d3585feaa49cf0f21627`
- `references/design/typography.md  ac7a6ca9df6582125183d8e1a3726ccba12dc0ce833dec44373037bb598e1956`
- `references/design/ui-performance.md  3649b2b7bd979349731bf95f17c7cee1788805c85314598a9f2eae273a7cf16f`
- `references/design/ux-copy.md  6a5c8e548ff031af94820e35794abe5ac3d46276e6cfd833955d54bb477f0488`
- `references/design/ux-shape.md  540ed94a68215933730de779c9701cd4d2d15bbc51807714d978b175e6dd9d3b`
- `references/extensions/craft-agent-reach.md  5de774e3b8f29bc97ca9b31921b136212fed7abea09254382c5db2cb5abaaab7`
- `references/extensions/craft-cave.md  73d1ccafd12bc93dd0873891a9cec0c739f94dac71fe17a9dd2f01b3517ab394`
- `references/extensions/craft-cli.md  d49a7abe0c398f79d71abd9f8f60182ab65c1aa5d7cfcf6e3dee6216a3e61e07`
- `references/extensions/craft-clip.md  40393d65de67ce382f83b4acc7249ba9d7a8a5cb49b759771c0a4c04d604a5b7`
- `references/extensions/craft-code-setup.md  f1deef0bfbaf817cb4d8d4929964f26ed41356b3a0cd1b13d6000b8325720dd6`
- `references/extensions/craft-graph.md  e949ddbaa2c1a6737aa48559216fe03f3d72e1f00f322528e68bce17cc613312`
- `references/extensions/craft-memory.md  3aaccfa0fdc44ecbd64e2893c1692bdbdc24e8691ee2f5f3375ba3481fd7f515`
- `references/extensions/craft-reverse.md  3bb8e1289721d52a67eb30b726aae91c01df1288ea0255cca8be8d441a5df050`
- `references/extensions/craft-video.md  d0f16c366e7d27c0409d1dd823c8e08b6f145c2455514f3940c972025aa53db7`
- `references/extensions/craft-voice.md  e869b0991be01c0cd7aeb4bbbdae9c248b589851dc6c162e621ecc5bb5fb7292`
- `references/extensions/deslop.md  f4e82d5f19c0422a10d814a9b9457e6003ca0732cce8dbc74f04fb5dd93536b9`
- `references/extensions/exploratory-qa.md  13581e08ff0f52fa5676400b8ebc3ddb2668f18042a08c46cda128c247afa94d`
- `references/extensions/shared-rules.md  52edef7c67ae07e54e10b43f0352967f6ae605f6f61a394a013a02548a330326`
- `references/extensions/using-extensions.md  d96f4b2d2528623dee96c432d3e9db5ea7ff104ad36f3a5d92c56d9a8b32fb49`
- `references/frontend/admin-crud.md  d5eb94fb9a001761a8daf6c2c73f289f3443666ed2382a6057655e9c1c6c080c`
- `references/frontend/api-integration.md  34a6fc614750eba44ca81d02be6fc935ea8265407e3b297353b4ec19f69f0c62`
- `references/frontend/cross-platform-native.md  dec86b8535eff07398176bdd26e14a8a89fc078d4a9650b87db885a0e52811b3`
- `references/frontend/data-reports.md  94b2384676ebedb857082cc98368c33b611dfbb23486a4dba10a0ab2b5d65288`
- `references/frontend/figma-to-code.md  1d82e982d6693e1945b386cc3cdd57ec4c559e04d5192db42e41e838912f1453`
- `references/frontend/forms.md  4e8b6cd9b2a9cfcc88a1eb6bd0962ce570e1201ca5434cca28528ac78cd18519`
- `references/frontend/microfrontends.md  f79ec3983f518d5eb362920085fe80c4f5fe981ce5a9344f3e57d5410fcfb2e6`
- `references/frontend/packages-and-components.md  61de77a4bb3a530cdb3bc6c2303b47586263f10f6f2c9630bd7820face798333`
- `references/frontend/pages-and-routing.md  7ed8444d1806de55ca813cbee015abcaea873a421d4190dc9a835aecaaa2d2a5`
- `references/frontend/review-and-release.md  df34acd103696c4e379279cc8e75b8ba6deca5fe1f837ec9082f05e0e52407f0`
- `references/frontend/security.md  c65ade1b89fa5d2e95907f709a4233d8c0c6295081c61bbf25e1ae93060307bb`
- `references/frontend/seo-and-metadata.md  472d0e3777d268f6a35b43875dbde8de88af436be33c04472e02d53ec0c1f4df`
- `references/frontend/state-management.md  812d5717a212bb62bb231fd0268240e9741548ca6bc55a169fc95ea90d66e858`
- `references/frontend/testing.md  76534a6e99a9924695361e4bce7350f2c469ad119d781d0a655300de1a0d3438`
- `references/workflows/ado-configuration.md  ff8cce8c406c5be539aa4af69301f4508c14dc6a306d0ef13713d626868464ac`
- `references/workflows/agent-plans.md  e040f58a0f3a33b689cc93424199b416ab3e55cd58531e7dd5863221a7417f75`
- `references/workflows/azure-devops-delivery.md  5c43d9edb1416222bb3a0c17644273cb8d3da72ef6265c240c6baf1807a0d7bb`
- `references/workflows/git-recovery-and-release.md  e2d9d9d51a6acb9337545bcb49c7bf02dd4f101113c753c0fd1fbc87d4482919`
- `references/workflows/git-workflow.md  21e8ebdb3f96c920455b0ac8d3bd9ba0124da1c62eca90e164341b105be8225d`
- `references/workflows/sonarqube-lookup-and-setup.md  422de2c9af364d94d3c4135b00897081aea3863c2db723ad809e8198ecc28925`
- `references/workflows/sonarqube.md  4e53b34fa0d223a00be0ce9d157f43c9bf940c712d4897dd83f8f0ef3ba00b62`
- `references/workflows/store-release.md  0b8faea9e681ecc692a82710af4bb489ce9b056b291c68b7733b37fafef88b4b`
- `references/workflows/ticket-delivery.md  0edf20580e43f2904389688ef5ce189565a04ace172576a6e15358845632d13b`
- `templates/pr-description.md  ed01966273e1e72cdc6c76c8d93a63060fdb3fb8b1e4a0ae0bfd1ab0fa9d3b94`
- `templates/ticket-delivery-report.md  0e60878f9b98a09d331ff5c01ee6125f3a9f2a998f2e7bd9d6fd0fbacf29493b`

Plugin agent files (paths relative to `plugin/`):

- `agents/code-reviewer.md  5fdfde0e222e1ab4d70f55fca98c95ae766937ac4ae6fb269e95d8f1b1c65b48`
- `agents/craft-agent-reach.md  0588b70be000cb6769cc08335f65b43955086426bed1321a86e283ca9d3aa76c`
- `agents/craft-cave.md  5df2e7bd4c84619fa83b713ed9ef5630c48c3264c44f4a535ce86bcc2453901f`
- `agents/craft-cli.md  7047f64b61370252217dd57bbaf6e7b04a8ee1a5d85cc10247bb86897ee9ed48`
- `agents/craft-clip.md  6096a93d6030ad96c3d2603a36ed88ca17c4aebba1030b19c34f1c59f832acf8`
- `agents/craft-code-setup.md  b18695dbd8a131680f0262292d0e75ffa3790e5067e820895601a2e54d429a35`
- `agents/craft-graph.md  0c79ff3fa0fe360b5b616b2c310a657d53eb79b92d8471a3311a3028bb9333d6`
- `agents/craft-memory.md  d9bd54be5d0cf0af1b3092c6ec8a399ce35f9cfa919e1368eec0e4d925c49602`
- `agents/craft-reverse.md  b94bce844c02409ff76a5f25c47c2724d2d0b3358776dadfa94b9b9be96d7082`
- `agents/craft-video.md  fe96328fd45e3739cf89cb0c126d8af63ce944a4069d68d5caff1bfb418a57c6`
- `agents/craft-voice.md  2aab759418f283f694cc2edd2f0c9b8921339fb55921dc36293baddb417b6d54`
- `agents/delivery-agent.md  f192318e9fe2e0a0b8c3a351ac8cd2f275d59da029da9972f53eb9bc2fca6cbc`
- `agents/design-auditor.md  4ec7b486c55fa8174c3c645666f25c3f6b4dc21d2ac8904dd6e2dcef9534fa2a`
- `agents/figma-translator.md  17ef255b3104fa7bdd0d52d07a36bbe8ba15f09808ec64c8356d48ff77f478d4`
- `agents/frontend-engineer.md  4edb07f7c6e18bbe8d96f649be854af64ff99ce41cbf7c1a01dd0ad889be4acf`
- `agents/session-diagnostician.md  c4fd254e4be02ec87c03489fe455473a5801ff1973ab94720ad1d0ff9597ee00`
- `agents/sonar-engineer.md  056b9d1cb0e6d58dcdc149409df786fa85b0f284a5f81e8f4fcb65858e22c5ad`
- `agents/spec-reviewer.md  9cec9b5416d847d14fbfcc38b5a0110322b83bb6521e78928119b9753c0350ef`
- `agents/task-implementer.md  65220718e09192f4b3626c35b1fcf82677bf59f654e6c4992f94c57bf62eb68c`
- `agents/test-engineer.md  737eed6ef374d570c287eaa0be296e35f4df4fc8a8be5d23756a9890c65f53d1`
- `agents/ui-designer.md  703b49184769f1e243a0f523a435eb08762db46476c0efdd9650289acbabb0c5`
- `agents/ux-designer.md  1c6faa99bfaecdce5203941d370589b693a7532df3446eeca2342629eca2f9e1`

Plugin icon (path relative to `plugin/`; the Craftline logo, a 1254×1254 PNG supplied by the maintainer on 2026-11-24; no third-party source):

- `.claude-plugin/icon.png  c30e3abde88d746f043a79948a758223f6b1501dfad742368e2b5d8c0811f764`
