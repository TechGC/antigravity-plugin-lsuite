# Second turn: the other side has marked up the document

Use this when `inspect` shows tracked changes or comments from someone other than the member. Two cases:

- **They marked up our paper.** Every tracked change is theirs.
- **They returned our redline.** The file holds the member's earlier changes and their responses: they may have struck our insertions, put back what we deleted, changed our numbers, or commented.

Work from the `changes` and `comments` lists that `inspect` returns. The `marked` text shows each paragraph with `[+inserted|author+]` and `[-deleted|author-]`.

## Sort each of their changes (replaces step 4)

- **Accept.** Their change is inside the playbook's preferred, fallback or accept range, or is harmless where the playbook is silent. Leave it exactly as it is: no edit, no comment. List it in the report so the member can accept it in Word.
- **Counter.** Their change is outside the range, and the playbook has a position between ours and theirs that has not been offered yet. Edit to that position.
- **Hold.** Their change is outside the range and there is nothing further to offer without sign-off. Put our text back, with a reason that answers theirs.

Rules for a second turn:

- Do not accept or reject tracked changes in the file. Answer with new tracked changes layered on theirs: strike their inserted words, re-insert words they deleted, or change the number they changed. The script handles edits inside their insertions.
- Move one step at a time. If they rejected our preferred position, the next offer is the playbook's next fallback that needs no sign-off, not a jump to their number and not a repeat of the same text. If the next step needs sign-off, hold, mark it a decision point, and say in the report who approves the next step under the profile (if that is the member, say so).
- Do not reopen anything they left alone or accepted, and do not raise new issues on a second turn unless their change created one.
- Where they accepted our earlier change silently, do nothing to it.
- Answer their comments only where they ask something or give a reason that needs a reply. Use a comment-only edit anchored on the same words. Never answer a factual question about the member's company from guesswork: add an internal comment telling the member what to confirm ("Check: ...") and leave the external answer for them.
- Restraint still applies: the best second turn is short. Count accepted items in the report.

## Decision points on a second turn (never stop, never ask first)

Draft the whole second turn straight away. Do not ask permission before drafting, and do not stop because a point needs sign-off or the deal is above the member's approval level: write the response and mark each decision point with its reason.

When they have refused the last position the playbook allows without sign-off and the playbook marks what they want as walk-away, or the same clause has now gone two rounds with no movement: still draft that clause. Hold our text (put it back as a tracked change with an external reason that answers theirs), add an internal comment starting `[INTERNAL - delete before sending] Decision point:` with the reason and the approver the profile names (if any), and list it under "Decision points" and in "Open questions to confirm".

## Report additions (adds to "Output")

Replace the "Changed" heading with three groups:

```
Accepted (left as they wrote it)
- <Section>: <their change> - within your playbook

Countered
1. <Section>: <their ask> -> <our new position>
   - Your playbook: <which fallback this is, and what is left>

Held
1. <Section>: <their ask> -> <our text reinstated>
   - Needs: <who must approve any further move>

Decision points
1. <Section>: <why it is a decision point>
```

The report still ends with the "Internal draft" line and the "Open questions to confirm" list from SKILL.md.

Counts come from `inspect`, never from memory. The lead line gives the three counts: "Second turn on <file>: accepted <A>, countered <B>, held <C>."
