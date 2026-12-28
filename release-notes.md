# Release Notes

## v0.2.7

# Release Notes: Version 0.2.7

## Build and Workflow Enhancements
- Refined `maven-publish` workflow steps and permissions. ([#9698043](https://example.com))
- Updated Maven workflows to use single quotes for branches and normalized quotes in workflow branch lists. ([#6c3f8ca](https://example.com), [#9a08665](https://example.com))
- Improved dependabot.yml indentation for update configurations. ([#8f27c01](https://example.com))
- Added a workflow to sync branches from upstream. ([#d730bba](https://example.com))
- Introduced matrix-based approach to merge `main` into branches. ([#95c49bb](https://example.com))
- Enhanced release creation steps, including Copilot-generated release notes. ([#c766467](https://example.com))

## Other Changes
- Regular merges of `main` into the release branch for synchronization. ([Multiple commits with `[skip ci]`](https://example.com)) 

**Full Changelog**: https://github.com/microsphere-projects/microsphere-build/compare/0.2.6...0.2.7## v0.2.8

# Release Notes - Version 0.2.8

## Dependency Updates
- **Checkstyle:** Bumped `com.puppycrawl.tools:checkstyle` from `13.4.0` to `13.4.2`. ([#162](https://github.com/microsphere-projects/commit/d4dc0bb))
- **Maven Wrapper:**  
  - Updated Maven wrapper to version `3.9.15` (switched to Aliyun mirror).  
  - Previous update to Maven wrapper version `3.9.14`.  

## Build and Workflow Enhancements
- Updated Maven wrapper to use **Maven Central** for the wrapper distribution URL.  
- Set workflow permissions and enabled skip-ahead sync for improved CI/CD pipeline performance.  

---

**Full Changelog**: https://github.com/microsphere-projects/microsphere-build/compare/0.2.7...0.2.8## v0.2.9

# Release Notes - Version 0.2.9

## New Features
- **Add Maven Version Sync Workflow**: Introduced a workflow to sync Maven plugin versions from `pom.xml` to `README.md` for consistency. ([#29d120d](https://github.com/microsphere-projects/commit/29d120d))

## Documentations
- **README Update**: Removed issue resolution badges. ([#d11eaf6](https://github.com/microsphere-projects/commit/d11eaf6))

## Dependency Updates
- **JUnit Jupiter**: Upgraded from `6.0.3` to `6.1.0`. ([#42c2166](https://github.com/microsphere-projects/commit/3812b05))
- **Maven Enforcer Plugin**: Upgraded from `3.6.2` to `3.6.3`. ([#78cb281](https://github.com/microsphere-projects/commit/df50480))

## Build and Workflow Enhancements
- Improved Maven workflows in GitHub Actions for better pipeline efficiency. ([#fc78b5a](https://github.com/microsphere-projects/commit/fc78b5a))
- Updated `maven-publish.yml` to align with publishing processes. ([#09c0894](https://github.com/microsphere-projects/commit/09c0894))

---

**Full Changelog**: https://github.com/microsphere-projects/microsphere-build/compare/0.2.8...0.2.9## v0.3.0

# Release Notes for Version 0.3.0

## Dependency Updates
- **Updated:** `org.apache.maven.plugins:maven-surefire-plugin` from `3.5.5` to `3.5.6`. (#167)
- **Updated:** `org.apache.maven.plugins:maven-failsafe-plugin` from `3.5.5` to `3.5.6`. (#166)

## Documentation
- **Synced:** Plugin versions in `README.md` with `pom.xml` for improved consistency. (c6e89fd, 1a25fd6)

## Other Changes
- Internal merges between branches and version bumps after publishing v0.2.9.  

**Full Changelog**: https://github.com/microsphere-projects/microsphere-build/compare/0.2.9...0.3.0## v0.3.1

# Release Notes - Version 0.3.1

## Dependency Updates
- Bumped `com.puppycrawl.tools:checkstyle` from `13.4.2` to `13.5.0`. ([#168](https://github.com/microsphere-projects/pull/168))

## Build and Workflow Enhancements
- Merged `main` into `release` and vice versa to sync branches.  
- Updated version to prepare for post-`0.3.0` development.  

**Full Changelog**: https://github.com/microsphere-projects/microsphere-build/compare/0.3.0...0.3.1## v0.3.2

```markdown
# Release Notes - Version 0.3.2

## Other Changes
- **Chore**: Bump version to next patch after publishing 0.3.1.

```

**Full Changelog**: https://github.com/microsphere-projects/microsphere-build/compare/0.3.1...0.3.2## v0.3.3

# Release Notes - Version 0.3.3

## Dependency Updates
- **jacoco-maven-plugin**: Bumped version from `0.8.14` to `0.8.15`. [#169](https://github.com/microsphere-projects/pull/169)

## Build and Workflow Enhancements
- Synchronized `main` and `release` branches. *(No user-facing changes)*

---

No other changes or new features introduced in this release.

**Full Changelog**: https://github.com/microsphere-projects/microsphere-build/compare/0.3.2...0.3.3## v0.3.4

# Release Notes - Version 0.3.4

## Dependency Updates
- **checkstyle**: Bumped from `13.5.0` to `13.6.0` ([#170](https://github.com/microsphere-projects/pull/170))
- **central-publishing-maven-plugin**: Bumped to `0.11.0` ([#171](https://github.com/microsphere-projects/pull/171))

## Documentation
- Synced plugin versions in `README.md` with `pom.xml` ([c2e952c](https://github.com/microsphere-projects/commit/c2e952c))

## Other Changes
- Version bumped to `0.3.4` with post-release prep ([381324b](https://github.com/microsphere-projects/commit/381324b))  

**Full Changelog**: https://github.com/microsphere-projects/microsphere-build/compare/0.3.3...0.3.4## v0.3.5

# Release Notes for Version 0.3.5

## Dependency Updates
- Updated `com.puppycrawl.tools:checkstyle` from 13.6.0 to 13.7.0. ([#173](https://github.com/microsphere-projects/pull/173))
- Updated `org.junit.jupiter:junit-jupiter` from 6.1.0 to 6.1.1. ([#172](https://github.com/microsphere-projects/pull/172))

## Documentation
- Synchronized plugin versions in the `README.md` with `pom.xml`. ([3e0f70a](https://github.com/microsphere-projects/commit/3e0f70a))

## Build and Workflow Enhancements
- Merged main branch into release branch to keep branches in sync. ([14bec13](https://github.com/microsphere-projects/commit/14bec13), [8a8b92b](https://github.com/microsphere-projects/commit/8a8b92b))
- Bumped project version to the next patch after publishing v0.3.4. ([4cc0e4c](https://github.com/microsphere-projects/commit/4cc0e4c))

---

**Note:** Minor updates and maintenance-related changes included.

**Full Changelog**: https://github.com/microsphere-projects/microsphere-build/compare/0.3.4...0.3.5## v0.3.6

# Release Notes - Version 0.3.6

## Build and Workflow Enhancements
- Pass JDK-specific JVM arguments to `javac` for improved compatibility. ([9624c62](#))

## Other Changes
- Merged `main` into `release`. ([4df5818](#))
- Merged `release` back into `main`. ([4e62e6b](#))
- Bumped version to prepare for the next patch release. ([d4470e5](#)) 

**Full Changelog**: https://github.com/microsphere-projects/microsphere-build/compare/0.3.5...0.3.6## v0.3.7

# Release Notes - Version 0.3.7

## Build and Workflow Enhancements
- Scoped compiler JVM arguments to the Java 8 profile. ([ef6f861](#))

## Other Changes
- Merged `main` into release. ([680e588](#))
- Merged `release` into main. ([d4b488e](#))
- Bumped version to next patch after publishing `0.3.6`. ([0cb5858](#))

**Full Changelog**: https://github.com/microsphere-projects/microsphere-build/compare/0.3.6...0.3.7## v0.3.8

# Release Notes - Version 0.3.8

## Build and Workflow Enhancements
- Enabled Maven debug logging in CI builds to improve build diagnostics. (#3b42ed0)

## Other Changes
- Refined compiler configuration for Java 17 profile for better compatibility and performance. (#2043c70)
- Version bumped to prepare for future development. (#ddc05e3)

---

**Full Changelog**: https://github.com/microsphere-projects/microsphere-build/compare/0.3.7...0.3.8## v0.3.9

# Release Notes - Version 0.3.9

## Dependency Updates
- **Checkstyle:** Upgraded from `13.7.0` to `13.8.0`. [#175](https://github.com/microsphere-projects/issues/175)
- **JUnit Jupiter:** Upgraded from `6.1.1` to `6.1.2`. [#174](https://github.com/microsphere-projects/issues/174)

## Build and Workflow Enhancements
- Merged main branch into the release branch to keep versions aligned. [#32be67d](https://github.com/microsphere-projects/commit/32be67d)  

---

No new features, bug fixes, or documentation updates in this release. 

**Full Changelog**: https://github.com/microsphere-projects/microsphere-build/compare/0.3.8...0.3.9## v0.3.10

# Release Notes - Version 0.3.10

## Dependency Updates
- Bumped `org.apache.maven.plugins:maven-jar-plugin` from `3.5.0` to `3.5.1`. ([#176](https://github.com/microsphere-projects/microsphere/pull/176))

## Build and Workflow Enhancements
- Merged `main` into `release` and vice versa to synchronize changes. ([05b9d6e](https://github.com/microsphere-projects/microsphere/commit/05b9d6e), [9985c83](https://github.com/microsphere-projects/microsphere/commit/9985c83))
- Updated version to prepare for the next patch release after publishing `0.3.9`. ([005ea6b](https://github.com/microsphere-projects/microsphere/commit/005ea6b)) 

---

No new features, bug fixes, documentation, or test improvements included in this release.

**Full Changelog**: https://github.com/microsphere-projects/microsphere-build/compare/0.3.9...0.3.10## v0.3.11

# Release Notes for v0.3.11

## Dependency Updates
- Bumped `com.puppycrawl.tools:checkstyle` from `13.8.0` to `13.9.0`. ([#178](https://github.com/microsphere-projects))

## Build and Workflow Enhancements
- Merged `main` branch into `release`. [skip ci]
- Merged `release` branch back into `main`. [skip ci]
- Updated version to the next patch after publishing `0.3.10`.

---

No other significant changes in this release.

**Full Changelog**: https://github.com/microsphere-projects/microsphere-build/compare/0.3.10...0.3.11## v0.3.12

_Release notes generation failed. Raw commits since 0.3.11:_

```
904e675 chore: merge main into release [skip ci]
2c514bf Merge pull request #182 from microsphere-projects/dependabot/maven/org.junit.jupiter-junit-jupiter-6.1.3
c79a1ff Bump org.junit.jupiter:junit-jupiter from 6.1.2 to 6.1.3
54ebef0 chore: merge main into release [skip ci]
761711b Fix Copilot API URL in release notes workflow
0d5cee9 chore: merge main into release [skip ci]
705e7f8 Remove Copilot permission from release notes job
f8c2d30 chore: merge main into release [skip ci]
f162779 Update release notes workflow Copilot API call
b0aa82c chore: merge main into release [skip ci]
e5688bc Add missing imports in release notes workflow
2ddf5e6 chore: merge main into release [skip ci]
74c51bf Use Copilot API for release note summaries
9214a36 chore: merge main into release [skip ci]
9b6cb6f Update release notes workflow for Models API
6ee95e3 chore: merge main into release [skip ci]
99cda77 Merge pull request #180 from microsphere-projects/copilot/generate-release-notes
30939ba Use correct GitHub Models API endpoint with v1/chat/completions path
f36a3cd chore: merge main into release [skip ci]
8856cbc Update release notes AI API endpoint
3b24c89 chore: merge main into release [skip ci]
0c9f8eb Add release notes generation workflow
ec6b944 chore: merge main into release [skip ci]
2c59d15 Merge pull request #179 from microsphere-projects/copilot/update-python-script-action-file
742af5a Update permissions for GitHub Copilot Summary integration
d16f1b3 chore: merge main into release [skip ci]
d4b7f77 docs: sync plugin versions in README.md from pom.xml [skip ci]
6076756 Downgrade flatten-maven-plugin to 1.7.3
f4a14ab chore: merge main into release [skip ci]
077b42b docs: sync plugin versions in README.md from pom.xml [skip ci]
7dfa3fd Merge pull request #177 from microsphere-projects/dependabot/maven/org.codehaus.mojo-flatten-maven-plugin-1.8.0
9723d75 chore: merge main into release [skip ci]
ea2f5d9 Bump Maven wrapper to 3.9.16
0ede364 chore: merge release into main [skip ci]
c1bc7fe chore: bump version to next patch after publishing 0.3.11
6a9f8c6 Bump org.codehaus.mojo:flatten-maven-plugin from 1.7.3 to 1.8.0
```

**Full Changelog**: https://github.com/microsphere-projects/microsphere-build/compare/0.3.11...0.3.12## v0.3.13

_Release notes generation failed. Raw commits since 0.3.12:_

```
52e5510 chore: merge main into release [skip ci]
85a3b78 Merge pull request #184 from microsphere-projects/dependabot/maven/com.puppycrawl.tools-checkstyle-13.11.0
b4531fd Bump com.puppycrawl.tools:checkstyle from 13.9.0 to 13.11.0
2ad677b chore: merge release into main [skip ci]
a256b95 chore: bump version to next patch after publishing 0.3.12
```

**Full Changelog**: https://github.com/microsphere-projects/microsphere-build/compare/0.3.12...0.3.13## v0.3.14

_Release notes generation failed. Raw commits since 0.3.13:_

```
6715866 chore: merge main into release [skip ci]
9ffbb74 Merge pull request #185 from microsphere-projects/dependabot/maven/com.puppycrawl.tools-checkstyle-14.0.0
87173d6 Bump com.puppycrawl.tools:checkstyle from 13.11.0 to 14.0.0
e65bf69 chore: merge release into main [skip ci]
0b29a98 chore: bump version to next patch after publishing 0.3.13
```

**Full Changelog**: https://github.com/microsphere-projects/microsphere-build/compare/0.3.13...0.3.14## v0.3.15

_Release notes generation failed. Raw commits since 0.3.14:_

```
66b6699 chore: merge main into release [skip ci]
470bd43 Merge pull request #186 from microsphere-projects/dependabot/maven/com.puppycrawl.tools-checkstyle-14.1.0
5a76d7b docs: sync plugin versions in README.md from pom.xml [skip ci]
5b62b87 chore: merge main into release [skip ci]
fab3ce1 Merge pull request #187 from microsphere-projects/dependabot/maven/org.apache.maven.plugins-maven-compiler-plugin-3.16.0
cc6777c chore: merge main into release [skip ci]
85d3109 docs: sync plugin versions in README.md from pom.xml [skip ci]
39d1940 Merge pull request #188 from microsphere-projects/dependabot/maven/org.apache.maven.plugins-maven-surefire-plugin-3.6.0
eeff410 Merge branch 'main' into dependabot/maven/org.apache.maven.plugins-maven-surefire-plugin-3.6.0
293e1b6 docs: sync plugin versions in README.md from pom.xml [skip ci]
2f467dd chore: merge main into release [skip ci]
9750d22 Merge pull request #189 from microsphere-projects/dependabot/maven/org.apache.maven.plugins-maven-failsafe-plugin-3.6.0
3ab46e4 Bump org.apache.maven.plugins:maven-failsafe-plugin from 3.5.6 to 3.6.0
8c3425d Bump org.apache.maven.plugins:maven-surefire-plugin from 3.5.6 to 3.6.0
09af093 Bump org.apache.maven.plugins:maven-compiler-plugin
454f571 Bump com.puppycrawl.tools:checkstyle from 14.0.0 to 14.1.0
26b395b chore: merge release into main [skip ci]
e748772 chore: bump version to next patch after publishing 0.3.14
```

**Full Changelog**: https://github.com/microsphere-projects/microsphere-build/compare/0.3.14...0.3.15## v0.3.16

_Release notes generation failed. Raw commits since 0.3.15:_

```
e3dc027 chore: merge main into release [skip ci]
7703a4b Merge pull request #191 from microsphere-projects/dependabot/maven/org.apache.maven.plugins-maven-deploy-plugin-3.2.0
2716f19 chore: merge main into release [skip ci]
562b71c docs: sync plugin versions in README.md from pom.xml [skip ci]
e374bdb Merge pull request #192 from microsphere-projects/dependabot/maven/org.simplify4u.plugins-sign-maven-plugin-1.2.0
2daabf5 docs: sync plugin versions in README.md from pom.xml [skip ci]
2fb8a44 chore: merge main into release [skip ci]
83c3535 Merge pull request #190 from microsphere-projects/dependabot/maven/org.codehaus.mojo-build-helper-maven-plugin-3.6.2
2bbd97c Bump org.simplify4u.plugins:sign-maven-plugin from 1.1.0 to 1.2.0
3938efb Bump org.apache.maven.plugins:maven-deploy-plugin from 3.1.4 to 3.2.0
c2d3e21 Bump org.codehaus.mojo:build-helper-maven-plugin from 3.6.1 to 3.6.2
093d32e chore: merge release into main [skip ci]
32813ef chore: bump version to next patch after publishing 0.3.15
```

**Full Changelog**: https://github.com/microsphere-projects/microsphere-build/compare/0.3.15...0.3.16## v0.3.17

_Release notes generation failed. Raw commits since 0.3.16:_

```
9bd3d2f chore: merge main into release [skip ci]
36195f4 Merge pull request #195 from microsphere-projects/revert-193-dependabot/maven/org.apache.maven-apache-maven-3.10.0
d139217 Revert "Bump org.apache.maven:apache-maven from 3.9.16 to 3.10.0"
2e40fa4 chore: merge main into release [skip ci]
f9a4faf Skip deploy for build example module
5645eb3 chore: merge main into release [skip ci]
b1760f7 Merge pull request #194 from microsphere-projects/dependabot/maven/com.puppycrawl.tools-checkstyle-14.3.0
c12b4f0 chore: merge main into release [skip ci]
d531476 Merge pull request #193 from microsphere-projects/dependabot/maven/org.apache.maven-apache-maven-3.10.0
f7ed6ff Bump com.puppycrawl.tools:checkstyle from 14.1.0 to 14.3.0
e970690 Bump org.apache.maven:apache-maven from 3.9.16 to 3.10.0
f1c3db1 chore: merge main into release [skip ci]
e01373c Enable Dependabot GitHub Actions updates
452ea00 chore: merge main into release [skip ci]
75cbd8a Bump GitHub Actions in CI workflows
e255063 chore: merge main into release [skip ci]
05e942e Upgrade setup-java action to v6.0.1
0497ba5 chore: merge release into main [skip ci]
ec5e70f chore: bump version to next patch after publishing 0.3.16
```

**Full Changelog**: https://github.com/microsphere-projects/microsphere-build/compare/0.3.16...0.3.17## v1.0.1

_Release notes generation failed. Raw commits since 0.3.17:_

```
e86036d chore: merge main into release [skip ci]
7998d57 Merge pull request #196 from microsphere-projects/dependabot/maven/org.sonatype.central-central-publishing-maven-plugin-0.12.0
961b7b1 chore: merge main into release [skip ci]
b4a312e docs: sync plugin versions in README.md from pom.xml [skip ci]
e28e162 Merge pull request #198 from microsphere-projects/dependabot/maven/org.apache.maven.plugins-maven-failsafe-plugin-3.6.1
12bd83a Merge branch 'main' into dependabot/maven/org.apache.maven.plugins-maven-failsafe-plugin-3.6.1
2d5cbd0 chore: merge main into release [skip ci]
6159ac2 docs: sync plugin versions in README.md from pom.xml [skip ci]
dcca8f1 Merge pull request #199 from microsphere-projects/dependabot/maven/org.apache.maven.plugins-maven-surefire-plugin-3.6.1
c17dd1d chore: merge main into release [skip ci]
8bf9858 Merge pull request #197 from microsphere-projects/dependabot/github_actions/actions/setup-java-6.1.0
f7696b1 Bump org.apache.maven.plugins:maven-surefire-plugin from 3.6.0 to 3.6.1
d776bcc Bump org.apache.maven.plugins:maven-failsafe-plugin from 3.6.0 to 3.6.1
d287952 chore: merge main into release [skip ci]
d4b3916 Update .gitignore
e15c0ac Bump actions/setup-java from 6.0.1 to 6.1.0
3620499 Bump org.sonatype.central:central-publishing-maven-plugin
d888cd0 chore: merge main into release [skip ci]
78f6b18 Fix getJavaVersion signature in docs
0bcff51 chore: merge main into release [skip ci]
46973c2 Add bilingual user and developer docs
54fe1b8 chore: merge release into main [skip ci]
dc62999 chore: bump version to next patch after publishing 0.3.17
```

**Full Changelog**: https://github.com/microsphere-projects/microsphere-build/compare/0.3.17...1.0.1## v1.0.2

## Dependency Updates
- Bump `checkstyle` from 14.3.0 to 14.4.0
- Bump `maven-enforcer-plugin` from 3.6.3 to 3.7.0
- Bump `jacoco-maven-plugin` from 0.8.15 to 0.8.16

## Documentations
- Sync plugin versions in `README.md` from `pom.xml`

## Build and Workflow Enhancements
- Update `maven-publish.yml` workflow

## Other Changes
- Merge `main` into `release` branch (multiple)
- Merge `release` into `main`
- Bump version to next patch after publishing 1.0.1

**Full Changelog**: https://github.com/microsphere-projects/microsphere-build/compare/1.0.1...1.0.2## v1.0.3

# Release Notes – v1.0.3

## Dependency Updates
- Bump `org.codehaus.mojo:flatten-maven-plugin` from 1.7.3 to 1.10.0
- Bump `org.codehaus.mojo:build-helper-maven-plugin` from 3.6.2 to 3.8.0
- Bump `actions/setup-java` from 6.1.0 to 6.3.0

## Documentations
- Sync plugin versions in `README.md` with `pom.xml`

## Other Changes
- Merge main into release branch
- Bump version to next patch after publishing 1.0.2

**Full Changelog**: https://github.com/microsphere-projects/microsphere-build/compare/1.0.2...1.0.3## v1.1.0

# Release Notes — v1.1.0

## Dependency Updates
- Bump `maven-source-plugin` from 3.4.0 to 3.5.0
- Bump `maven-surefire-plugin` from 3.6.1 to 3.7.0
- Bump `maven-failsafe-plugin` from 3.6.1 to 3.7.0
- Bump `build-helper-maven-plugin` from 3.8.0 to 3.9.0
- Bump `flatten-maven-plugin` from 1.10.0 to 1.10.1
- Bump `checkstyle` from 14.4.0 to 14.5.0

## Documentations
- Sync plugin versions in `README.md` with `pom.xml`

## Other Changes
- Merge `main` into `release` branch
- Merge `release` into `main`
- Bump version to next patch after publishing 1.0.3

**Full Changelog**: https://github.com/microsphere-projects/microsphere-build/compare/1.0.3...1.1.0## v1.1.1

## Dependency Updates
- Bump `maven-enforcer-plugin` from 3.7.0 to 3.8.0
- Bump `asciidoctor-maven-plugin` from 3.2.0 to 3.3.0
- Bump `maven-wrapper` from 3.3.4 to 3.4.0

## Documentations
- Sync plugin versions in `README.md` from `pom.xml`

## Other Changes
- Version bump to next patch after publishing 1.1.0

**Full Changelog**: https://github.com/microsphere-projects/microsphere-build/compare/1.1.0...1.1.1