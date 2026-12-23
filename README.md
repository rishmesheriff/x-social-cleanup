<p align="center">
  <img src="assets/banner.jpg" alt="X Social Cleanup — Expunge your social footprint. Posts, replies, reposts, and media." width="100%" />
</p>

# X Social Cleanup

**Review your digital history. Remove the content you no longer want associated with you.**

X Social Cleanup is an instruction-only Agent Skill for Codex that reviews the history of a signed-in X (formerly Twitter) account. It can find potentially offensive or socially harmful posts, comments, reposts, and media, help you decide what to remove, or clear entire content categories when you want a fresh start.

The skill uses an LLM to interpret individual posts in their conversational context and the account controls available to the agent to carry out authorized deletions. It supports a read-only audit as well as selective and complete cleanup.

[Install](#installation) · [Usage](#usage) · [Screen examples](#screen-examples) · [How it works](#how-it-works) · [Limitations](#limitations)

## What you can clean

| Content type | What is reviewed and removable |
| --- | --- |
| **Posts** | Original posts and quote posts you authored |
| **Replies / comments** | Your responses to other posts, including older conversations |
| **Reposts** | Posts you reshared, using X's Undo repost action |
| **Media** | Your posts and replies containing photos, video, GIFs, or other visible media |
| **All of the above** | The entire accessible history across those categories |

On each new run, select the categories, optionally narrow the date range, and choose how the skill should handle its findings.

| Mode | Behavior |
| --- | --- |
| **Scan only** | Review content and report findings. No account changes. |
| **Review before deletion** | Present potential matches, with their context and reasons, for approval. |
| **Automatic targeted cleanup** | Remove clear matches within the authorized scope and flag uncertain cases for review. |
| **Complete deletion** | Remove every accessible item in the selected categories, regardless of classification. |

## Installation

### Prerequisites

- A current Codex or ChatGPT desktop environment that supports Agent Skills and can interact with X through a connected browser or suitable authorized connector.
- Access to the X account you intend to clean, signed in through the browser when using browser control.
- Permission to remove content from that account.

The skill itself consists of Markdown instructions and optional Codex interface metadata. It requires no separate Python package, X API key, or third-party deletion service. The host must provide the browser or account interaction capability.

### Option 1 · Use Codex's Skill Installer

Open Codex and enter this prompt.

```text
$skill-installer Install the skill from https://github.com/rishmesheriff/x-social-cleanup/tree/main/skills/x-social-cleanup
```

Start a new Codex session if the newly installed skill does not appear. You can then invoke it with `$x-social-cleanup`.

### Option 2 · Install manually

1. [Download the repository ZIP](https://github.com/rishmesheriff/x-social-cleanup/archive/refs/heads/main.zip) or clone it with Git.

   ```bash
   git clone https://github.com/rishmesheriff/x-social-cleanup.git
   ```

2. Copy the entire `skills/x-social-cleanup` folder into your Codex skill directory. For current Codex versions, `~/.agents/skills/` makes it available across your projects, and `.agents/skills/` in your project makes it project-scoped. Some installations use `~/.codex/skills/`, including the built-in Skill Installer's destination. Use the location supported by your installation.
3. Confirm that the installed folder contains `SKILL.md` and the `agents/openai.yaml` metadata. Start a new session or restart Codex if needed.

For skill discovery and installation details, see the [official OpenAI skills guide](https://learn.chatgpt.com/docs/build-skills).

## Usage

Open [x.com](https://x.com) and sign in to your own account. In Codex, start with one of these requests.

```text
Use $x-social-cleanup to scan my X account for all potentially offensive content.
```

```text
Use $x-social-cleanup to review my old replies before deleting offensive ones.
```

```text
Use $x-social-cleanup to remove all my posts, replies, reposts, and media.
```

The skill asks you to select which categories to scan and how findings should be handled before starting the operation. Select **Scan only** for an assessment, **Review before deletion** to approve candidates, **Automatic targeted cleanup** to authorize clear matches, or **Complete deletion** to clear the chosen history.

Deleting authored content on X is permanent. Media removal can delete the entire authored post or reply containing a photo, video, or GIF. Undoing a repost removes your share from your profile.

## Screen examples

The following examples illustrate the skill's interaction and reporting with fictional content and account data. The exact appearance of choice prompts, browser controls, and results varies with the host environment.

### 1. Choose the scope and cleanup mode

The skill begins with a choice of content categories and handling modes. In this example, the user selects all categories and requests a review before any deletion.

![Illustrative scope selection showing all content categories and review-before-deletion mode](assets/01-scope.png)

### 2. Inspect the LLM's findings

The agent scans available history, summarizes matches, gives brief item-specific reasons, and separates clear matches from uncertain cases. In review mode, the user can approve the entire proposed batch or select a subset.

![Illustrative review of 24 scanned items with four clear matches and two uncertain cases](assets/02-review.png)

### 3. Verify the results

After authorized actions, the agent refreshes the relevant profile views and checks that each target has been deleted or its repost has been undone. The report records completed operations and items still pending a decision.

![Illustrative completion report showing two authored deletions, two undone reposts, and 20 retained items](assets/03-report.png)

## How it works

1. **Establish scope.** The user selects the categories, handling mode, and any additional date or content filters. The agent verifies that the profile is the signed-in user's own account.
2. **Read the full accessible history.** The agent follows profile tabs and available filters, scrolls to older items, and identifies each unique status. It checks the author's own reply separately from the parent post and deduplicates media that appears in multiple categories.
3. **Evaluate context.** The LLM considers the words, surrounding conversation, reposted material, and readable or visible media. It classifies the potential for offense or social harm and explains specific reasons for matches.
4. **Apply the selected mode.** Scan-only results are presented without mutations. Review-first mode waits for selected item approval. Automatic targeted and complete-deletion modes perform only the actions the user explicitly authorized.
5. **Verify and report.** Authored posts and replies are removed using the Delete action. Reposts are removed using Undo repost. The agent refreshes the relevant timelines, checks for remaining or newly loaded entries, and reports confirmed results and coverage limits.

### How content is assessed

The skill considers whether a reasonable audience or the targeted individual might experience content as abusive, degrading, discriminatory, threatening, or socially damaging. Examples include personal insults, harassment, hateful stereotypes, dehumanizing language, sexually degrading remarks, and cruel jokes about victims.

| Classification | Example | Targeted cleanup action |
| --- | --- | --- |
| **Clear match** | A direct degrading insult aimed at another person | Eligible for removal in automatic mode or review approval |
| **Needs review** | Ambiguous satire, a quote without context, or unavailable media | Preserve until the user approves removal |
| **Keep** | A respectful policy disagreement or benign conversation | Preserve |

Judgment is contextual. The skill distinguishes criticism from personal abuse, and reporting or condemning hateful language from endorsing it. A controversial topic alone does not qualify content for removal.

## Limitations

- This is an Agent Skill for X account history. Its effectiveness depends on the host's browser or connector, X's current interface, and the content the signed-in account can access.
- Deletion may be permanent and platform rate limits, inaccessible media, unavailable posts, and incomplete histories can affect coverage. The agent reports any unresolved items rather than assuming a complete cleanup.
- The skill covers the selected account's posts, replies, reposts, and media. Account deletion, likes, bookmarks, followers, direct messages, and content posted by other accounts are outside this workflow.
- Removing material from the account cannot erase screenshots, third-party copies, independently stored archives, or material already quoted elsewhere. LLM judgments about offensiveness can vary across audiences and cultures.

## Repository structure

```text
x-social-cleanup/
├── README.md
├── LICENSE
├── assets/
│   ├── banner.jpg
│   ├── 01-scope.png
│   ├── 02-review.png
│   └── 03-report.png
└── skills/
    └── x-social-cleanup/
        ├── SKILL.md
        └── agents/
            └── openai.yaml
```

The installable skill is located at [`skills/x-social-cleanup`](skills/x-social-cleanup). The [SKILL.md](skills/x-social-cleanup/SKILL.md) contains the workflow, content-assessment criteria, mutation procedures, and verification requirements.

## License

Released under the [MIT License](LICENSE).

This is an independent community project and is not affiliated with X Corp. or OpenAI.
