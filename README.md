<p align="center">
  <img src="assets/banner.jpg" alt="X Social Cleanup — Expunge your social footprint. Posts, replies, reposts, and media." width="100%" />
</p>

# X Social Cleanup

**Scan your history for potential harm. Review the report and choose what to remove.**

X Social Cleanup is an instruction-only Agent Skill for Codex that reviews the history of a signed-in X (formerly Twitter) account. It can find potentially offensive or socially harmful posts, comments, replies, reposts, media and liked posts, help you decide what to remove, or clear entire content and interaction categories when you want a fresh start.

The skill uses an LLM to interpret individual posts in their conversational context and the account controls available to the agent to carry out authorized deletions, unlikes and repost removals. It supports a read-only audit as well as selective and complete cleanup.

[Install](#installation) · [Usage](#usage) · [Screen examples](#screen-examples) · [How it works](#how-it-works) · [Limitations](#limitations)

## Scan first, then decide what to remove

**A scan-only request is read-only. It produces a findings report with zero account changes.** You can use the report on its own, or authorize a separate cleanup after reviewing it.

1. **Scan your chosen categories.** Give Codex a scope and request the scan report.

   ```text
   Use $x-social-cleanup to scan my posts, replies, media, likes and reposts for potentially harmful content.
   Show me the report with candidate IDs, dates, links, reasons and proposed actions where available.
   Scan only. Do not remove anything.
   ```

2. **Review the findings.** The report distinguishes the following classifications.

   | Classification | Examples |
   | --- | --- |
   | Clear match | Targeted harassment, bullying, degrading insults, identity-based slurs, threats, encouragement of violence, sexual harassment or humiliating disclosures. |
   | Needs review | Ambiguous jokes or sarcasm, missing context, uncertain authorship or unavailable media. These await your judgment in targeted cleanup. |
   | Keep | Respectful opinions, ordinary disagreement, constructive criticism, benign content and reporting or condemning harmful language. |

3. **Approve what you want removed.** You can approve all clear matches, select specific items by their report IDs, or cancel. Ask Codex to run only the approved actions.

   ```text
   Remove only the clear matches I approved from the scan report.
   Keep the uncertain cases pending and verify every completed action.
   ```

Approved authored posts or replies can be deleted, and your selected likes or reposts can be undone. Account-side deletion may be permanent, so recovery depends on the platform. Automatic targeted cleanup and complete-category cleanup require their own explicit authorization. A complete-category scan can be performed without approving deletion.

See the [illustrated scan report and selective approval](#screen-examples) below.

## What you can clean

| Content type | What is reviewed and removable |
| --- | --- |
| **Posts** | Original posts and quote posts you authored |
| **Replies / comments** | Your responses to other posts, including older conversations |
| **Reposts** | Posts you reshared, using X's Undo repost action |
| **Media** | Your posts and replies containing photos, video, GIFs, or other visible media |
| **Likes** | Posts, replies and media you liked, using X's Unlike action |
| **All of the above** | The entire accessible history across those categories |

On each new run, select the categories, optionally narrow the date range, and choose how the skill should handle its findings.

| Mode | Behavior |
| --- | --- |
| **Scan only** | Review content and report findings. No account changes. |
| **Review before deletion** | Present potential matches, with their context, reasons and proposed actions, for approval. |
| **Automatic targeted cleanup** | Remove clear matches within the authorized scope and flag uncertain cases for review. |
| **Complete cleanup** | Remove every accessible item or interaction in the selected categories, regardless of classification. |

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
Use $x-social-cleanup to scan my liked posts for potentially offensive content and show me the findings before unliking anything.
```

After reviewing the findings, you can authorize a specific batch in the same conversation.

```text
Unlike all flagged posts, including those marked as requiring my judgment, and verify they have been removed from my Likes.
```

```text
Use $x-social-cleanup to unlike every accessible post I have liked and verify the result.
```

```text
Use $x-social-cleanup to remove all my posts, replies, reposts, media and likes.
```

The skill establishes which categories to scan and how findings should be handled before starting the operation. It uses any choices you've already stated. Select **Scan only** for an assessment, **Review before deletion** to approve candidates, **Automatic targeted cleanup** to authorize clear matches, or **Complete cleanup** to clear the chosen history. All of the above includes Likes.

Deleting authored content on X is permanent. Media removal can delete the entire authored post or reply containing a photo, video, or GIF. Undoing a repost removes your share from your profile. Unliking removes your own Like interaction with the original post.

### Review or remove Likes

In the current X desktop interface, open **History → Likes** from the main navigation. The private Likes history shows posts you've liked and loads older entries as you scroll. Some layouts offer Likes on your own profile. The skill records the original post's identity and date, inspects the text and accessible media, and explains potential matches. If the date of the like is unavailable, the report uses the original post date.

Before an authorized unlike, the agent checks the exact liked status and active heart, which may appear as **Liked** with an **Unlike** tooltip. It allows the surrounding thread and media to load and uses the original post's permalink if the timeline is unstable. The agent clicks the active heart once, confirms the inactive **Like** control, and checks the refreshed history against the approved and retained status IDs. A like alone does not establish the user's intention or beliefs.

#### Live workflow validation

The Likes workflow was tested end to end in the signed-in X desktop interface using a real, authorized account cleanup. The figures below are aggregate test results without account identifiers or post contents.

| Test outcome | Count |
| --- | ---: |
| Unique liked posts scanned | 42 |
| Clear matches approved for unliking | 5 |
| Borderline matches separately approved for unliking | 6 |
| **Likes successfully removed and verified** | **11** |
| Other original likes verified active after cleanup | 31 |
| Approved likes remaining in the refreshed history | 0 |

All 11 approved posts displayed inactive heart controls after removal. A fresh scan of History → Likes reached the end of the accessible timeline and confirmed the remaining 31 original likes. The scan inspected the text of all 42 posts and all 11 visible photos. One quoted video had incomplete spoken-dialogue coverage and was included among the user-approved borderline items.

## Screen examples

### Scan report and selective approval

These generated illustrations use fictional content and example counts. They demonstrate the workflow in a compatible agent host. Actual report formatting, coverage and available platform actions may vary.

![Illustrative read-only scan report with zero account changes](assets/cleanup-scan-report-example.jpg)

![Illustrative selected approvals and verified cleanup actions](assets/cleanup-selective-approval-example.jpg)


The following examples illustrate the skill's interaction and reporting with fictional content and account data. The exact appearance of choice prompts, browser controls, and results varies with the host environment.

### 1. Choose the scope and cleanup mode

The skill begins with a choice of content categories and handling modes. In this example, the user selects all categories and requests a review before any deletion.

![Illustrative scope selection showing all content categories and review-before-deletion mode](assets/01-scope.png)

### 2. Inspect the LLM's findings

The agent scans available history, summarizes matches, gives brief item-specific reasons, and separates clear matches from uncertain cases. In review mode, the user can approve the entire proposed batch or select a subset.

![Illustrative review of 24 scanned items with four clear matches and two uncertain cases](assets/02-review.png)

### 3. Verify the results

After authorized actions, the agent refreshes the relevant profile or private history views and checks that each authored post was deleted, like was removed, or repost was undone. The report records completed operations and items still pending a decision.

![Illustrative completion report showing two authored deletions, one undone repost, one unlike and 20 retained items](assets/03-report.png)

## How it works

1. **Establish scope.** The user selects the categories, handling mode, and any additional date or content filters. The agent verifies that the profile is the signed-in user's own account.
2. **Read the full accessible history.** The agent follows profile tabs and private Likes history, scrolls to older items, and identifies each unique status and the associated user interactions. It checks the user's own reply separately from the parent post and deduplicates media that appears in multiple categories.
3. **Evaluate context.** The LLM considers the words, surrounding conversation, liked and reposted material, and readable or visible media. It classifies the potential for offense or social harm and explains specific reasons for matches.
4. **Apply the selected mode.** Scan-only results are presented without mutations. Review-first mode waits for selected item approval. Automatic targeted and complete-deletion modes perform only the actions the user explicitly authorized.
5. **Verify and report.** Authored posts and replies are removed using Delete, likes using Unlike, and reposts using Undo repost. The agent refreshes the relevant timelines, checks for remaining or newly loaded entries, and reports confirmed results and coverage limits for each action.

### How content is assessed

The skill considers whether a reasonable audience or the targeted individual might experience content as abusive, degrading, discriminatory, threatening, or socially damaging. Examples include personal insults, harassment, hateful stereotypes, dehumanizing language, sexually degrading remarks, and cruel jokes about victims.

| Classification | Example | Targeted cleanup action |
| --- | --- | --- |
| **Clear match** | A direct degrading insult aimed at another person | Eligible for removal in automatic mode or review approval |
| **Clear match** | A liked post that urges others to harass someone | Eligible for authorized unlike |
| **Needs review** | Ambiguous satire, a quote without context, or unavailable media | Preserve until the user approves removal |
| **Needs review** | Liked provocative humor with unclear context | Preserve until the user approves an unlike |
| **Keep** | A respectful policy disagreement or benign conversation | Preserve |

Judgment is contextual. The skill distinguishes criticism from personal abuse, and reporting or condemning hateful language from endorsing it. A controversial topic alone does not qualify content for removal.

## Limitations

- This is an Agent Skill for X account history. Its effectiveness depends on the host's browser or connector, X's current interface, and the content the signed-in account can access.
- Deletion may be permanent and platform rate limits, inaccessible media, unavailable posts, and incomplete histories can affect coverage. The agent reports any unresolved items rather than assuming a complete cleanup.
- The skill covers the selected account's posts, replies, reposts, media and likes. Account deletion, bookmarks, followers, and direct messages are outside this workflow. Likes and reposts target the user's own interactions with other people's posts. Full coverage depends on the history the signed-in account can access.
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

