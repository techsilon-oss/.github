# techsilon-oss/.github

This repository holds the files for the whole [techsilon-oss](https://github.com/techsilon-oss) organisation, and the map of the organisation below.

**Read this page first** before you work in any techsilon-oss repository. It tells you what each repository is, how they connect, and where each kind of record lives.

## What this repository holds

- **[KIT-STANDARD.md](KIT-STANDARD.md):** the standard that every repository follows.
- **[TRADEMARKS.md](TRADEMARKS.md):** how the Techsilon and kit names may be used.
- **Reusable workflows** that the CI of each repository calls: [DCO](.github/workflows/dco.yml) and [plain words](.github/workflows/plain-words.yml).
- **Default community health files.** GitHub uses these for every repository in the organisation that has none of its own:
  - [SECURITY.md](SECURITY.md)
  - [CONTRIBUTING.md](CONTRIBUTING.md)
  - the [issue templates](.github/ISSUE_TEMPLATE)
- **[profile/README.md](profile/README.md):** the public page of the organisation.

Change any of them through a pull request. `main` is protected.

## How techsilon-oss is organised

**The organisation.** techsilon-oss holds the open-source repositories that Techsilon LLC publishes. Today most of them are kits, but any open-source project of Techsilon LLC can live here. Every repository follows the rules under [All repositories](KIT-STANDARD.md#all-repositories) in the standard.

**The govkit family.** govkit and the kits that it connects: release-gate-kit, docs-kit and qa-kit. Each kit works alone. govkit connects them in a repository that uses it. The family is part of the organisation, not all of it. The [govkit README](https://github.com/techsilon-oss/govkit#the-govkit-family) describes the family.

### Repositories

| Repository | What it is | Status | Claude Code plugin |
|---|---|---|---|
| [.github](https://github.com/techsilon-oss/.github) | This repository: the standard, the reusable workflows, the default files and this map | Live | No |
| [govkit](https://github.com/techsilon-oss/govkit) | Guardrails for a repository, set up once and kept current. It leads the govkit family | Live, released | Yes |
| [docs-kit](https://github.com/techsilon-oss/docs-kit) | One layout for `docs/`, a check that keeps it, and a mover that keeps every link working | Live, released | Yes |
| [qa-kit](https://github.com/techsilon-oss/qa-kit) | A record for each feature and its test cases, kept in step with the code and the tests | Pre-release (0.1.0-pre.N): the checks, `/qa-init` and `/qa-doctor` | Yes |
| [release-gate-kit](https://github.com/techsilon-oss/release-gate-kit) | Your CI checks, run on your own machine when CI can't run | Live, no releases yet: used by copy | No |
| [gh-runner-kit](https://github.com/techsilon-oss/gh-runner-kit) | Self-hosted GitHub Actions runners that fall back to GitHub-hosted runners | Live, no releases yet: used by copy | No |
| govkit-e2e (private) | govkit's end-to-end test project | Internal | No |

### How the repositories depend on each other

- **release-gate-kit → govkit.** govkit installs a copy of the release gate as its `release-gate` module.
- **docs-kit → govkit.** govkit finds `docs-kit.json` and reports on docs-kit. Each repository here also runs `docs-kit check` on its own docs.
- **qa-kit → govkit.** Not connected yet ([govkit#65](https://github.com/techsilon-oss/govkit/issues/65)).
- **.github → every repository.** Every repository follows the standard and calls the reusable workflows.
- **Dependencies run one way.** Nothing upstream names a repository that uses it. No repository here names a project that uses it.

### Where each record lives

| Record | Where it lives |
|---|---|
| A rule that every repository follows | [KIT-STANDARD.md](KIT-STANDARD.md), in this repository. Never a copy in another repository |
| Work or an idea that touches more than one repository | An issue in [this repository](https://github.com/techsilon-oss/.github/issues) |
| Work on one repository | An issue in that repository |
| Decisions about govkit | The decision register, [govkit#38](https://github.com/techsilon-oss/govkit/issues/38) |
| What a repository still lacks against the standard | Its checklist issue: [docs-kit#7](https://github.com/techsilon-oss/docs-kit/issues/7), [qa-kit#2](https://github.com/techsilon-oss/qa-kit/issues/2), [release-gate-kit#3](https://github.com/techsilon-oss/release-gate-kit/issues/3), [gh-runner-kit#1](https://github.com/techsilon-oss/gh-runner-kit/issues/1). The list of all checklists: [govkit#16](https://github.com/techsilon-oss/govkit/issues/16) |
| A condition about a project that uses a kit | Nowhere in techsilon-oss. The project keeps it |

### Published plugins

Each plugin kit is its own Claude Code plugin marketplace. To install a plugin, run the two commands in Claude Code:

| Plugin | Marketplace | Install |
|---|---|---|
| govkit | `govkit-marketplace` | `/plugin marketplace add techsilon-oss/govkit`, then `/plugin install govkit@govkit-marketplace` |
| docs-kit | `docs-kit-marketplace` | `/plugin marketplace add techsilon-oss/docs-kit`, then `/plugin install docs-kit@docs-kit-marketplace` |
| qa-kit | `qa-kit-marketplace` | `/plugin marketplace add techsilon-oss/qa-kit`, then `/plugin install qa-kit@qa-kit-marketplace` |

Installed copies must keep working when we reorganise. The rules for this are in [Published plugins](KIT-STANDARD.md#published-plugins), in the standard.

### Kits: live, pre-release and planned

- **Live:** govkit, docs-kit, release-gate-kit, gh-runner-kit.
- **Pre-release:** qa-kit. It installs; 0.1.0 adds the authoring skills.
- **Planned across the kits:** Azure DevOps support: Repos, Pipelines and Boards in govkit, Test Plans in qa-kit ([.github#3](https://github.com/techsilon-oss/.github/issues/3)). It waits on the Azure DevOps test organisation.
- **Ideas, not yet planned work:** a security kit that collects scanner results, SBOMs and vulnerability reports in one place ([govkit#71](https://github.com/techsilon-oss/govkit/issues/71)).

**When to make a new kit.** Only for a part that has users or releases of its own. Otherwise the part is a module or configuration in a kit that exists. There is no kit for each kind of service, such as databases, payments or hosting.

### Add a new repository

1. Make sure that the project is open source and published by Techsilon LLC.
2. If the project is a kit, make sure that it has users or releases of its own. If it does not, add it to a kit that exists.
3. Choose a name that no other repository here uses. If it ships a plugin, choose a skill prefix that no other kit uses.
4. Create the repository with the files in [All repositories → Files](KIT-STANDARD.md#files).
5. Protect `main` and the release tags as [Branch and tag protection](KIT-STANDARD.md#branch-and-tag-protection) says.
6. Open its checklist issue against the standard.
7. In one pull request to this repository, add the repository to the tables on this page and to [profile/README.md](profile/README.md).
8. If it ships a plugin, add it to [Published plugins](#published-plugins) when its first release is out.
