# Notes: "So You Want to Write a Blog With Claude?"

Working notes for the post at `_posts/2026-11-02-blog-so-you-want-to-write-a-blog-with-claude.md` (v1 was "In Which the Answer Is D"). Drafts v4 to v9 are kept in `drafts/` next to this file as a record of the process; v1 to v3 were not kept. Paths to `_drafts/` below are where the drafts lived while we worked on them. The post is about how we write this blog: human-edited, LLM-written.

## Triggers (facts only)

- A former colleague (she/her) posted on LinkedIn. OK to quote, anonymously. Verbatim (her "Al" is "AI" in the original; the LinkedIn font made it look like an L):
  > I started writing this weekend. I have ideas, but I also have a full time job. So l use the tools available to me, including Claude. It's my ideas, my perspective and my angle, but it is put together by AI.
  > Would you say it's:
  > A. Written by me
  > B. Written by me and AI-assisted
  > C. Written by AI?
- A stranger on Reddit replied to Bernd's comment, which linked the measuring post. Not a friendly place. The only line the post uses, verbatim:
  > Did you write the article? Because it reads like LLM output.
- The rest of the thread (Bernd's comment, the stranger's objections to the measuring post) is left out of these notes on purpose: it was about the measuring post, not this one, and the "unreal" storyline was cut from the post entirely.

## Bernd's position

- Division of labour: wording is often Claude's; Bernd does heavy editing and steering; all ideas and thoughts are his.
- Answer to A/B/C: a defiant fourth option, **D: my thinking, its typing, my name, my responsibility.**
- Stance: defiant (yes, and I'm transparent about it) plus how-to, because people are interested.
- He cares that it reads as high quality. "Reads like an LLM" usually signals not good, coherent or understandable enough. Thesis: "reads like an LLM" is a bug report, not a provenance question (the post's one allowed "not X, it's Y").

## Evidence for the how-to

- Repo: `AGENTS.md` (loaded via `CLAUDE.md`) → `agents/WRITING-GUIDE.md`; `notes/` per post; Jekyll excludes both.
- Guide history: created 2026-03-12 (746b639), em-dash ban 2026-04-01 (86a4896), facts-and-analogies rules + LLM-tell list + plant-and-pay-off 2026-07-28 (cd4e889).
- Before/after: humor post first draft (d105547) invented "over drinks" and made the acquaintance a "him". Truth: she/her, Bernd was herding his kids. Final version fixed both. That correction produced the "never invent scene details" rule.

## Style decisions

- Base: calm field-manual voice of the intern posts. Two visible seams: the before/after paragraph and (maybe) a disclosure at the end.
- Bernd: keep the voice simple. Short sentences, plain words. Rely only on what the writing guide recommends.
- No trial/courtroom frame (rejected).
- Don't edit the measuring post.

## Disclosure footer (this article only, not rolled out)

Bernd didn't like the first "Credits" draft. Open. Candidates to try after the first draft:
- None; the post itself is the disclosure.
- One plain line at the end: "Written the way this post describes: my thinking, Claude Code's first draft, my edits."
- One plain line at the top as a notice box.

## Round 5 decisions (2026-10-31)

- New title, breaking the "In Which" pattern: **"So You Want to Write a Blog With Claude?"** The question is the basis and the angle: how, pitfalls, quality, problems, gains, risks. The two triggers become the opening.
- Claude writes **all** the sentences. Bernd reads all of them and edits until good enough ("not perfect! That's good enough's enemy").
- People pointing it out "as if they caught me" while he's fully transparent: annoying. Keep it.
- "The bug report" section: not happy yet, rethink.
- "How we do it": pinned. **This session is the blueprint** (log below).
- "Over drinks": confirmed Claude invented it and Bernd corrected it. Rework or find other examples.
- LinkedIn quote fixes fine. Numbers fine. Voice "not fully mine, but fine."

## Session log (blueprint for the "how" section)

1. Orientation: Bernd asks Claude to read the repo and tell him back what the process is. Claude reads AGENTS.md, the guide, posts, notes, and git history, and summarizes the loop.
2. Bernd gives the triggers. Claude proposes an angle and outline and asks for what it can't know (exact quotes, details about people).
3. Bernd brings raw material: the Reddit thread, the LinkedIn post, his split of the work, his stance.
4. Claude checks the material against the source: "unreal" isn't in the measuring post; two of four objections are answered in it.
5. Argument: Claude frames "unreal" as the human's hype; Bernd: "I stand behind my claims." The angle changes. Trial style proposed and rejected. "Credits" block proposed and not liked. "Your voice is too complicated."
6. Notes file, then first draft (~1,350 words).
7. Rendered preview in chat. Bernd's reaction: new title, new angle, rethink two sections, voice "not fully mine, but fine."

## More before/after material

- Hiring post (dcb05c4): draft said "four technical interviews and spent most of them saying nothing"; Bernd fixed it to what he did: "I listened, watched, asked questions, and now and then pointed someone back on course." Also cut "The agent isn't contraband; it's the exam paper." Closing changed from "Drafted, as usual, with heavy help from the intern. It read the trap map and assures me It would have caught all four lies immediately" to "Co-written, as ever, with Claude Code."
- Counterexampled post: per memory, the folding-iPhone price joke replaced an invented personal detail (pre-commit, no diff in git).
- This session: Claude assigned Bernd an opinion he doesn't hold ("the hype was yours").

## Round 7: line-by-line pass (2026-11-01)

- Bernd's wording: "good enough, not perfect" note; "aggressively transparent ... people still manage to miss it."
- No Reddit as the example in the pitfalls. "Sands off" renamed to "It waters down what you think" (example: v1 said "most" sentences; Bernd had said wording is "often" Claude's, then clarified "all"). "Reads smoothly" renamed to "It sounds plausible and means nothing" (Bernd: "sounds plausible, but is devoid of true meaning"). Examples: early About page "almost poetic" paragraph (fcfd514, cut in 6f5681e; confirm Claude wrote it), and Claude's line from this session "That bar is also what keeps the next section in check" (Bernd: a bar is passed or it's something else; creates no image).
- How section stays flexible until publish.

## Round 8: "the text argues with itself" (2026-11-01)

- Bernd: opposites can both be true. Claude always writes the text; Bernd always delivers the instructions; he calls that editing. Humans find the nuance hard.
- Understanding: the process helps understanding, but it's sometimes hard to tell real from superficial understanding (planted in gains, paid off in costs).
- Claude's suggestions don't blur his thinking: he often disagrees, which sharpens his thinking.
- Pitfalls reframed as "Where it stops being mine", each with "The catch:" (how-to, not confession).
- Cut length later, once we know what to shorten.

## Round 9 (2026-11-01)

- Bernd confirmed all made-up lines (lunch, first paper, reading for evidence, no clean catch). Don't ask again.
- Next: compress, cut fluff and LLM-isms, "get out of the average".
- v5 written to _drafts/so-you-want-to-write-a-blog-with-claude-v5.md (~1,150 words) for comparison with the _posts version (~1,900). Structure: story of this post's versions ("Yes" / "No. Claude did." / "Claude typed it."), Bernd's instructions quoted verbatim, a word count. Session count at v5: Bernd ~1,500 own words (excl. pastes), Claude ~14,000 chat + ~5,500 draft words. Update the numbers before publishing.
- v6 (merge of v5 readability + _posts content) at _drafts/so-you-want-to-write-a-blog-with-claude-v6.md, ~1,650 words.
- v7 (wry, medium-strong tone, Schmäh/Pratchett) at _drafts/so-you-want-to-write-a-blog-with-claude-v7.md, ~1,500 words. Bernd: 'positive cynicism', v6 'a bit too clinical'.
- Round: "unreal" storyline removed entirely (Bernd: only the "did you write it" point matters; it shows readers miss the disclaimers).
- Disclaimer: own section "## The disclaimer" (anchor #the-disclaimer), notice box, no bold. Lead-in uses Bernd's image: clown in a business suit holding a sign. Images: assets/images/2026-11-01-clown-with-sign-deadpan.jpg (used) and -zany.jpg (alternative), both 2560x1429, generated by Bernd.

## Round 10: v8, git wordplay (2026-11-01)

- Bernd shared a song ("Malfoid") as the kind of wit to try: one borrowed vocabulary, used throughout, so lines work on two levels.
- v8 at _drafts/so-you-want-to-write-a-blog-with-claude-v8.md borrows git: `git blame` (planted in A/B/C, paid off at the end), log of reverts, merge conflict / "Accept Both Changes", clean merge = clinical, shortlog count, cherry-picking, stash, push, untracked v7. v7 kept unchanged as fallback.
- Draft-two answer "No. Claude did." now shown; "Claude typed it." marked as the post-draft-three opening.
- `git blame` line only true if the commit is Bernd's with no AI trailer (repo rule).

## Round 11: v9, published (2026-11-02)

- Bernd edited v8 by hand (as an exception) for readability and character: new section headers, a crime/whodunit theme plus "I Shot the Sheriff" lines, the "rotten egg" `git blame` explanation, the "uncanny valley" ending and a human-typed last line.
- v9: zany clown image instead of deadpan; remaining headers themed (scene of the crime, if I am guilty I will pay, body count, motive, the one that got away); D as a list; `/me/` link.
- Bernd on the disclaimer vs. the human-typed last line: "this is not a contract. that's the kind of humor we need here."
- Published as `_posts/2026-11-02-blog-so-you-want-to-write-a-blog-with-claude.md` (identical to drafts/v9.md). Both clown images kept in `assets/images/`.
