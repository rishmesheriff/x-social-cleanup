---
name: x-social-cleanup
description: Review a signed-in X (Twitter) account's posts, replies or comments, reposts, and media for potentially offensive or socially harmful content, and remove selected content with the user's authorization. Use for X reputation cleanup, social media history review, or complete deletion of selected X content categories.
---

# X Social Cleanup

## Ask what to clean

At the beginning of every new cleanup, ask the user which parts of their X account they want scanned. Wait for their answer before deciding the scope. Present the questions together, using a choice tool when available.

**Which X content should I clean up?**

- All posts (including quote posts)
- All replies / comments
- All reposts
- All media (photos, GIFs, videos, and livestreams in your posts or replies)
- All of the above

Allow the user to specify multiple categories or a date range. Explain that selecting Media can delete the entire post or reply containing the attachment. Undoing a repost removes it from the user's account.

**How should I handle the content I find?**

- Scan only and show findings
- Find potentially offensive or socially harmful content and automatically remove clear matches
- Find potentially offensive or socially harmful content and show me the proposed deletions first
- Delete every item in the selected categories

The targeted cleanup is the default intent. Scan-only mode never makes changes. Explain that post and reply deletion is permanent, and that in automatic targeted mode uncertain cases will be kept for review. Selecting automatic removal or complete deletion explicitly authorizes those operations for the agreed scope. If the user's answer only selects a category, clarify the deletion mode before deleting. An audit-only or preview request authorizes scanning only. A resumed run uses the decisions already made for that run.

## Scan the account

Use the signed-in X session through a suitable connector if one exposes the required operations, or through the computer-use/browser tools. For browser work, follow the current browser tool documentation and select the existing X tab if available. Confirm that the profile belongs to the signed-in account using the account menu and the profile's Edit profile control. Do not assume a saved username or request credentials if a session is already signed in. If the session needs sign-in, follow the browser's authentication workflow.

Navigate through the selected profile categories. X has separate Posts, Replies, Reposts, and Media tabs when available. Posts includes the user's original and quote posts. Replies is the user's responses to other posts or threads, and can show other people's parent posts as context. Reposts contains posts shared by the user, usually with a **You reposted** indicator. Media contains the user's posts or replies with photos, videos, or GIFs. Some versions expose All under the Posts tab and Photos, Videos, and Livestreams under the Media tab. Check the relevant filters when present, including all available media types when Media is selected. Inspect the visible UI to verify the actual category and authorship for every item.

- Scan the full history in each selected category, including older entries loaded by scrolling or pagination. Follow visible links to the post detail where needed for context. A partially loaded timeline, a temporarily blank list, or an off-screen item is not evidence that the history is exhausted.
- Track a unique entry using its visible status URL or stable identifier, author, date, category or categories, and relevant text/media. Deduplicate overlapping tabs. In particular, a reply with an attachment may also appear under Media. Treat a quote post as the user's post, with the quoted material as context. Under Media alone, target the user's own media-containing posts and replies. Handle reposts when Reposts is selected.
- For replies, inspect the user's actual response and, as needed, the parent or thread to establish meaning. Never confuse the parent author's post with the user's reply. For reposts, evaluate the original post's content and the reputational effect of sharing it, then remove only the user's repost. For media, inspect visible images, captions, the video content or available transcript, and accompanying text when needed. Do not guess what an inaccessible image or video depicts.
- For a long history, use batches and retain an in-session record of scanned IDs, category, classification, rationale, and completed operations. Keep the browser interaction grounded in current rendered UI. Do not use extracted account cookies, private endpoints, unsupported automation, or random third-party deletion services.

## Evaluate potentially offensive content

Use the LLM's contextual judgment independently on each item in targeted mode. Consider what a reasonable audience or the person targeted might find abusive, humiliating, discriminatory, threatening, or socially damaging. Consider the user's own words or conduct, the content they chose to repost, and relevant image or video content. Account for sarcasm, quotation, humor, criticism, discussion of sensitive topics, and the surrounding conversation.

Classify entries as follows:

- **Clear match — remove in automatic mode:** targeted personal insults or degrading name-calling, hostile harassment/bullying, slurs and identity-based prejudice, hateful stereotypes, dehumanizing remarks, threats or encouragement of violence, sexually degrading or harassing comments, mocking victims or tragedies, humiliating disclosures or cruel jokes directed at others, and similarly clear offensive or harmful content. A public figure can also be the target of personal abuse. A repost sharing such material may reasonably reflect on the user's account. Use the actual content and context to support the judgment.
- **Needs review — preserve pending a decision:** ambiguous sarcasm or irony, context-dependent humor, unclear quotations, provocative but potentially substantive criticism, contentious allegations, unfamiliar language or cultural references, inaccessible media, or anything where the intended meaning or harm cannot be confidently determined. Explain the concern briefly and ask before removing it if the user chooses to review.
- **Keep:** neutral or constructive conversation, respectful disagreement, ordinary political or religious opinions, legitimate criticism of conduct or policy, benign media, expressions of support, or other material without a meaningful offensive or harmful aspect. A sensitive topic, isolated profanity, political affiliation, protected identity, or disagreement with the LLM is insufficient by itself. Distinguish quoting or criticizing offensive language from endorsing it.

Do not equate potentially offensive with illegal or claim to know how every audience will react. Use concrete reasons grounded in the content. In complete-deletion mode, apply the selected scope to every item irrespective of its classification.

## Authorize and remove

In scan-only mode, report the findings with category, date, short relevant excerpt or description, reason, and status link when available, then finish without requesting or making deletions. Before changing anything in another mode, provide the user a concise account of the identified candidates and the intended action. In the review-first mode, show the proposed matches with date, category, a short relevant excerpt or description, reason, and status link when available. Let the user approve all, select a subset, or cancel. Obtain a decision for borderline cases before removing them. In the automatically authorized modes, summarize counts and scope before starting, do not ask for repeated per-item approvals, and proceed with the authorized targets. If deletion has not been authorized, keep the scan read-only and ask for authorization immediately before the batch. Never treat a request to inspect or classify content as permission to delete it.

Use the visible X controls for each approved target, checking the category, status ID, and account before the operation.

- **Original/quote post or reply:** open the target's own More menu, choose **Delete**, inspect the **Delete post?** confirmation, and select **Delete**. Check that X reports successful deletion or the target is removed. If media was the reason for removal, delete its enclosing authored post or reply only once.
- **Repost:** locate the particular entry marked **You reposted** and its currently activated **Reposted** control. Open the control and choose **Undo repost**. Verify the repost is removed or its active state is cleared. Do not delete the source author's post, change a like, or accidentally repost it again.

For repetitive work, batch only validated operations using the documented browser or connector interface. Re-identify each target from the current page state because X re-renders and shifts timelines. If the relevant action is missing, the status changes unexpectedly, an account or category changes, a rate limit appears, or the service reports a failure, inspect and resolve the issue before continuing. Avoid indefinite retries or duplicate mutations. A deleted or undone status can be marked complete only when the service or refreshed UI confirms it. Stop when every authorized target has been processed or a concrete access, platform, or permission blocker prevents progress.

## Verify completion

Refresh the selected category timelines after the cleanup. Scan any remaining entries and newly loaded older pages. In targeted mode, remaining neutral items and unapproved borderline cases are expected. Confirm all identified, authorized matches are absent or no longer reposted. In full deletion mode, verify each selected tab shows an authoritative empty state or no remaining items after loading finishes. Repeated loads may reveal older entries after the apparent end of a timeline, so rescan and handle newly discovered in-scope items according to the existing authorization and review mode. A profile's combined post count is useful context, but it does not establish that any specific category is empty.

Report the account handle, the number scanned, the number of authored posts/replies deleted and reposts undone (deduplicated), any media matches included in those counts, the remaining borderline/unverifiable items, and any failures or coverage limits. State when the selected categories were verified empty, or when all authorized matches were removed. Do not claim to have erased screenshots, third-party copies, or unavailable history.
