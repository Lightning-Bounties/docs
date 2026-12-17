---
description: How to post and solve bounties for GitBook, wiki, and other Markdown-based documentation sites
---

# GitBook & Wiki Bounties

GitBook, wikis, and other Markdown-based documentation sites are a natural fit for Lightning Bounties. Because the content lives in a GitHub repository, every page edit becomes a pull request — and every pull request can close a bounty issue.

This guide explains how to **post** a bounty for a documentation task and how to **solve** one, using GitBook and wiki projects as the example.

---

## For Bounty Posters

### 1. Write a Focused Documentation Issue

A good documentation bounty issue describes one clear change. Avoid bundling multiple unrelated edits into a single issue.

**Good example:**

> **Issue:** Fix typo in README — "Manging" → "Managing"
>
> **File:** `README.md`, line 12
>
> **Expected:** Correct spelling to "Managing"

**What to include:**
- The file path and line number (or section heading) to change
- The current (incorrect) text
- The expected (correct) text
- Any formatting rules (e.g., "keep GitBook hint blocks intact")

### 2. Attach the Issue to Lightning Bounties

1. Visit [app.lightningbounties.com](https://app.lightningbounties.com/) and log in with GitHub.
2. Click **Submit New Reward**.
3. Paste the GitHub issue URL.
4. Set the reward amount in sats.
5. Set a lock duration (two weeks is recommended for docs tasks).
6. Click **Submit New Reward**.

The issue is now live on the Lightning Bounties feed. Contributors can find it, fork the repo, and submit a PR.

### 3. Review and Merge

When a contributor submits a PR that references your issue with `close #[issue-number]`:

- Review the diff for correctness and scope.
- Merge the PR on GitHub.
- The issue closes automatically.
- The bounty becomes claimable by the PR author.

### 4. Tips for Documentation Bounties

- **Keep scope small.** A single typo fix, a missing section, or one broken link per issue. Small issues attract more solvers and merge faster.
- **Reference the file path.** Contributors should not have to search the whole repo to find what to change.
- **Set realistic rewards.** 5,000–10,000 sats is typical for a focused docs fix. Larger guides (new sections, new pages) may warrant 15,000–30,000 sats.
- **Use `SUMMARY.md` (GitBook) or `_Sidebar.md` (wiki) as the table of contents.** If your bounty adds a new page, mention whether the contributor should also add an entry to the table of contents.

---

## For Contributors (Solvers)

### 1. Find a Documentation Bounty

Browse [app.lightningbounties.com](https://app.lightningbounties.com/) for open bounties on documentation repos. Look for repos with names like `docs`, `wiki`, or `*-docs`.

### 2. Understand the Repo Structure

Documentation repos hosted on GitBook typically look like this:

```
README.md
SUMMARY.md          ← Table of contents (GitBook)
getting-started/
  README.md
  first-time-onboarding/
    README.md
    github-auth-and-lightning-bounties.md
resources/
  frequently-asked-questions/
    README.md
```

**Key files:**
- **`SUMMARY.md`** — GitBook's table of contents. Every page must be listed here to appear in the published docs.
- **`README.md`** — The landing page.
- **`.gitbook/`** — GitBook configuration (usually leave this alone).
- **`.gitbook/assets/`** — Images and other assets.

Wiki repos (GitHub Wiki) use a simpler structure:
- Each `.md` file is a page.
- `_Sidebar.md` is the sidebar navigation.
- `_Footer.md` is the footer.

### 3. Make Your Change

1. Fork the repository.
2. Create a branch (e.g., `fix-typo-readme`).
3. Edit the Markdown file(s) specified in the issue.
4. If adding a new page, also add an entry to `SUMMARY.md` (GitBook) or `_Sidebar.md` (wiki).
5. Keep your change focused — only edit what the issue describes.

### 4. Submit a Pull Request

1. Push your branch to your fork.
2. Open a Pull Request against the upstream `master` (or `main`) branch.
3. **Include `close #[issue-number]` in the PR description.** This is required for the bounty to be credited. Example:

   ```
   Fix typo in README: "Manging" → "Managing"

   close #31
   ```

4. Do not edit unrelated files or reformat existing content.

### 5. Claim Your Reward

After the maintainer merges your PR:

1. Visit [app.lightningbounties.com](https://app.lightningbounties.com/).
2. Find the bounty for the issue you solved.
3. Click **Claim Reward**.
4. Enter your Lightning address (e.g., `yourname@zbd.gg`).
5. The sats are sent instantly.

---

## GitBook-Specific Notes

### Markdown Formatting

GitBook supports standard Markdown plus its own extensions:

- **Hints:** `{% hint style="info" %}...{% endhint %}`
- **Tabs:** `{% tabs %}...{% endtabs %}`
- **Steppers:** `{% stepper %}...{% endstepper %}`
- **Code blocks:** Standard fenced code blocks with language tags.

When editing, preserve existing GitBook blocks. Do not convert them to plain Markdown or remove them.

### Images

Images live in `.gitbook/assets/`. Reference them with relative paths:

```markdown
![Alt text](.gitbook/assets/image-name.png)
```

If your bounty involves adding or replacing an image, upload the file to `.gitbook/assets/` and reference it correctly.

### SUMMARY.md Format

`SUMMARY.md` uses nested bullet lists to define the navigation tree:

```markdown
# Table of contents

* [Home](README.md)

## Getting started

* [First Steps](getting-started/README.md)
  * [Installation](getting-started/installation.md)
```

- Indentation (2 spaces) creates nesting.
- Each entry links to a `.md` file relative to the repo root.
- A page must be listed in `SUMMARY.md` to appear in the published docs.

---

## Wiki-Specific Notes

### GitHub Wiki Structure

GitHub Wikis are simpler than GitBook:

- Each `.md` file is a standalone page.
- The home page is `Home.md`.
- `_Sidebar.md` defines the sidebar links.
- `_Footer.md` defines the footer.

### Editing

1. Clone the wiki repo: `git clone https://github.com/org/repo.wiki.git`
2. Edit `.md` files directly.
3. Commit and push to `master`.
4. GitHub Wikis do not use PRs — changes are pushed directly. To use Lightning Bounties, the wiki must be backed by a GitHub repository (not the built-in wiki). Check with the project maintainer.

---

## Common Pitfalls

| Pitfall | How to Avoid |
|---|---|
| Forgetting `close #[issue-number]` in PR body | Always include it. Without it, the bounty is not credited. |
| Editing files outside the issue scope | Only change what the issue describes. Extra changes cause review delays. |
| Not updating `SUMMARY.md` for new pages | If the issue adds a new page, add it to `SUMMARY.md` too. |
| Breaking GitBook blocks | Preserve `{% hint %}`, `{% tabs %}`, `{% stepper %}` blocks exactly. |
| Using the wrong base branch | Check if the repo uses `master` or `main` before opening the PR. |

---

## Related Guides

- [Contributing to Lightning Bounties Docs](../../contributing.md)
- [Claim Reward Criteria & Troubleshooting Guide](../solving-a-bounty/claim-reward-criteria-and-troubleshooting-guide.md)
- [Working on a Bounty](../solving-a-bounty/working-on-the-bounty.md)
- [Creating a GitHub Issue and Submitting a New Reward](create-a-github-issue-and-submit-a-new-reward.md)