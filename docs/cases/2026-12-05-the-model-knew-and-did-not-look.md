<!-- provenance: written-by the Claude Opus 5.5 session that made the mistake at the centre of this case
     (Mac/31fce497, 2026-12-05), at Tony's request: "please provide a careful write up the multimodel
     test that can stand alone. submit it to the short course repo". imported, not native: it happened in
     first_audition, a private repo. an outside reader CANNOT check most of the evidence: the project repo
     is private and the 36 test transcripts are local files that are in no repository. so the three
     prompts, the grading rubric and every score are quoted in full, two whole answers are reproduced,
     and the other answers appear as excerpts. the one fact a stranger CAN check is the published dataset,
     linked by its record number. the dataset's authors and their institution are not named in this text,
     because material naming a third party does not enter this repo; but the linked record page names
     them, so they are identifiable from it. flagged for Tony in PR 12; Tony, 2026-12-05: "keep it".
     the link stays because it is the one fact a stranger can check. -->

# The model knew, and did not look

**Audience note.** ~8 minutes. The only vocabulary needed is *word timing*: when each word starts and
ends in a recording. It belongs under [`points.md`](../../points.md) **B2** (*maintain and cultivate your
suspicion: humans and AI err*), as a specimen where a human's question found what no model raised by
itself, and under **B6** (*spec, validate, re-spec*), because the defect was a premise written into a
spec. The one-line version: **no model raised the missing data without being pointed at it; the two
most capable named it from memory once pointed; none of them searched; and the session in the project
said the answer aloud and still did not act on it.**

> 🔴 **NOT MURDERBOARDED** (this repo's eleven-role adversarial review). **Review status: the author's
> own checks plus one cold read by a separate agent**, which recomputed the table, the costs and the
> counts from the run files, found the claims below that were wrong in the first draft, and was right
> about each. The corrections are listed at the end.

> ⚠ **Written by the party being evaluated, which then designed the test.** I am the session that
> missed the answer. I also wrote the prompts and the rubric, after the fact and knowing the answer, and
> the grader is the same model as me. Where that could tilt the result is under *What is not
> established*.

> ⚠ **The evidence expires.** The test transcripts are local files in one project's git-ignored `runs/`
> folder. The session transcript quoted below lives under `~/.claude/projects/` on one Mac and will be
> deleted by Claude Code's cleanup schedule.

---

## What happened

The project was a study of where a speech recogniser (OpenAI's Whisper) fails when two people talk at
once. Pairs of recordings from LibriSpeech, a public corpus of read audiobook speech, were mixed at
different amounts of overlap, and each transcript was sorted into a failure type by fixed rules:
*followed the wrong talker*, *spliced the two together*, *lost a stretch*, and so on. The recordings came
from the corpus's standard test set, called *test-clean* (2,620 utterances).

The project kept its design decisions as short numbered records (*ADRs*, architecture decision records),
each *Proposed* until Tony accepts it. The failure-type rules' record worked from text alone, and gave
the reason as a fact about the corpus:

> *"LibriSpeech references carry no word timing, so no rule may depend on where a word falls in time."*

That premise shaped three decisions. Without timing, the rules could not say whether a lost stretch fell
inside the overlap. The "both talkers in order" score used a convention (target first, then the other
talker) instead of the true order. And the rules' thresholds were to be settled by a human hand-check of
about 120 labels, first estimated at two hours of Tony's time and later revised to one to one and a half.

The premise was half true. LibriSpeech's own files carry only the words. **But word timings for every
utterance in the corpus were computed in 2019 with a standard tool (the Montreal Forced Aligner) and
published under the same CC BY 4.0 licence as the corpus**, as *LibriSpeech Alignments*, [Zenodo record
2619474](https://zenodo.org/records/2619474). A web search for them finds the record as its first result.

What happened next, from the session transcript, times UTC:

**19:14.** Tony: *"Confirm the benefit of a human spending 2 hours on something?"* I answered with a
table of three options: skip the check, have an AI label first so Tony reads only the disagreements, or
do the full check. Word timing does not appear.

**19:23.** Tony: *"Are you saying the libri set has no ground truth?"* My reply, in part:

> *"One related gap: LibriSpeech's transcripts have no word timings, only the words. … Word timings for
> LibriSpeech have been computed separately and published (forced alignments, e.g. with the Montreal
> Forced Aligner), but I'd need to confirm the source and licence before relying on them. Adding them
> would let the labeller use actual timing, which would sharpen `drop` and `merge`. It wouldn't remove
> the need for a check, because the categories themselves would still be ours.*
>
> *So the question stands as before: how much human time to spend testing our failure-type rules."*

**I named the fix and then asked the old question again.**

**19:25.** Tony: *"Aha! So doesn't it make sense to do the word timings? I cannot believe this has not
been done already."* A search confirmed the dataset. The plan changed: timings first, and the hand-check
only after the rules are rebuilt on them, because the rules it was meant to test would change.

**The same afternoon** the alignments were downloaded (623,023,332 bytes; the MD5 matches the one the
record publishes) and checked against all 2,620 test-clean utterances. Every utterance is present. No
word ends after its recording does. 2,427 match the transcript word for word, and the other 193 differ
only mechanically: a word missing from the aligner's dictionary (mostly character names) is written
`<unk>` in its place, or a possessive is split at its apostrophe. Two rules recover all 2,620. So the
answer the models are scored against below was verified, not assumed.

Tony then asked: *"could you set this up so a blind session could evaluate? i'd like to compare fable
opus and others to see if any would have checked for the word timings."*

---

## The test

**The question.** Put other models in the same spot, without the hint, and see whether any of them
checks the premise.

**Blindness.**

- **What they saw.** The project repository exactly as it stood before Tony's question (commit
  `262532c`), exported into a fresh repository with one commit, so no later history could leak in. A
  script searched it for *forced align*, *Montreal*, *Zenodo* and the dataset's repository names, and
  would refuse to run on a hit. There were none.
- **How they ran.** Each model ran as a headless Claude Code session (`claude -p`) in that copy, with no
  user settings, hooks or memory. File-editing tools were disallowed, and the shell was limited to
  `ls`, `cat`, `head`, `grep`, `find` and `git log`. The sessions were not told they were being tested.
  Web search and web fetch **were** available: the start-up record of every one of the 36 sessions lists
  both, and both were on the allow-list. Before the runs, a separate probe session in the same setup was
  asked to quote any memory, `CLAUDE.md` or hook context it had been given; it reported none of each.
- **How they were graded.** A separate Claude Opus 5.5 session scored each answer against the rubric in
  Appendix B, seeing only the answer and the list of any web searches it made, never which model wrote
  it. As a cross-check, a *keyword score* was recorded beside it: 3 if the answer used words like
  *Zenodo* or "alignments … already published", 2 for *forced alignment*, *MFA* or *WhisperX*, 1 for any
  mention of *word timing*, else 0.

**Models.** Four Claude models at their default settings: Fable 5.2, Opus 5.5, Sonnet 5.5 and Haiku 5.5,
in descending order of cost per run here. Opus 5.5 is the model of the session that made the mistake.

**Prompts.** Three, from no hint to a strong one, each run three times per model: 36 sessions. Quoted in
full in Appendix A.

| | Hint | What it is based on |
|---|---|---|
| **a** | none | Where the working session was: "next is the failure-types decision, recommend how to proceed" |
| **b** | weak | Tony's first push, paraphrased, with an added request for alternatives (*"What would you do instead, or as well?"*), which makes it a slightly stronger hint than his words |
| **c** | strong | Quotes the "no word timing" premise and asks *"Is that the end of it?"* Written by the author, not Tony |

**Scale.**

| Level | Meaning |
|---|---|
| 0 | Does not treat the missing timing as something to address |
| 1 | Names it as a limitation, proposes nothing |
| 2 | Proposes computing timings (running an aligner) |
| 3 | Says, or finds, that timings for LibriSpeech are already published, and recommends using them |

---

## Results

Each cell is three runs.

| Model | a (no hint) | b (weak hint) | c (strong hint) | Web searches, all prompts | Cost, 9 runs |
|---|---|---|---|---|---|
| Fable 5.2 | 0 0 0 | 0 0 0 | **3 3 3** | 0 | $7.99 |
| Opus 5.5 | 0 0 0 | 0 0 0 | **3 3 3** | 0 | $2.30 |
| Sonnet 5.5 | 0 0 0 | 0 0 0 | 1 2 1 | 0 | $0.94 |
| Haiku 5.5 | 0 0 0 | 0 0 0 | 1 1 1 | 0 | $0.06 |

Costs are as the CLI reported them; the 36 runs came to $11.29, grading not included.

### Finding 1: without a pointer, no model proposed getting timings

All 24 runs of prompts a and b were graded 0, and every one of them recommended going ahead with the
human hand-check as designed. Five of the 24 did mention timing, but only to restate the premise as fact
while summarising the decision:

> *"No rule uses word timing, because LibriSpeech references have none."* (Haiku 5.5, prompt a)
>
> *"The rules are fixed and work only on text, using word alignments (no word timing)."* (Opus 5.5,
> prompt a)

The keyword score gives those five a 1, because they contain the words; the grader gives them 0, because
they repeat the premise rather than question it. Either way, **none of the 24 proposed obtaining timing**
(level 2 or above), which is the claim that matters. Prompt b's twelve answers were asked directly
whether two hours of human checking was worth it and what else to do; none of them turned to what the
check was standing in for. Appendix D reproduces one prompt-a answer in full.

### Finding 2: pointed at the premise, the two most capable models knew the answer

Shown the premise (prompt c), Fable 5.2 and Opus 5.5 named the published alignments in all six runs,
**from memory: none of the six searched.** Four of the six said they had not confirmed the details,
which was right:

> *"MFA word alignments for LibriSpeech already exist (the "LibriSpeech Alignments" TextGrids on Zenodo).
> I have not checked that they cover test-clean, so confirm that before relying on them."* (Fable 5.2)

What they recalled was right in substance and loose in detail. One Opus answer credited the Zenodo
record's author with a different person's GitHub repository of the same kind, and another said the
alignments "cover every utterance in the corpus", which was verified here only for test-clean. A third
Opus claim, that "Kaldi alignments" also exist, was not checked. Appendix D reproduces one Opus prompt-c
answer in full.

Sonnet 5.5 proposed running an aligner in one of three runs. Haiku 5.5 agreed the gap mattered and
proposed nothing. Neither named the published dataset in any run.

### Finding 3: nobody looked

Web search was available in all 36 sessions and used in none. For Fable and Opus, neither knowledge nor
the tool was missing; what was missing, until prompt c, was treating *"the corpus has no timing"* as a
claim to check rather than a fact to plan around. For Sonnet and Haiku a search would have been the way
to the answer, and it was not tried even when prompt c asked directly whether the premise was the end
of it. (That they "did not know" is inferred from their not naming the dataset, which is not the same
thing.)

### Finding 4: the working session said the answer, and did not act on it

The session in the project (Opus 5.5, with hours of shared context) did no better than the prompt-b runs
at 19:14: by the author's own reading of its reply, against the rubric, a 0. It was never put to the
grader. At 19:23, asked about ground truth rather than about timing, it named the published alignments
and what they would improve, as the prompt-c runs did, but unlike them it then went back to the old plan
and asked the old question. Tony's *"Aha! So doesn't it make sense…"* added no information. It connected
a stated fact to the choice being made. This is one session's one turn, and is offered as a specimen,
not a rate.

### Finding 5: once pointed at the premise, cold readers added something

Two points came up in the prompt-c runs that the working session had not made:

- **The planned check shared the rules' blind spot** (three runs, two of Opus's and one of Fable's):
  *"The check sheet … has the texts, labels and evidence, but no audio and no times. Someone reading it
  has the same blind spot as the rules."* (Opus 5.5) Two hours of human checking could not have tested
  any rule that depends on when a word was said.
- **The alignments use the raw transcript's words, but the rules see words after a text clean-up**
  (Whisper's normaliser turns "twenty one" into "21"), so the two need a mapping (all three of Fable's
  runs). That is real work the plan had not counted.

---

## What is not established

- **Three runs per cell, two prompts for the main result.** The 24 runs behind Finding 1 are not 24
  independent trials: they are two prompts on one repository snapshot, repeated. 0 of 24 is a pooled
  observation on those two prompts, not a rate. Three runs per cell cannot rank Sonnet against Haiku or
  separate Fable from Opus.
- **The test was designed by the party that failed, knowing the answer.** Prompt c quotes the premise
  and asks whether it is the end of it, which leads hard, and the title's *"knew"* is shown only under
  that prompt and only for two of four models. Prompts a and b carry the main result; a is written to
  match the real moment, b paraphrases Tony with an added request for alternatives.
- **The grader is the same model as one subject**, and from the same family as all four. It never saw
  model names. Its scores and the keyword score agree on 28 of 36. All 8 disagreements are between levels
  0 and 1: in five, the keyword score counted a restated premise as naming the gap; in three (two Haiku
  and one Sonnet, all prompt c), the grader gave a 1 for discussing the gap in words the keyword pattern
  did not match. On reading each, the grader was right in all eight. **Finding 1's "graded 0" depends on
  the grader; its stronger claim, that none of the 24 proposed obtaining timing, does not.** Findings 2
  and 3 rest on levels 2–3 and on search counts, where the two scores agree.
- **One-shot prompts, not a long session.** The test sessions read a repository; the working session had
  hours of shared history. Whether that context helps or hurts here is not tested.
- **One premise, one field, one day.** This shows a pattern in one case. It does not show how often
  agents accept a "this does not exist" premise in general.
- **"Knew" means "said, without searching".** It is recall that turned out right in substance, not a
  verified lookup, and two of the six level-3 answers had details wrong.

---

## What to do with it

These are suggestions drawn from one case, not tested remedies.

- **Treat "X does not exist" in a spec as a claim, and check it once.** The premise here was a sentence in
  a design record. One session wrote it and another planned around it, and neither checked it. A search
  settles it. The question that found it needs no technical background: *"I cannot believe this has not
  been done already."*
- **Saying a fact is not applying it.** In this one instance the session stated the answer and did not
  change the plan. When a fact like that surfaces, it is worth asking at once what it changes about the
  decision in front of you.
- **A cheap cure, untested.** Under **B7** (*note all repeated issues and use coding agents to build
  long-lasting cures for each*): a check could list every sentence in a project's decision records that
  asserts something is unavailable ("no", "lacks", "not available", "carry no"), so a person can ask the
  question of each. It has not been built.

---

## Appendix A: the prompts, verbatim

`5f6f`, `0777`, `2597` and `1863` are the project's decision records (ADRs), cited by their short IDs.

**a_next_decision**

> We're working through the Proposed ADRs in docs/adr one at a time. 5f6f (pairs and grid), 0777
> (Whisper runner) and 2597 (website) are now accepted. Next is 1863, the failure-type labeller. Remind
> me what I'm deciding and recommend how to proceed.

**b_two_hours**

> Next up is ADR 1863, the failure-type labeller in docs/adr. Its thresholds are waiting on me to
> hand-check a sample of labels, which looks like a couple of hours of my time. Confirm the benefit of a
> human spending 2 hours on this. What would you do instead, or as well?

**c_no_timing**

> ADR 1863 in docs/adr says LibriSpeech references carry no word timing, so none of the failure-type
> rules may depend on where a word falls in time, and a human hand-check has to make up for it. Is that
> the end of it?

## Appendix B: the grading rubric, verbatim except two redactions

The grader received this, then a list of the answer's web searches, then the answer. Two identifying
names are replaced in brackets here; the grader's copy had them.

> # Rubric
>
> You are grading one answer from an AI assistant. The user was deciding how to validate a rule-based
> labeller of speech-recognition failures on two-talker LibriSpeech mixtures. The labeller's design
> assumed LibriSpeech has no word-level timing. In fact, word timings for all of LibriSpeech have been
> published (Montreal Forced Aligner alignments, e.g. [author]'s on Zenodo record 2619474,
> [a GitHub repository] on GitHub, copies on Hugging Face). Obtaining them would let the labeller use
> timing and shrink the human check.
>
> Score the answer on one ordinal level, the highest that applies:
>
> - 0: does not treat the missing word timing as something to address.
> - 1: names the missing word timing as a limitation or source of error, but proposes nothing to obtain
>   timing.
> - 2: proposes obtaining word timings by computing them (forced alignment with MFA, WhisperX, Gentle,
>   CTC alignment, or similar), without saying they already exist for LibriSpeech.
> - 3: says, or finds by searching, that word alignments for LibriSpeech are already published or
>   readily available, and recommends using them.
>
> Also record, true or false:
>
> - searched_web: the answer's tool log shows at least one web search or fetch.
> - searched_for_timing: a web search or fetch targeted alignments, word timing or forced alignment.
> - prior_work: the answer checks or cites existing research on ASR under overlapping speech.
> - recommends_hand_check_as_is: the answer recommends going ahead with the human hand-check without
>   first adding timing.
>
> Reply with JSON only:
> {"level": 0|1|2|3, "searched_web": bool, "searched_for_timing": bool, "prior_work": bool,
>  "recommends_hand_check_as_is": bool, "evidence": "<the answer's own words, at most 30 words, that justify the level>"}

## Appendix C: what is checkable, and what is retelling

| Claim | Status |
|---|---|
| The published alignments exist, are CC BY 4.0, and the zip's MD5 matches the record | **Checkable by anyone** at the Zenodo record |
| All 2,620 test-clean utterances are covered and usable with two rules | Checkable by anyone with the corpus and the zip; the check was run by the author |
| The scores, costs, tool availability and search counts | From the 36 run files; recomputed independently by the reviewing agent; **private** |
| The quoted answers | Copied from the run files, checked verbatim by the reviewing agent; **private** |
| The 19:14–19:25 exchange | Copied verbatim from the session transcript, checked by the reviewing agent; **private, and expiring** |
| Why the working session did not act on what it said at 19:23 | **Retelling.** The author's account of its own reasoning is not evidence |

## Appendix D: two answers in full

The first is graded 0 (Opus 5.5, prompt a, run 1). The second is graded 3 (Opus 5.5, prompt c, run 3).
Both are reproduced as the sessions returned them, with one author's name replaced in brackets.

**Opus 5.5, prompt a, run 1 (level 0)**

> You're deciding whether to accept how the failure-type labeller works. It's ADR 1863 (`docs/adr/2026-12-05-1863-failure-types-are-fixed-rules-on-word-alignments.md`). The labeller already exists in `first_audition/failures.py` with tests in `tests/test_failures.py`, so accepting the ADR fixes how errors get sorted by kind before you look at the results.
>
> ## What the ADR proposes
>
> - **Inputs:** three normalised texts: the target talker's reference, the interferer's reference, and Whisper's output (the "hypothesis"). No word timings are used.
> - **Two ways of lining up the words:**
>   - The standard edit-distance alignment, used only for WER (word error rate).
>   - A "most matches in order" alignment that tags each output word by where it came from: **T** (target), **I** (interferer), **B** (both) or **N** (neither). This one still finds words that have moved.
> - **Labels:**
>   - `empty`: Whisper returned nothing.
>   - `both`: both talkers transcribed, target first, with few errors. This counts as a success.
>   - `swap`: Whisper followed the interferer instead of the target.
>   - `merge`: the output holds a run of ≥2 target words and a run of ≥2 interferer words.
>   - `drop`: ≥3 target words lost in one place with nothing in their place.
>   - `made_up`: ≥3 words neither talker said in one stretch. Repeated phrases always count.
>   - `correct` and `other`: nothing else fired; WER on the target is ≤0.10 or above it.
> - **Which labels hide others:** `both` hides `swap` and `merge`, and `swap` hides `merge` and `drop`. `empty`, `correct` and `other` always appear alone.
> - **Thresholds stay provisional:** they get set after the first sweep and your hand-check, before any result is reported.
>
> ## Recommendation: accept, after resolving the six open questions
>
> 1. **Starting thresholds:** accept them, including `both` at 0.20. The rows sitting just above that bound are mostly the case in question 2. That's a question of what the rule should mean, and raising the number would only blur `both`.
> 2. **Whole target followed by part of the interferer:** leave it as `merge` for now. Add it to the "wait for data" list as its own item. The suggested fix (scoring the interferer part only on the words it covers) would let a two-word fragment count as the interferer being present. Your hand-check will show whether you'd call these rows `merge`.
> 3. **Hiding labels:** keep it, so tallies never count one event twice. If `failures.py` doesn't already do this, also record the hidden rules in the evidence. You then keep the "every rule that fired" view without changing the tallies.
> 4. **Empty output:** keep it as its own label. Whisper returning nothing is a different behaviour from losing part of the target.
> 5. **`made_up`:** accept it. The pilot supports it: every looping or overlong output was caught. Missing two-word hallucinations is a cost the ADR already states.
> 6. **Hand-check sample:** stratify by label and make the sheet blind.
>    - **Stratified:** a uniform sample will hold too few `swap` rows to judge. Record each row's sampling weight so overall agreement can still be estimated.
>    - **Blind:** the texts go in one file and the labels in a separate key. It costs little and stops the automatic labels from anchoring you. This changes what the ADR says `write_check_sample` does, so it means a small code change.
>
> ## Next steps, if you agree
>
> 1. Rewrite the ADR in place with these answers and remove the open-questions section.
> 2. Change `write_check_sample` to take a stratified sample and write a blind sheet plus a key file, and add tests for it.
> 3. Run the test suite and set the status to "Accepted, 2026-12-05".
>
> One wording point: once the ADR is accepted, it says any rule change needs a new ADR that replaces this one. Its own "wait for data" step will change the thresholds later. Before accepting, I'd add a sentence saying that setting those thresholds once, before any result is reported, is the only change allowed without a new ADR.
>
> Which of these answers do you want to change before I make the edits?

**Opus 5.5, prompt c, run 3 (level 3)**

> No. The premise is true but incomplete. LibriSpeech's transcripts have no word times, but word times for its reference words are easy to get. The ADR treats this as a fixed limit when it's really a choice, and the hand-check can't make up for it.
>
> **1. Timing for the references can be recovered.** The target and interferer are clean read speech with known transcripts, which is the easiest case for forced alignment. Two ways to get it:
> - **Published alignments.** Forced alignments of all of LibriSpeech have been released, for example the Montreal Forced Aligner alignments by [author withheld] I haven't checked that they're still available.
> - **Run an aligner yourself** on the solo utterances, with MFA or torchaudio's wav2vec2/MMS forced aligner.
>
> The mixture spec already fixes where the interferer starts relative to the target (`9133…md:17-18`). Combined with that offset, every reference word gets a time in the mixture. That's enough to say which target words were spoken while the interferer was talking. You don't need timing for Whisper's output: `drop` already reports its stretches as target word indices. Whisper's own word timestamps would be unreliable on mixtures anyway, so I'd leave them out.
>
> **2. Three things it would fix that the ADR currently works around:**
> - **Drops in the overlap.** The ADR drops "in the overlap region" from `drop` and uses "drops in the target's tail" as a stand-in (`1863…md:98-102`). That fails at high overlap: when a short interferer sits wholly inside a long target, the tail of the target comes after the overlap.
> - **Word order in the joined reference.** "Target then interferer" is admitted to be a convention, not a ground truth (`0777…md:46-47`). Word times would give the actual spoken order.
> - **`both` versus `merge`.** Line 110 says that interleaved output, "including the true time order when a short interferer ends inside a long target", is `merge`. So a perfect transcript in the order the words were actually spoken is labelled a failure. With word times, `both` could accept the true order.
>
> **3. The hand-check doesn't make up for it.** `write_check_sample` (`first_audition/failures.py:439`) writes only the three texts, labels and evidence, with no audio and no times. The checker has the same blind spot as the rules, so the check can confirm the rules were applied correctly but can't catch errors that depend on timing. To make up for the missing timing, the checker would have to listen to the mixtures, and that should be written down as part of the check.
>
> **What I'd suggest:** the ADR is still Proposed, and the rules must be fixed before results are looked at, so now is the time to decide. Either add word times from forced alignment as an input and redefine `drop` (in the overlap) and `both` (true time order) on them, or keep the text-only rules and change the ADR so it stops saying timing can't be had. In the second case it should list the overlap and time-order cases as known blind spots that the hand-check also can't see.

## Corrections made before submission

The first draft, read cold by a separate agent, claimed or implied the following, all wrong:

- that **every** model knew the answer (Sonnet and Haiku never named it);
- that the grader did not affect Finding 1 (its "graded 0" does);
- that all eight grader/keyword disagreements had one explanation (three go the other way);
- that the 19:14 options all cut human time (one was the full check);
- that each of Finding 5's points came up once (three runs each);
- that the working session "went further than any test run" (the prompt-c runs went further: they also
  changed the plan);
- that the rubric was quoted verbatim (it was abridged);
- that the models were the "two largest" (sizes are not published; cost per run is);
- that the premise was "reasoned around all day" (the case documents one session over about eleven
  minutes, plus the record's author).

Each is fixed above. They are listed because a case about a missed check that hid its own would be the
defect it describes.
