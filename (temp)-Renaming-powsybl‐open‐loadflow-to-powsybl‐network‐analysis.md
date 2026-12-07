# Plan

The plan below assumes:
- **GitHub repo:** `powsybl/powsybl-open-loadflow` → `powsybl/powsybl-network-analysis`
- **Sonar key:** `com.powsybl:powsybl-open-loadflow` → `com.powsybl:powsybl-network-analysis`
- **Read the Docs:** new project `powsybl-network-analysis`, with the old `powsybl-open-loadflow` project redirecting to it.

---

## Phase 0: Prepare

**Still to do: amend locally, don't push yet:**

| File                                                                    | Change                                                                       |
| ----------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `.github/workflows/maven.yml:29`, `.github/workflows/fork-sonar.yml:30` | `sonar_projectKey: 'com.powsybl:powsybl-network-analysis'`                   |
| `docs/conf.py:27`                                                       | `project = 'powsybl-network-analysis'`                                       |
| `docs/conf.py:29`                                                       | `github_repository = "https://github.com/powsybl/powsybl-network-analysis/"` |

The `conf.py` changes could be pushed at any time, but the workflow change must not be pushed before Phase 3. Otherwise a CI run could create an empty Sonar project under the new key and block the key rename.

**Before the freeze, check you have:**
- [ ] Admin on the GitHub repo.
- [ ] Admin of the SonarCloud org `powsybl-ci-github`.
- [ ] Rights to create projects in Read the Docs and to add subprojects to the `powsybl` parent project.
- [ ] The Read the Docs **GitHub App** installed on the `powsybl` GitHub org, with access to this repo. A GitHub org admin has to do this.

## Phase 1: Freeze `main`
Announce it. From here, Sonar fails on other open PRs until they rebase after the merge. They need a rebase anyway because of the package moves.

## Phase 2: Rename the GitHub repo
1. *Settings → General → Repository name* → `powsybl-network-analysis`.
2. Locally: `git remote set-url origin https://github.com/powsybl/powsybl-network-analysis.git`

Issues, PRs including #1579, secrets, branch protection and webhooks move with the repo, and GitHub redirects old URLs.

## Phase 3: Rename the Sonar key
1. *SonarCloud → project → Administration → Update Key* → `com.powsybl:powsybl-network-analysis`. History and settings are kept.
2. In *Administration → General Settings → DevOps Platform Integration*, check that the binding shows the renamed repo. If not, select it again.

## Phase 4: Create the new Read the Docs project
Leave the old project as it is for now.
1. Import `powsybl/powsybl-network-analysis` **using the GitHub App integration**. Slug: `powsybl-network-analysis`.
2. *Settings*: configuration file `docs/.readthedocs.yaml`, and tick **Build pull requests for this project**.
3. Add it as a subproject of the `powsybl` parent project, so it's served at `powsybl.readthedocs.io/projects/powsybl-network-analysis/`.
4. Activate versions:
   - `latest`.
   - **The latest release tag**, so the new project has a `stable` version. `README.md:90` links to `/en/stable/`.
5. Add the other maintainers.
6. Check that `latest` and the release tag build.

## Phase 5: Push and validate on the PR
`git push --force-with-lease` the amended commit with the remaining Phase 0 changes. Then check:
- [ ] The Maven build is green.
- [ ] The Sonar step passes, and the Sonar check or comment appears on the PR.
- [ ] The PR build of the **new** Read the Docs project runs, passes, and its check appears on the PR.
- [ ] The README on the PR branch shows the badges, and its links lead to the right places.

The Sonar quality gate may fail on "new code", because moving files changes their keys in Sonar and makes unchanged code look new. If so, a SonarCloud admin accepts it for this PR, or you merge despite that one check.

The old Read the Docs project may also start a build through its webhook. You can ignore it.

## Phase 6: Merge and check `main`
Squash-merge with the title `Restructure as multi-module powsybl-network-analysis project (#1579)`. Then check:
- [ ] The `main` CI and Sonar analysis run under the new key, and the dashboard shows the modules.
- [ ] The README badges render on the repo home page.
- [ ] The new Read the Docs project builds `latest`, with the title "powsybl-network-analysis" and source links pointing to the new repo.

## Phase 7: Unfreeze

## Phase 8: Redirect the old Read the Docs project
This can happen after the unfreeze.
1. In the old project, **deactivate** `latest`, `stable` and any branch versions. **Keep the release tag versions active.**
2. *Admin → Redirects → Add*:
   - Type: **Exact redirect**
   - From: `/*`
   - To: `https://powsybl.readthedocs.io/projects/powsybl-network-analysis/:splat`
   - Leave **Force redirect** unticked.
   - If your Read the Docs version uses the older syntax: `/$rest` and `…/$rest`.
3. Test:
   - [ ] `…/projects/powsybl-open-loadflow/en/latest/loadflow/parameters.html` redirects to the new project.
   - [ ] `…/projects/powsybl-open-loadflow/en/stable/` redirects to the new project.
   - [ ] `…/projects/powsybl-open-loadflow/en/<old release tag>/…` is still served by the old project.
4. Disconnect the old project's integration (*Admin → Integrations*), or delete its GitHub webhook, so it stops building. **Don't delete the project itself**, because its slug is what serves the redirect.

## Phase 9: Follow-ups in other repos
- **powsybl-core:** in `docs/conf.py:131`, change the `powsyblopenloadflow` URL to the new project, keeping the key so the existing references still work. Also update the 4 direct links in powsybl-core's docs.
- **`powsybl` parent Read the Docs project:** update its index page or toctree that lists the subprojects.
- **Other references:** `gh search code "powsybl/powsybl-open-loadflow" --owner powsybl` and `gh search code "projects/powsybl-open-loadflow" --owner powsybl`. Update the CI workflows, the powsybl.org website and any other links you find.
- **Contributors:** tell them to update their remotes and rebase their open PRs.
- **Next release:** check that the new `powsybl-na-*` artifacts are published, and whether `powsybl-dependencies` should list them. The javadoc links start working once `powsybl-na-network` is on Maven Central.
- **After the first release:** in the new Read the Docs project, check that `stable` points to that release.
- **Later PR:** rewrite `docs/index.md`, `docs/README.md:3` and the README introduction for the wider scope.

## Rollback
- **GitHub repo and Sonar key:** both can be renamed back. Don't create a new repo under the old name, or GitHub's redirects stop.
- **New Read the Docs project:** can be deleted.
- **Old Read the Docs project:** nothing is lost until Phase 8, and Phase 8 can be undone by removing the redirect and reactivating the versions.



# Changes per repository after the rename

**Replacements used everywhere:**
- GitHub: `https://github.com/powsybl/powsybl-open-loadflow` → `https://github.com/powsybl/powsybl-network-analysis`
- Read the Docs: `https://powsybl.readthedocs.io/projects/powsybl-open-loadflow/` → `https://powsybl.readthedocs.io/projects/powsybl-network-analysis/`
- Sonar key: `com.powsybl:powsybl-open-loadflow` → `com.powsybl:powsybl-network-analysis`
- The Maven artifact `powsybl-open-loadflow` keeps its name. Don't replace it.

Priority: **P1** = CI or build, check before the merge. **P2** = intersphinx. **P3** = docs and Read the Docs links. **P4** = GitHub links.

### pypowsybl
- **P1:** `.github/workflows/snapshot-ci.yml`: the `check_snapshot_branch.sh` URL → `https://github.com/powsybl/powsybl-network-analysis.git`, and `repository:` → `powsybl/powsybl-network-analysis`. **Also check that the job installs the whole reactor**, since `powsybl-open-loadflow` now depends on the `powsybl-na-*` modules.
- **P3:** `docs/user_guide/loadflow.rst`: Read the Docs link.
- **P3:** `docs/user_guide/sensitivity.rst`: 2 Read the Docs links (`sensitivity/sensitivity.html`, `sensitivity/getting_started.html`; both pages still exist).

### powsybl-open-rao
- **P1:** `.github/workflows/snapshot-ci.yml`: the `check_snapshot_branch.sh` URL and `repository:`. **Check that the job installs the whole reactor.**
- **P2:** `docs/conf.py`: intersphinx `powsyblopenloadflow` → new Read the Docs URL. Keep the key.
- **P3:** `docs/faq.md`: the `debugDir` link.
- **P3:** `docs/algorithms/castor/special-features/hvdc.md`: 2 Read the Docs links.
- **P3:** `docs/algorithms/monitoring/getting-started.md`: the loadflow parameters link.
- **P4:** `README.md`: GitHub link.

### powsybl-open-loadflow-knitro-solver
- **P1:** `.github/workflows/snapshot-ci.yml`: the `check_integration_branch.sh` URL and `repository:`. **Check that the job installs the whole reactor.**
- **P3:** `README.md`: 2 Read the Docs links (`loadflow/parameters.html`).
- Leave this repo's own `pom.xml` `<scm>` and badge URLs alone: they only matched because the repo name contains "powsybl-open-loadflow".

### powsybl-distribution
- **P1:** `.github/workflows/snapshot_ci.yml`: `repository:` → `powsybl/powsybl-network-analysis`. **Check that the job installs the whole reactor.**

### powsybl-core
- **P2:** `docs/conf.py:131`: intersphinx `powsyblopenloadflow` → new Read the Docs URL. Keep the key.
- **P3:** 4 direct links to `projects/powsybl-open-loadflow` in `docs/`.

### powsybl-tutorials
- **P2:** `docs/conf.py`: intersphinx `powsyblopenloadflow` → new Read the Docs URL. Keep the key.
- **P3:** `loadflow/README.md` and `merging/README.md`: Read the Docs links.
- **P4:** `sensitivity/README.md`: GitHub link.

### powsybl-open-sc
- **P2:** `docs/conf.py`: intersphinx `openloadflow` → new Read the Docs URL. Keep the key.
- **P4:** `sc-implementation/src/main/java/com/powsybl/sc/util/ShuntFeeder.java`: the comment link is outdated because of the module split, not just the rename. New path: `https://github.com/powsybl/powsybl-network-analysis/blob/main/network/src/main/java/com/powsybl/na/network/impl/LfShuntImpl.java`. A permalink to a fixed commit would be more robust.

### powsybl-optimizer
- **P3:** `docs/gettingStarted.md` and `docs/optimizer/acOptimalPowerflow.md`: Read the Docs links.
- **P4:** `docs/gettingStarted.md` and `docs/optimizer/acopfInitialization.md`: GitHub links.

### powsybl/.github (org docs)
- **P3:** `docs/index.md`: Read the Docs link.
- **P4:** `docs/index.md`, `docs/releasetrain.md`, `BRANCHING_RELEASE_STRATEGY.md`: GitHub links.
- **P4:** `MAINTAINERS.md`: the section title `### powsybl-open-loadflow`, the release badge (`img.shields.io/github/release/powsybl/powsybl-open-loadflow.svg`) and the repository link.

### powsybl.github.io (website)
- **P3:** `pages/overview/features.html`: 2 Read the Docs links. You may also want to reword the feature description for the wider scope.

### powsybl-dependencies
- **P4:** `README.md`: leave the 6 history rows that link to old release tags; they redirect. New rows should use the new repo URL.
- **Next release (not found by the search):** `pom.xml` (BOM): add the `powsybl-na-*` artifacts next to `powsybl-open-loadflow`.

### powsybl-benchmark
- **P4:** `README.md`: the link to the `v2.4.0` tag. Leave it; it redirects.

### powsybl-dev-tools
- **P1:** `scripts/release_train/build_snapshot.sh` : REPO `powsybl-open-loadflow` → `powsybl-network-analysis`, var `LOADFLOW_VERSION` → `NA_VERSION`, var `LOADFLOW_BRANCH` → `NA_BRANCH`, maven property `powsybl.openloadflow.version` → `powsybl.networkanalysis.version` (to be checked), maven property `powsybl-open-loadflow.version` → `powsybl.network-analysis.version` (to be checked), and option "OLF" → "NA"