# Sources manifest

Provenance record for content bundled in **Craftline** (`craftline`), formerly UIUX Abhishek DevKit and UIUX Abhishek Design. Third-party files remain the work of their authors under the licenses shown; original project content is listed separately at the end. See [NOTICE.md](NOTICE.md).

## Upstream sources

| Source | Author | License | Bundled version | Bundled path |
| --- | --- | --- | --- | --- |
| [platform-design-skills](https://github.com/ehmo/platform-design-skills) | ehmo | MIT | commit `38dad6e1e3c7f0c430a87903b3237f52922e0f4c` (`main`, retrieved 2026-12-07) | `references/platform-design/` (2 Markdown texts saved as `.txt`, front matter removed) |
| [Apple Design](https://github.com/emilkowalski/skills) | Emil Kowalski | MIT | Exact commit not recorded | `references/apple-design/` (1 Markdown file) |

Apple Design came from a locally installed copy; local home-directory paths are intentionally left out. platform-design-skills was fetched from GitHub at the commit above: only `skills/ios/SKILL.md`, `skills/android/SKILL.md` and `LICENSE`. Apple Design's entry-point `SKILL.md` was renamed to `SOURCE_SKILL.md` (so it isn't discovered as a separate skill) and is unmodified. The two platform files were renamed to plain-text `ios-guidelines.txt` and `android-guidelines.txt` (so their code samples are never read as command syntax) and their YAML front matter was removed on 2026-12-07 (a modification under the MIT License, recorded in NOTICE.md); the guideline text is otherwise unchanged. Not bundled from platform-design-skills: each platform's `AGENTS.md` (a summary of the same rules), `metadata.json` (packaging metadata) and `rules/_sections.md` (section introductions that the guidance already covers), and every other platform in that repository. Executable scripts, binaries and non-Markdown assets are never bundled.

## License and notice files

| File | Source | Retrieved |
| --- | --- | --- |
| `LICENSES/PLATFORM_DESIGN_SKILLS_MIT.txt` | platform-design-skills `LICENSE` (identical at commit `38dad6e1e3c7`; its copyright line names no holder, verbatim from upstream) | 2026-11-03; rechecked 2026-12-07 |
| `LICENSES/APPLE_DESIGN_MIT.txt` | emilkowalski/skills license | Initial import |

The same files are mirrored in `plugin/skills/craftline/LICENSES/` so they travel with installed copies.

## Included third-party files (SHA-256)

Paths are relative to `plugin/skills/craftline/references/`. Every file below ships in the repository, Skills CLI installs and both release ZIPs.

- `apple-design/SOURCE_SKILL.md  77bb63b7043bb93aca2ff4ab040c249484eef35682bb6ff7163433c31d30adc7`
- `platform-design/android-guidelines.txt  5fa3aaec64844e9a5b5919ee608356eda77084974ac5524dab656716f1eb7259`
- `platform-design/ios-guidelines.txt  5654abd1b817d9911bc418dec5e621bf80dd833d3325da5887d5af242a1b35fb`

Earlier releases (up to 3.3.0) also bundled a third-party design guide under the Apache License 2.0; 4.0.0 replaced it with Craftline's own design guides (`references/design/`). Its record stays in the Git history and in `CHANGELOG.md`.

## Original project content

| Content | Origin | License |
| --- | --- | --- |
| `references/frontend/` (9 guides), `references/workflows/` (2 guides), `templates/` (2 templates) | *UIUX Abhishek Design Frontend Engineering Expansion* pack (named after the project's former name), supplied by the maintainer on 2026-11-03 (`uiuxabhishek-frontend-expansion.zip`, SHA-256 `4a86b38a1efa79b8dfd0760eec70ff2ba2e53b80c9b417a869525c7521a83db1`) | MIT (© Abhishek Rampal) |
| `references/workflows/git-workflow.md`, `references/workflows/git-recovery-and-release.md` | Universal Git & Repository Workflow, written for this project on 2026-11-04 (no third-party text) | MIT (© Abhishek Rampal) |
| `references/frontend/forms.md`, `security.md`, `seo-and-metadata.md`, `figma-to-code.md`, `cross-platform-native.md` | Frontend capability guides written for this project on 2026-11-24 (no third-party text) | MIT (© Abhishek Rampal) |
| `references/workflows/ticket-delivery.md`, `templates/ticket-delivery-report.md` | Provider-neutral ticket lifecycle and report, split out of `azure-devops-delivery.md` and generalized from `ado-delivery-report.md` on 2026-11-24 | MIT (© Abhishek Rampal) |
| `references/workflows/agent-plans.md` | Head-only rules for planning and dispatching Claude Code agents, moved out of SKILL.md §5 on 2026-11-24 | MIT (© Abhishek Rampal) |
| `references/workflows/sonarqube.md`, `references/workflows/sonarqube-lookup-and-setup.md`, `plugin/agents/sonar-engineer.md` | SonarQube quality-gate guide and agent, written for this project on 2026-11-25 from the maintainer's own project experience and checked against SonarQube Server 2026.4–2026.5 documentation; lookups, file analysis and CLI/MCP setup added the same day from the maintainer's own SonarQube skill and checked against the SonarQube CLI and MCP server documentation (facts only; no Sonar documentation text copied) | MIT (© Abhishek Rampal) |
| `references/craftforce/` (15 playbooks and `model-routing.md`), `plugin/agents/task-implementer.md`, `plugin/agents/spec-reviewer.md`, `plugin/agents/session-diagnostician.md` | Craftforce process layer (brainstorm → worktree → plan → agent or inline execution with review → verified finish, plus debugging, review handling, parallel agents, skill writing and session diagnosis), written for this project on 2026-11-24 from the maintainer's outline of the 15 capabilities (no third-party text). The outline's session-start hook and browser visual companion were deliberately not built (Markdown only). `model-routing.md` (need-based model choice per dispatch) added on 2026-12-15 from the maintainer's plan | MIT (© Abhishek Rampal) |
| `references/design/` (22 guides) | Craftline's own design guidance, written for this project on 2026-12-06 by clean-room authors from the maintainer's specification and design rules, without access to the previously bundled third-party design guide; checked by an 8-word overlap scan against it (no third-party text) | MIT (© Abhishek Rampal) |
| `references/workflows/store-release.md` | App Store and Google Play release workflow, written for this project on 2026-12-04 from the maintainer's own specification (no third-party text) | MIT (© Abhishek Rampal) |
| `references/extensions/` (15 files: the index, shared rules, one guide per extension agent, `deslop.md` and `exploratory-qa.md`), `plugin/agents/craft-graph.md`, `craft-memory.md`, `craft-cave.md`, `craft-clip.md`, `craft-code-setup.md`, `craft-video.md`, `craft-voice.md`, `craft-agent-reach.md`, `craft-cli.md`, `craft-reverse.md`, `craft-concise.md` | Extension capabilities and agents, written for this project on 2026-11-30 (`craft-concise` on 2026-12-15) from the maintainer's own specification (no third-party text) | MIT (© Abhishek Rampal) |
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
- `references/craftforce/model-routing.md  e54236b8aca1899cfc916e9fc156ede741e342e9226bb0789d6e8ddf57215c3b`
- `references/craftforce/receiving-code-review.md  f67fd8aa81553cbc89df877355a829719255a801814d6d538dc858c868053409`
- `references/craftforce/requesting-code-review.md  34b4a1030b1ab23247d7945ec77aaa4d747f8b5c5a6371f0a4326def6c29b841`
- `references/craftforce/subagent-driven-development.md  41c6da017dc9eb5a6231de65f1c8686a07e325d5482ac9bc1d3f2e54859e26b8`
- `references/craftforce/systematic-debugging.md  373643b8c9648e837c44665e54c30d61610b0baaf98d6b0f7478b50bca9e4957`
- `references/craftforce/test-driven-development.md  6ebbf74b191929601aeb5f4f1bbdcf81d418c1c1827fbe9ac83962f4422c4eaf`
- `references/craftforce/using-craftforce.md  1d476d951b54d2ae4bcb7b33e43b279e1c449244607887b4082ecaaa4ecbfa98`
- `references/craftforce/using-git-worktrees.md  a314d878032866d6af7e4a683c95dd940e5b207d5851d1611afd935e0991c8c3`
- `references/craftforce/verification-before-completion.md  6092220badc76f9e52c5e5716d7269fc59bb36845e252d1d21af049340250789`
- `references/craftforce/writing-plans.md  dc740160efc3225db2b6977cbee7c0e565b52a88791e0dfd5dc2684247cc9984`
- `references/craftforce/writing-skills.md  56ef7c43b299e79eda6c22cad97721e43ceb4ebe6e02825e3d6ca8435637f835`
- `references/design/android.md  d652910a79b94a46328410ef6e0565f3e7b5590e309364101ac954532a310249`
- `references/design/animate.md  429eaaaa35f7517619ba36ac0e48efddfba0c1607946c407ad7f062341440357`
- `references/design/audit-native.md  db68e52e4d8ba8021601d25d4c2b32801bbdf0ed5175905d886809b9236a473f`
- `references/design/audit.md  d4c78d2b287f6182e2133068ffeee209a8e287bd994e9ff0c0d3743ad7ed6c05`
- `references/design/color.md  2d346df5ea02babc176773cb06d444ad74b28d625c853a3c6426336306ee3642`
- `references/design/critique.md  ad916c33d17a7eeedb0e7578b6ad6f6f98529395c351bcfbfb4e30578bb7340c`
- `references/design/design-system.md  1596058f7256c61a8cdc29ee63d62f61087238fabf09594ccb9941a30fcc6f94`
- `references/design/harden.md  5015bfee054e35f1d46c480c9f9d714ea225e8bf0993aa705b9f20f26d53ac7d`
- `references/design/ios.md  541b0d9e2bece3914053fbad14669adaed28c041ded8ea5a83039605d8510c20`
- `references/design/layout.md  2af979a153797e19ee8bd30d035a68df6dbcbceaeb11e135ff97319e11fe389c`
- `references/design/native-adaptation.md  dad010a645cdfd904f4336a907654a6e71ea8307fd5efa5e63541cab4a494f2a`
- `references/design/new-work.md  34bddd0e4f4547c030dacf50b9c12a29ba9c327e6f37d01b9561d6139ba32b41`
- `references/design/onboarding.md  7433466b270ea95e58bd57aa7b998d78b7e307cfe2130cb09717f81b9029b73b`
- `references/design/polish.md  663e0b877df938d4234bd6f870c7537b9cf280b41fcd3ddb10ae7575df7f762f`
- `references/design/product-ui.md  0a45773be82fb02c513a7872888f515a835effcba89ee42052cfd67598244d87`
- `references/design/quality-floor.md  fa98225e4e0fb0b76ad0e5f3583c30cf8f948476845e5e3db72b45b471652342`
- `references/design/refine.md  3f1629126b294c70679f9472602ca89f971f2980b921ac307f301be4d5388785`
- `references/design/responsive.md  ac5e89a42cf0bfc65c7dc2d38e05a373f18f727f1037d3585feaa49cf0f21627`
- `references/design/typography.md  ac7a6ca9df6582125183d8e1a3726ccba12dc0ce833dec44373037bb598e1956`
- `references/design/ui-performance.md  3649b2b7bd979349731bf95f17c7cee1788805c85314598a9f2eae273a7cf16f`
- `references/design/ux-copy.md  6a5c8e548ff031af94820e35794abe5ac3d46276e6cfd833955d54bb477f0488`
- `references/design/ux-shape.md  540ed94a68215933730de779c9701cd4d2d15bbc51807714d978b175e6dd9d3b`
- `references/extensions/craft-agent-reach.md  f5af228b1a30981fbc6c8c60e9450fd2a227854a1472a53ea2c4494f80d649ba`
- `references/extensions/craft-cave.md  73d1ccafd12bc93dd0873891a9cec0c739f94dac71fe17a9dd2f01b3517ab394`
- `references/extensions/craft-cli.md  d49a7abe0c398f79d71abd9f8f60182ab65c1aa5d7cfcf6e3dee6216a3e61e07`
- `references/extensions/craft-clip.md  40393d65de67ce382f83b4acc7249ba9d7a8a5cb49b759771c0a4c04d604a5b7`
- `references/extensions/craft-code-setup.md  afe4b2fd2319bd05afc4880109d57eae847192db1533303093c67c68115e6c68`
- `references/extensions/craft-concise.md  7f5fca399abb4deaf97ad8f25b0f9a483f97b8e71edc98b58922662dfd9b706f`
- `references/extensions/craft-graph.md  e949ddbaa2c1a6737aa48559216fe03f3d72e1f00f322528e68bce17cc613312`
- `references/extensions/craft-memory.md  3aaccfa0fdc44ecbd64e2893c1692bdbdc24e8691ee2f5f3375ba3481fd7f515`
- `references/extensions/craft-reverse.md  5bc278b67e2bf34d74e4c13c43b335af14f1d741106f3bf7aca9eb55db4fc614`
- `references/extensions/craft-video.md  1c556b06c0a27fccb6546a3cd92fba54b9584472a96969ff411aa6a5bb0d0e2c`
- `references/extensions/craft-voice.md  b256b5169ad5a4e68dafc3da019b5c5e740f7c36ec350136c92a6841c99659c4`
- `references/extensions/deslop.md  f4e82d5f19c0422a10d814a9b9457e6003ca0732cce8dbc74f04fb5dd93536b9`
- `references/extensions/exploratory-qa.md  13581e08ff0f52fa5676400b8ebc3ddb2668f18042a08c46cda128c247afa94d`
- `references/extensions/shared-rules.md  52edef7c67ae07e54e10b43f0352967f6ae605f6f61a394a013a02548a330326`
- `references/extensions/using-extensions.md  5375854d8367571dc40d716b929864bdaa458eb3722257dc134e0779c3bcfef2`
- `references/frontend/admin-crud.md  d5eb94fb9a001761a8daf6c2c73f289f3443666ed2382a6057655e9c1c6c080c`
- `references/frontend/api-integration.md  34a6fc614750eba44ca81d02be6fc935ea8265407e3b297353b4ec19f69f0c62`
- `references/frontend/cross-platform-native.md  dec86b8535eff07398176bdd26e14a8a89fc078d4a9650b87db885a0e52811b3`
- `references/frontend/data-reports.md  94b2384676ebedb857082cc98368c33b611dfbb23486a4dba10a0ab2b5d65288`
- `references/frontend/figma-to-code.md  de15b2528935b3e5e5237b5363eebbfd04b82651a2916ab10ec2cb9306cf2bd3`
- `references/frontend/forms.md  4e8b6cd9b2a9cfcc88a1eb6bd0962ce570e1201ca5434cca28528ac78cd18519`
- `references/frontend/microfrontends.md  f79ec3983f518d5eb362920085fe80c4f5fe981ce5a9344f3e57d5410fcfb2e6`
- `references/frontend/packages-and-components.md  61de77a4bb3a530cdb3bc6c2303b47586263f10f6f2c9630bd7820face798333`
- `references/frontend/pages-and-routing.md  7ed8444d1806de55ca813cbee015abcaea873a421d4190dc9a835aecaaa2d2a5`
- `references/frontend/review-and-release.md  df34acd103696c4e379279cc8e75b8ba6deca5fe1f837ec9082f05e0e52407f0`
- `references/frontend/security.md  a6debe76c996af578b5b37a9a5bc1eea2e56264b740abae395b8a37ad0afc2ac`
- `references/frontend/seo-and-metadata.md  472d0e3777d268f6a35b43875dbde8de88af436be33c04472e02d53ec0c1f4df`
- `references/frontend/state-management.md  812d5717a212bb62bb231fd0268240e9741548ca6bc55a169fc95ea90d66e858`
- `references/frontend/testing.md  76534a6e99a9924695361e4bce7350f2c469ad119d781d0a655300de1a0d3438`
- `references/workflows/ado-configuration.md  ff8cce8c406c5be539aa4af69301f4508c14dc6a306d0ef13713d626868464ac`
- `references/workflows/agent-plans.md  bbc358f632c18c3d6bb9ccae4c2ad77a684c643fdf8ba8a4a182776d908bcfb6`
- `references/workflows/azure-devops-delivery.md  d096898d6553b6e0e122f1384d48ad8cdf241494796b246a16882f5f0d3bb9ec`
- `references/workflows/git-recovery-and-release.md  e2d9d9d51a6acb9337545bcb49c7bf02dd4f101113c753c0fd1fbc87d4482919`
- `references/workflows/git-workflow.md  026fa3bc2b19ddb79ee51c63114405924be55879e879beba07ea6c7b678d3416`
- `references/workflows/sonarqube-lookup-and-setup.md  07749d85efd18c074875b35083896a99213e472504faad8ca1b363dd49d4d3c8`
- `references/workflows/sonarqube.md  f7ded9fde3ac0d8529e9427a8b324a880ac462e056c0e0caf2703c2626534ad4`
- `references/workflows/store-release.md  4ea656b293e2a0d0ebeea1b5982bcaa8ce2052e18989f6eec39df9f43b69f537`
- `references/workflows/ticket-delivery.md  d92a641d9d83ad43e0284c555bc015b1d2929b261d4c67a6b08a4daab8b32399`
- `templates/pr-description.md  ed01966273e1e72cdc6c76c8d93a63060fdb3fb8b1e4a0ae0bfd1ab0fa9d3b94`
- `templates/ticket-delivery-report.md  0e60878f9b98a09d331ff5c01ee6125f3a9f2a998f2e7bd9d6fd0fbacf29493b`

Plugin agent files (paths relative to `plugin/`):

- `agents/code-reviewer.md  20bb1684336d9790233fd673c3eea4e105ee864db42550732d772775a69a7fc5`
- `agents/craft-agent-reach.md  02b5841daf803b82c42b23c490b9a65d650f4ddf5f847b3e02899d8ea5e2b3fd`
- `agents/craft-cave.md  12e92abb108661b92c133e1871b58c3ea15f4a8bac40279cc08244b98874563d`
- `agents/craft-cli.md  240d76ec9dceb1b96629b579438c800b0327be233f48cb890248654fe57d55ff`
- `agents/craft-clip.md  d71154bb378f1fbc5679f4aa5ac81c76a04d082435556a47ec309e24535a228e`
- `agents/craft-code-setup.md  6232dc163c3c63cc39a5f3666c986f15efaa3805ac4edf02bd8c2ccb6efafd9d`
- `agents/craft-concise.md  4a86a92dcdf28f23d584c2712ea64cb325100eb40c7d1d167117faf27a2dfad3`
- `agents/craft-graph.md  e6ec9e1dd81d88434f9d5ee14288c152eeb04dbf2d1c2ac4d035298058964b41`
- `agents/craft-memory.md  6d7348febcff785a078ea9b874042eed7347876ff2de08ac44007bdcc5901be3`
- `agents/craft-reverse.md  208ecd2222a329bb8727d71b8f1d38b7e3834bef24519e8b8772e394f3ba5d33`
- `agents/craft-video.md  688d5919e6fa6b2d18fd84dcc4869a3b219acaced7dc23f7abea07e4cf940ebf`
- `agents/craft-voice.md  864e3ea14b91caee51b2d1aa6db8f4fa2ddf0c7b9198f42a4df2d8721876eb56`
- `agents/delivery-agent.md  54c62c7ba363ad4b3b23a4591c78858fb2e0a5edec98b62de51a6ad390c338d5`
- `agents/design-auditor.md  82c6073e6d62366f33189f4807ba309b5782dacf4a380c642d519efff24a31e1`
- `agents/figma-translator.md  d6b128f424c71c7c4a176cd04e435ad3292536b374034154c380e15a0a056cff`
- `agents/frontend-engineer.md  8d83c8de7a503c32acf6ebcf0ce6705438d3aa30005c1a779c877258146056c6`
- `agents/session-diagnostician.md  d4f1bd21139509db6ad4d891506e9bc48fbc3f4322c45e3a7aed1d99234416c7`
- `agents/sonar-engineer.md  2eba5969f6f5d1fbe7165ac801624ce843631e4e8b72826ac2830e6d8ecb1119`
- `agents/spec-reviewer.md  fa93d4dd526a65927cc47d02388c9942acdf47630372f55d5a4e1454ae1538b9`
- `agents/task-implementer.md  4e9a4c3db34259ce29701ebbbca2774005cbfbf65021e8b258011f3b5e5a27ec`
- `agents/test-engineer.md  1126e26c18d0cf8bf72cbda8be076befa24d3c9bd6796446908d9b64fb9390e7`
- `agents/ui-designer.md  ef142d52ea80c4ce3563b78b71e0b4ddadcf46f9195fb0d55adc00e7df8a1da3`
- `agents/ux-designer.md  2c481fd8436621814a5d08a2be5d6f223fcc38a251016aac65b267a96de2c45d`
