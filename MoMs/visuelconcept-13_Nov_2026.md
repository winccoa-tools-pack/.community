# Web UI Tool Showcase

https://github.com/visuelconcept-winccoa

visuelconcept presented a showcase demonstrating how the Web UI Tool can be integrated into a VS Code extension to manage web modules.

---

# VS Code Marketplace Publication

## Question

How can the VS Code extension be published to the Marketplace?

## Answer

- Currently, the extension is only published as a GitHub Package.
- mPok can support automated publication via CI/CD pipelines.
- Publishing could be triggered automatically from `main`.

## TODO

### visuelconcept

Decide on the publishing approach for the VS Code Marketplace:

**Option 1**
- Use the existing `winccoa-tools-pack` publisher.
- The extension is published under the `winccoa-tools-pack` publisher.
- `visuel-concept` is credited in the README, including a link to the company website.

**Option 2**
- Create and maintain a dedicated `visuel-concept` publisher account.
- Publish the extension independently.

### mPok

Investigate and document a suitable Git workflow and release process.

Example:

```text
main/master -> Release
develop     -> Pre-release
bugfix/*    -> Hotfix
feature/*   -> Development
```

---

# GitHub Packages

## Question

How does package filtering work?

## Answer

- Packages are filtered by naming convention.
- No additional tags are currently required.

---

# Repository Structure

## Question

Are the Web UI Tool and the VS Code extension located in the same repository?

## Answer

- Currently both components are maintained together.
- For licensing and Marketplace publication reasons, the repositories should eventually be separated.

---

# Deploy Controller Manager

## Question

Is the `.ctl` deployment manager part of the NPM package?

## Answer

Yes, it is included in the NPM package.


### Current Structure of the Web Page NPM

```text
backend/
docs/
managers/
mock/
oa-data/
project-scripts/
src/
test/
theme/

menu.fragment.jsonc
package.json
README.md
tsconfig.json
```


---

# Deployment

## Question

Can deployment be performed on remote nodes/servers?

## Answer

Currently only local deployment is supported.

## TODO

### mPok

- Investigate automated deployment options.
- Create a feature request with requirements and implementation ideas.

---

# Open Source / Publication Strategy

## Web Tool

Target:
- Public repository
- Public package

### visuelconcept

Provide motivation and use cases:

- Easy deployment
- Web-based deployment
- Creation and reuse of reusable modules

## VS Code Extension

Target:
- Public availability
- Potential integration into the official winccoa-tools-pack portfolio

Motivation:

- Useful for every developer
- Increased adoption and visibility

---

# Standard Pages

Current status:

- Already publicly available
- Not all components should necessarily be promoted

Notes:

- Currently acts as a playground and showcase
- Cleanup is required
- Separate demos from reusable modules

Future classification:

```text
Repository: Public | Private
Package:    Public | Private
Promoted:   Yes | No
```

Final decisions will be made after refactoring.

---

# Quality Assurance

## Current Situation

- Tests exist and are executed via git hooks prior to local commits.
- Unit tests can run without WinCC OA installed.
- WinCC OA dependencies are mocked.
- Application and end-to-end tests are currently missing.

## TODO

### mPok

- Define QA strategy for Web UI Tool.
- Define QA strategy for VS Code extension.
- Investigate testing approaches for Web UI pages.

### visuelconcept

- Select one representative Web UI page for validation and testing.

---

# Platform Support

## Question

Which platforms should be supported?

## Answer

- Development is currently performed on Windows.
- Cross-platform compatibility should be verified.
- GitHub Actions may be used for validation on multiple operating systems.

---

# WinCC OA Compatibility

Supported versions:

```text
WinCC OA 3.21+
```

---

# Runtime Package

Runtime version:

```text
2.0.1
```

NPM package:

```text
@winccoa/web-runtime
```

Targets:

```text
dev  -> Development
prod -> Production
```

## Note

The web server currently needs to be restarted after every change.

---

# Repository Ownership and Maintenance

## Question

Which repository/organization should host the project and who should maintain it?

## Answer

- For now, development continues in the existing repository.
- Reference release:

```text
visuelconcept-winccoa/winccoa-wui-tools
Release 0.17.0
```

---

# Publicity and Community Cooperation

## TODO

### mPok

- Reach out to the pre-release community.

### visuelconcept

- Provide a short demo video based on the presented showcase.

---

# Topics for Upcoming Meetings

- Branch protection rules
- GitHub governance
- GitHub runners with WinCC OA installed
- QA strategy
- Release strategy
- Deployment automation

---

# Open Action Items

| Owner | Action |
|---------|---------|
| visuelconcept | Decide on VS Code Marketplace publisher strategy |
| visuelconcept | Send links to existing Web UI Tool pages |
| visuelconcept | Provide motivation and use cases for public release |
| visuelconcept | Create demo video |
| visuelconcept | Select a representative Web UI page for testing |
| mPok | Propose Git workflow and release process |
| mPok | Investigate automated deployment |
| mPok | Define QA strategy |
| mPok | Evaluate testing approach for Web UI pages |
| mPok | Contact pre-release community |

