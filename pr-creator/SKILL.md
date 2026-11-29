---
name: pr-creator
description: Guidelines for creating Pull Requests (PRs). These must be used whenever a user requests the creation of a PR.
keywords: ["pr", "create"]
---

# Pull Request Guidelines
Always create a branch for the current feature, starting from an up-to-date `main` branch.
When a user requests the creation of a PR, or one is created automatically, the following sections must be included in the pull request description:
- **What was done**: A detailed description of what was done.
- **Why**: A detailed description of why it was done.
- **Results**: A detailed description of the outcomes of the modification or new feature. This should be completed if metrics are available (optional).
- **Tests**: A detailed description of the tests performed **before** the PR regarding the new feature.

This PR description report should follow the user's language and the language of the current conversation.

Don't use emojis in the PR description.

# Granularity
Atomic updates are the LAW.
- Always make micro-commits/atomic commits.
- Create one PR for each feature, fix, modification, etc.

# MANDATORY
You are not allowed to merge PR. All PRs must be revised by humans.