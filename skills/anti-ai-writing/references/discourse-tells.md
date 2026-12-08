# Discourse Tells: The Structural Layer

Layer 1 of this skill (`banned-list.md`) removes surface fingerprints: words, phrases, punctuation. Layer 2, this file, removes the fingerprints that survive a surface edit.

## Why this layer exists

Russell et al. (2026) built a parallel corpus: for each of 10,272 writing prompts, one published human story and one story from each of five LLMs, 61,608 stories in all. They extracted 304 interpretable discourse features per story. Five results matter here.

1. Discourse features alone separate human from AI writing at 93.2% macro-F1. That model has no access to word choice, punctuation, or sentence rhythm: the 47 style-dependent features are held out.
2. When 278 Gemini stories were rewritten to strip surface artifacts (cliché, purple prose, redundant exposition, with a phrase by phrase editing method called LAMP), the discourse classifier still caught them at 93.9% macro-F1, against 95.5% on the same stories before the edit. A drop of 1.6 points. Cleaning the surface barely moved the structure.
3. A compact set of core features (the paper reports 30) keeps about 91% of that performance, 84.8% macro-F1, and they group into a small number of habits.
4. The surface still matters. Classifiers trained on raw text separated human from AI at 99.7% or better. Layer 2 does not replace Layer 1. It covers what Layer 1 cannot reach.
5. No single dimension carries the signal. Trained on one dimension alone, the best (agents) reaches 80.2%. Remove any one dimension and the classifier loses at most 1.2 points. The habits travel together. See "Why one fix is not enough" below.

Point 2 is the reason for v2. A draft can pass the whole Layer 1 checklist and still be recognisable, because what gives it away is not the words. It is how the piece is built: what it explains, what it resolves, what it names, and who it talks to.

## Scope and honesty note

The study measured ~5,000-word fiction. This file extrapolates to emails, messages, posts, and marketing copy. The extrapolation is reasoned, not measured: the habits below are structural dispositions of the model, not genre conventions of the short story, and they show up in short-form drafts in a recognisable form. Two results support that reading without proving it. Detection did not differ significantly across six fiction genres (literary, science fiction, horror, adventure, fantasy, mystery), and it held steady across short, medium, and long stories once length was matched. Both tests stay inside fiction. Treat the percentages as the source's findings on fiction and the short-form applications as this skill's inference.

Two rules follow from that gap.

**Every number in this file is a measurement on fiction.** Not on emails, not on Slack, not on landing pages. Where a percentage appears below, read it as "in ~5,000-word short stories, this is how far apart the human and the models sat." The short-form rule attached to it is this skill's reading of that gap, and it is falsifiable in a way the number is not.

**Never quote these numbers to a writer.** The Diagnosis block says "stated takeaway in the final sentence." It does not say "77% of AI stories do this." Citing a fiction statistic to justify an edit on a client email launders a finding into a claim it does not support, and the writer has no way to check it. Name the habit. Leave the corpus out of it.

Some of these rules are wrong for some registers. See "Where this layer does not apply" at the bottom. Read it before applying anything here to a legal, technical, or compliance document.

---

## Table of contents

- The ten dimensions, and which reach short form
- Applying by length: the triage table
- Eight habits to cut
- Six signals to restore, and the budget that limits them
- The Claude-specific fingerprint
- Why one fix is not enough
- Batch convergence
- When v2 becomes the tell
- Quick scan checklist
- Where this layer does not apply
- Every core feature, mapped
- Source

---

## The ten dimensions, and which reach short form

StoryScope measured 304 features across ten discourse dimensions. The eight habits below are the editing-facing slice of that space. This table is the whole space, so you can see what was measured, which direction the model leans, and which dimensions survive the jump from a 5,000-word story to an email. Style is listed for completeness only: it is Layer 1's territory, governed by `banned-list.md`.

| Dimension | Which way AI leans | Reaches short form? |
|---|---|---|
| Plot | Ties everything to one theme; no subplots, or none that echo the theme; resolves through the protagonist's own choice; frames the protagonist as morally clear | Yes: habits 2, 3, signal 5 |
| Events | Tighter single causal chain; resolution through internal understanding or acceptance | Yes: habits 2, 3 |
| Agents (character) | Emotion shown through the body, not named; characters introduced by external description | Yes: habits 4, 5 |
| Setting | Grounds the opening in a place; dense sensory detail, especially smell; setting mirrors the inner state; more nature and weather | Yes: habits 4, 5 |
| Situatedness | States and moralises the theme; the narrator comments on it; vague allusions over named works; rarely breaks the fourth wall | Yes: habits 1, 6, signal 1 |
| Perspective | Dialogue argues the theme; goes deeper into inner life; less dialogue relative to narration; rarely addresses the reader | Yes: habits 1, 4, signals 1, 3 |
| Revelation | Builds more investment before the stakes arrive; surprises force less rereading of what came before; few time jumps used to stage a reveal | Partly: habit 7, signal 2 |
| Temporal structure | Single-track and linear; fewer flashbacks, flash-forwards and jumps | Partly: signal 2 (a delayed reveal rarely fits an email) |
| Social networks | No core feature; only quirks of single models (GPT's gossip, Gemini's widening social circle) | Rarely: fiction-specific |
| Style | (surface: word choice, syntax, rhythm) | Layer 1, not here |

Six dimensions carry straight into short-form prose. Two carry partly. Social networks has no core feature at all, and style belongs to Layer 1. When a diagnosis reaches for a tell, it is almost always pulling from the top six rows. The full feature list, with every value, is in "Every core feature, mapped" at the end of this file.

---

## Applying by length: the triage table

The corpus is fiction averaging 4,753 words. A twelve-word chat message has no room for a subplot, a flashback, or a delayed revelation, so most of what follows is not evaluable there. Applying an unevaluable rule produces invention, which is worse than the tell.

Check the length band before anything else.

| Band | What applies | Additions allowed |
|---|---|---|
| Under 40 words (chat, DM, subject line, push, button) | Three checks only: no scaffolding (greeting, sign-off, paragraph architecture), one concrete specific, no stated takeaway | None |
| 40 to 200 words (most emails, Slack posts, short social) | Habits 1, 4, 5, 6, 7, 8. Skip 2 and 3: there is no room for a second thread and no decision large enough to leave open | One |
| 200 to 800 words (client update, long post, blog intro, page copy) | All eight habits | Two |
| Over 800 words (report, essay, deck narrative, sequence copy) | All eight habits plus time jumps and genuine thread structure | Three |

One rule applies at every band, including under 40 words: batch convergence. It measures difference between pieces rather than structure inside one, so it works on a set of five-word messages exactly as well as on a set of essays. For most short-form writing it is the only rule with real purchase.

---

## Eight habits to cut

### 1. The stated takeaway

Finding: AI narrators explain the story's theme 77% of the time, humans 52%. AI scores higher on explicitness and moralising across the board (3.94 vs 3.28 on a 1 to 5 scale). The same reflex shows up in dialogue: AI dialogue serves philosophical debate 59% of the time versus 34%, characters arguing the theme aloud so the reader cannot miss it. The paper's word for the pattern is over-determination: the model spells the meaning out rather than trusting the reader to infer it.

In short form: the last sentence tells the reader what the previous paragraphs meant. "Which is really what good onboarding is about." "It was a reminder that the small details matter." "The lesson here is to test early." The dialogue version: a quote inserted only to state the lesson. "As my mentor always said, 'ship early and listen.'"

Rule: delete the sentence that explains the point. End on the last concrete thing. Cut any quote that exists only to voice the moral. If the point does not survive without the explanation, the concrete things are too weak, and that is the actual fix.

### 2. The single clean track

Finding: AI produces tighter causal chains (4.20 vs 3.92) and no subplots 79% of the time versus 57% for humans. When humans do run a second thread, it usually echoes the main theme from another angle: thematically parallel subplots appear in 42% of human stories against 21% of AI stories. Independent, unrelated subplots are not among the features that separate the two.

In short form: context, problem, solution, ask, in that order, every loose end tied. Real emails carry a second thread: a half-answered question from last week, a related problem the writer is still chasing, a thing the writer forgot until the third paragraph.

Rule: allow one second thread that bears on the main point from a different angle. A related open item, a parallel case, a leftover from the same project. One. A random tangent is not the fix: the human pattern is the thread that rhymes with the main line, not the one that ignores it. This is not permission to ramble.

### 3. The tidy resolution

Finding: AI resolves through the protagonist's own choices 69% of the time versus 46% for humans, and through internal understanding or acceptance 47% versus 27%.

In short form: the writer always ends in control. "So I've decided to move the launch to March." "I've realised the problem was scope all along." Human writers end with the thing still open, or resolved by something outside their control, or not resolved.

Rule: if the situation is genuinely unresolved, say so and stop. Do not manufacture closure. External causes are allowed to be the answer.

### 4. The body and senses report

Finding: AI conveys emotion through physical sensation and bodily metaphor 81% of the time versus 38% for humans. Humans name the emotion outright 29% of the time versus 8% for AI. The paper groups this with a wider pattern it calls sensory and embodied performativity: smell among the dominant senses in 82% of AI stories against 57% of human ones, denser sensory description overall, more nature and weather, setting used as a mirror of the inner state, and narration that goes deeper into characters' inner mental life (3.93 vs 3.67).

In short form: "my stomach dropped when I opened the dashboard," "the room went quiet," "something tightened in my chest." Humans write "I was annoyed." The senses version: "the office still smelled of coffee from the morning stand-up," "the light was fading over the harbour as we wrapped the call." The inner monologue version: "I found myself sitting with that question for a while," "part of me wondered whether we had moved too fast."

Rule: name the feeling in plain words. Cut the physical translation unless the physical thing actually happened and matters. Cut smell, light, weather, and season unless they are the subject or they changed what happened. Report the decision, not the thinking that led to it.

### 5. The atmospheric opener

Finding: AI grounds the opening in a physical place more clearly (2.33 vs 2.12 on the paper's ordinal scale), renders space in finer detail, and uses setting as a mirror of inner state more heavily (4.07 vs 3.58). It introduces characters through external description 52% of the time versus 30%. One of the human fingerprints: human writers introduce characters through what they say.

In short form: "It was 7am and the office was still dark." "Sitting here after three weeks of calls, I keep coming back to one thing." The scene exists to set a mood before the content arrives.

Rule: open on the content. The ask, the fact, the number, the disagreement. If a scene earns its place, it is because something happened in it.

### 6. The vague allusion

Finding: AI keeps references non-specific 72% of the time versus 50%. Humans name a real text, brand, place, or person at nearly double the rate (47% vs 24%) and mix explicit and implicit references far more evenly (37% vs 16%).

In short form: "industry research suggests," "a lot of teams are seeing this," "there's a well-known principle about." No names, no numbers, no dates, no sources.

Rule: every paragraph that makes a claim names something real. A company, a tool, a date, a figure, a person, a specific past conversation. If nothing can be named, the claim is not ready.

### 7. The front-loaded context

Finding: AI builds more investment before the stakes arrive (pre-threat character investment, 2.99 vs 2.76). That is a core feature, shared across all five models. Front-loading the context that other sources leave until later is also a fingerprint of one model, DeepSeek, and over-explanation is general to AI.

In short form: paragraph one re-explains what the recipient already knows. "As you know, we've been running Google Ads for the Q3 campaign since June, with the goal of..." Recipients hate this and humans rarely do it.

Rule: assume shared history. Reference it, do not reconstruct it. "The Q3 numbers" is enough for someone who has been reading the Q3 numbers.

### 8. The epilogue

Finding: Claude specifically favours epilogues and quiet, careful endings, with the flattest event escalation of the five models and the most uniform narrative voice. Gemini, separately, produces the tidiest endings and extended wind-downs. The extended ending is a model habit, not a Claude quirk alone.

In short form: the message ends, then continues for one more paragraph of warm wrap-up. "Happy to jump on a call if any of this is unclear. Either way, great work this quarter." Everything at the same volume, no sentence louder than the rest.

Rule: cut the last paragraph and read again. If nothing is lost, it was the epilogue. And let one sentence be louder than the others.

---

## Six signals to restore, and the budget that limits them

These are things human writers do that models under-produce. Every one of them is an addition, and additions are where this layer does damage. A cut that goes too far leaves a flat draft. An addition that goes too far leaves a lie.

Three constraints govern all six. They are not advice.

**The addition budget.** Under 40 words: zero additions. Under 200: one. Under 800: two. Above 800: three. Count them. A draft carrying four is not more human, it is performing.

**The source test.** For every addition, point at where it came from: a line in the draft, a message in the thread, a number in the data, a doubt the writer actually expressed. If you cannot point at it, you invented it, and it comes out. This is the operational form of "never fake the mess." Advice does not survive a deadline; a test does.

**The register gate.** Signals 4 and 5 do not apply everywhere. Each says where below.

When the register bars a restore, that is not a reason to skip the matching cut. Habit 4 comes out of a client email even though signal 4 cannot go in. The fix is deletion, not substitution: report what happened and stop.

### 1. Direct address and asides

Finding: humans break the fourth wall 67% versus 39% and address the reader directly 28% versus 7%. Read the second number the other way round as well: at least seven in ten human stories never address the reader. Not addressing the reader even shows up as one of the human fingerprints. The signal is range, not a quota.

Restore: a parenthetical aside, a rhetorical turn to the reader, an acknowledgement that someone is reading. "(You already know how that went.)" "Skip this part if you were on the call." Once, where it fits. A set where every piece winks at the reader has a new tell.

### 2. Time jumps and shared history

Finding: humans score higher on chronological discontinuity (2.40 vs 2.12), anachrony (2.58 vs 2.31), and nonlinear framing for delayed disclosure (1.96 vs 1.68). Their surprises also force more rereading of what came before (recontextualization after surprise, 3.28 vs 2.95), and back-loaded revelation is one of the human fingerprints.

Restore: reach backward or forward without smoothing the transition. "Anyway. Back in June we tried the opposite and it failed for a different reason." Over 800 words, a late fact that changes how the reader sees an earlier one is the strongest version, if the fact is real. Under 800 words in business writing, lead with the point anyway: a delayed reveal in an email is a withheld answer.

### 3. Named specifics and other voices

The counterpart to habit 6. Names, numbers, dates, prices, tools, places.

Finding for the second half: human stories carry more dialogue relative to narration (2.95 vs 2.70), and the AI pattern is one voice narrating everything. Claude has the most uniform voice of the five models.

Restore: when a real person said the thing, let them say it. The client's actual sentence from the thread, the line from the support ticket, the objection from the call, quoted, attributed, short. The source test applies with full force here. A quote nobody said is a fabrication, not a signal.

### 4. Plain emotion labels

The counterpart to habit 4. "I'm frustrated." "This one worries me." "I don't love it."

Calibration: labels are the dominant mode in 29% of human stories, not in all of them. Even humans use the body 38% of the time; the rest is behavioural cues or deliberate ambiguity. The fix for habit 4 is to remove the body report, not to label every feeling in the piece.

Register gate: personal essays, first-person social posts, internal team messages, founder updates, and anything the writer signs alone. Not client deliverables, proposals, reporting, or marketing copy. In paid work the correct emotional register is usually none, and a named feeling reads as a bid for sympathy from someone who is paying for a result.

In a gated register, habit 4 is still cut. "My stomach dropped when the numbers came in" becomes "the numbers came in at $71," not "the numbers worried me."

### 5. Admitted ambivalence

Finding: humans present morally ambivalent protagonists 59% of the time versus 38%. When they run a second thread, it tends to look at the main theme from another side (42% vs 21%).

Restore: state the case against your own recommendation, or admit the self-interested reason.

Two hard constraints, both learned from client work rather than from the corpus.

**Position.** The concession comes after the recommendation, in the same paragraph, never before it and never instead of it. "Do X. The case against is Y." Never "I'm not sure, but maybe X." The first is a professional showing their work. The second is a professional asking the client to decide for them.

**Exclusivity.** In any piece a client is paying for, choose one: an open item (habit 2) or a stated doubt about your own recommendation (this one). Not both. Each on its own reads as candour. Together they read as someone who has lost control of the account, and the reader is right to read it that way.

Register gate: applies where the writer owns the recommendation. Does not apply where the deliverable is the decision itself, such as a formal proposal, a scope document, or a legal position.

### 6. Variance in shape

Finding: human stories occupy a rarer, more dispersed region of the feature space (mean rarity percentile 0.71 vs 0.49). For the same prompt, the human story was the rarest of the six versions 57.8% of the time, against 16.7% by chance. The five models cluster together; the human sits outside the cluster. The paper uses rarity in this space as its working proxy for originality.

Two cautions from the same data. The distributions overlap substantially, and the rarest 1% of all stories is almost evenly split, 42 human and 41 AI. Rarity is a property of a whole combination of choices, not of one odd choice. A single strange move does not make a piece rare; it makes it strange.

Restore: do not write every piece to the same template. See "Batch convergence" below.

---

## The Claude-specific fingerprint

The study attributed authorship six ways at 68.4% macro-F1 using discourse features alone, and Claude was the most distinctive of the five models: 77.1% per-class F1 from discourse alone (89.3% with style), second only to the human source, and the most separated model in the paper's projection of the feature space. It carries 26 fingerprint features, more than any other model (GPT and Gemini 11, DeepSeek 7, Kimi 3; the human source 32). Its markers, in the paper's ranking:

- Strength of event escalation: event intensity escalates less than in any other source. Nothing builds. Everything sits at one level. Claude's top fingerprint by uniqueness.
- Event-type diversity: its second fingerprint feature. The appendix table lists it without stating the direction, so this file does not claim one. Read it as: check the range of moves, because this is where Claude differs.
- Ending temporal scope: epilogues and flash-forwards at the end. The paper's phrase: Claude favours quiet endings over "avalanche" endings.
- No dreams or visions as temporal distortion. It stays literal and in sequence.
- Setting mood: uncanny or haunted. A faint eeriness in the atmosphere.
- The most uniform narrative voice of the five. No register shifts.
- A reverent, continuist stance toward convention: honouring the expected form rather than bending it (62% of Claude stories versus 39% to 56% across other sources).
- Twenty-one more, among them event density, conflict modality, relationship trajectory, heteroglossia (how many distinct voices a text carries), and closure.

Claude also produces the fewest stories in the rarest tails of the feature space: 33 of its 1,377 test stories in the rarest 5%, against 180 human stories, and 66 in the rarest 10%, the lowest count of any source. Careful and consistent, which is the problem.

If the draft came from Claude, check those first. In short form they read as: flat emphasis with nothing rising above the rest, a narrow range of moves repeated, one tone throughout, the expected structure executed cleanly, a hushed or faintly eerie note where none is needed ("there is something quietly strange about a dashboard at midnight"), and one calm paragraph too many at the end.

For reference, the other fingerprints: GPT leans on social framing, gossip and rumour as mechanism (64% vs 44% to 55%), distant retrospective framing, and partial or ambiguous reconciliations, and it subverts reader expectations more than other models (41% vs 27% to 36%). Gemini produces the tidiest endings, extended wrap-ups, and bleak settings (88% tagged bleak and oppressive). DeepSeek front-loads context. Kimi has the fewest fingerprints and sits at the generic centre of the AI distribution. Gemini, DeepSeek, and Kimi are the models most often confused with each other; the paper calls them triplets.

---

## Why one fix is not enough

The paper ran two ablations over its nine non-style dimensions. Trained on a single dimension, no classifier came close to the full model: the best, agents, reached 80.2% against 93.2%. Trained on everything except one dimension, no classifier lost much: the worst removal, agents again, cost 1.2 points. The authors' reading: the signal is redundant across correlated dimensions, because linear plots, tight causal structure, explicit themes, and thin character structure tend to arrive together.

For editing, that means two things.

1. A draft that trips one habit often trips several. When the diagnosis finds a stated takeaway, look for the epilogue, the tidy resolution, and the vague allusion before you call it done. In the corpus they came together.
2. Fixing one habit does not move the draft out of the cluster. A new opener on an otherwise single-track, fully resolved, moralising draft is still the same draft. Fix what the diagnosis found across the dimensions, not the first thing it found.

This does not overrule "apply what the diagnosis found, not the whole list" in the next sections. It sharpens it: diagnose across all six short-form dimensions, then fix only what is there.

---

## Batch convergence

Finding: the five models cluster tightly in discourse space while human writers scatter. The mean distance between the human centre and an AI centre is 1.6 times the mean distance between two AI centres, and even the closest human and AI pair sits farther apart than the most distant pair of models. All six of the most confused pairs in attribution are model against model. Human stories are also more spread out around their own centre (33.2 vs 27.4). Applied to a sequence, this means every email in a five-email flow will arrive with the same architecture: same opener type, same paragraph count, same resolution style, same closing move.

Rule: when editing more than one piece at a time, diagnose the set, not just each piece. If all five open the same way, change three of them. Vary length by a real margin, not by ten words. Let one piece be blunt and one be long.

This is the single highest-value rule in this file for anyone shipping sequences: nurture flows, participant comms, weekly client updates.

---

## When v2 becomes the tell

The corpus finding behind batch convergence cuts both ways. Five models writing to one brief cluster tightly. So does one editor applying one checklist to fifty drafts.

If every piece that leaves this skill opens with a metric, "opens with a metric" is the new "We're excited to share." The fingerprint moves; it does not disappear. Optimising against a known feature space is a treadmill, and the honest position is that this layer buys durability over the surface rules, not permanence.

Three defences.

**Rotate the opener.** Habit 5 says do not open on mood. It does not say open on a number. The menu: the number, the ask, the disagreement, the correction, the blunt fact, the question, the thing that broke. Across any set, use at least three of them.

**Apply what the diagnosis found, not the whole list.** The checklist is a scan, not a schedule. A draft that only trips habits 1 and 6 gets two fixes. Running all eight because all eight exist is how a ruleset becomes a register.

**Watch for these, which this layer produces:**

- Every piece opens with a metric.
- Every piece closes with a date-stamped ask.
- The concession paragraph appears in every recommendation, always one sentence, always in the same slot.
- Chat fragments imposed on a writer who does not write in fragments.
- The loose end that is always present and always exactly one paragraph.
- Uniform bluntness, applied where the relationship did not earn it.
- Every piece winks at the reader once, in a parenthesis.
- Every piece quotes someone, whether or not the quote does work.

Any of these appearing across a set means the editor has become the model.

---

## Quick scan checklist

Ten questions. Any yes in 1 to 5, or any no in 6 to 10, needs a fix.

1. Does the last sentence explain what the piece meant?
2. Does everything in it serve one clean line?
3. Does it end with the writer in control of an unresolved situation?
4. Is any emotion expressed as a physical sensation instead of named, or dressed in smell, light, weather, or inner monologue it does not need?
5. Does it open on mood, scene, or restated context instead of content?
6. Is there at least one real name, number, or date?
7. Is there at least one moment that acknowledges the reader?
8. Is there at least one thing left open, uncertain, or conceded?
9. Does it assume shared history rather than rebuilding it?
10. If part of a set: does it differ structurally from its neighbours?

Then three budget checks before shipping:

- Is the piece inside its addition budget for its length band?
- Can every addition be traced to something real in the draft, the thread, or the data?
- Does the piece carry both an open item and a stated doubt? If it is client-facing, cut one.

---

## Where this layer does not apply

Layer 2 is about voice under conditions of choice. Several registers remove that choice, and the habits above stop being tells and start being requirements.

- Simplified Technical English, procedures, safety and operating instructions. Explicitness, one idea per sentence, and single-track logic are the specification. Do not add asides, time jumps, or ambivalence.
- Legal, compliance, GDPR, privacy, and contractual text. Closure and completeness are the point. Loose ends are liabilities.
- Regulatory or tax correspondence. State the case, cite the reference, close it.
- Technical documentation and API references. Front-loaded context is a feature.
- Structured reporting where a house template is mandated by the client.

Layer 1, the surface rules, still applies to all of these. Layer 2 does not, with one exception below.

One narrow exception, for technical documentation, procedures and STE only: three cuts still apply, because each removes a sentence that carries no instruction and no fact. The closing sentence that explains why the content matters (habit 1), the reference to "best practices" or "the documentation" with no name (habit 6), and the cheerful paragraph after the result (habit 8). No restores, ever, in these registers. The `technical-writing-ste` skill applies these cuts in technical text and names the basis for each one.

When a draft sits in one of these registers, say so in the Notes block and apply Layer 1, plus the three cuts above where the register is technical.

---

## Every core feature, mapped

The paper reports 30 core features. Its appendix tables list 33 rows: 20 that lean AI and 13 that lean human. Every row is here, with the paper's human and AI values, so you can see what each rule stands on and what this skill leaves out on purpose. Values marked % are prevalence; the others are means on the paper's 1 to 5 or ordinal scales. All are measurements on fiction.

| Theme (paper's grouping) | Feature | Human | AI | Where it lives in this skill |
|---|---|---|---|---|
| Thematic over-determination | Thematic explicitness and moralising | 3.28 | 3.94 | Habit 1 |
| | Moral or philosophical weighting | 3.26 | 3.68 | Habit 1 |
| | Thematic unity | 4.41 | 4.74 | Habit 2 |
| | Narrator comments on the theme | 52% | 77% | Habit 1 |
| | Dialogue as philosophical debate | 34% | 59% | Habit 1 (the quote that voices the moral) |
| | References as implicit echoes | 50% | 72% | Habit 6 |
| Sensory and embodied performativity | Emotion through the body | 38% | 81% | Habit 4 |
| | Setting as psychological mirror | 3.58 | 4.07 | Habits 4, 5 |
| | Environmental and ecological emphasis | 2.83 | 3.21 | Habit 4 (weather, season, nature as garnish) |
| | Smell among the dominant senses | 57% | 82% | Habit 4 |
| | Sensory density | 3.66 | 3.93 | Habit 4 |
| | Depth of interior access | 3.67 | 3.93 | Habit 4 (the inner monologue) |
| Structural streamlining | Continuity of the main causal chain | 3.92 | 4.20 | Habit 2 |
| | Spatial granularity | 2.27 | 2.53 | Habit 5 |
| | Resolution by the protagonist's choice | 46% | 69% | Habit 3 |
| | Character introduced by external description | 30% | 52% | Habit 5 |
| | No subplots | 57% | 79% | Habit 2 |
| | Resolution by internal understanding | 27% | 47% | Habit 3 |
| | Opening spatial grounding | 2.12 | 2.33 | Habit 5 |
| | Investment built before the stakes | 2.76 | 2.99 | Habit 7 |
| Intertextual richness (human) | Explicit named references | 47% | 24% | Habit 6, signal 3 |
| | Balanced mix of explicit and implicit references | 37% | 16% | Habit 6, signal 3 |
| Reader engagement (human) | Fourth-wall permeability | 0.67 | 0.39 | Signal 1 |
| | Direct reader address | 0.28 | 0.07 | Signal 1 |
| Temporal complexity (human) | Rereading forced by a surprise | 3.28 | 2.95 | Signal 2 (over 800 words) |
| | Chronological discontinuity | 2.40 | 2.12 | Signal 2 |
| | Nonlinear framing to delay a disclosure | 1.96 | 1.68 | Signal 2 (long form only) |
| | Anachrony (flashbacks, flash-forwards) | 2.58 | 2.31 | Signal 2 |
| Narrative diversity (human) | Variety of locations | 1.34 | 1.08 | Not used: fiction-specific |
| | Dialogue relative to narration | 2.95 | 2.70 | Signal 3 (other voices) |
| | Subplots that echo the theme | 42% | 21% | Habit 2, signal 5 |
| | Morally ambivalent protagonist | 59% | 38% | Signal 5 |
| | Emotion named with a plain label | 29% | 8% | Signal 4 |

The two reader-engagement rows are ordinal means in the table; the paper's body text reports the same findings as 67% vs 39% and 28% vs 7%, which is how signal 1 quotes them.

Thirty-two of the thirty-three rows reach a rule. Location variety is the one left out: a client email has one location, and adding places to a short piece is invention.

---

## Source

The findings in this file come from:

Jenna Russell, Rishanth Rajendhran, Chau Minh Pham, Mohit Iyyer, and John Wieting. "StoryScope: Investigating idiosyncrasies in AI fiction." Published as a conference paper at COLM 2026. University of Maryland and Google DeepMind. arXiv:2604.03136v6 (10 August 2026). Code and data: https://github.com/jenna-russell/storyscope

The five models studied: Claude Sonnet 4.6, GPT-5.4, Gemini 3 Flash, DeepSeek V3.2, and Kimi K2.5, each writing to the same 10,272 prompts that were reverse-engineered from published human stories (Books3 anthologies), so every prompt has one human story and five model stories. The per-model fingerprints above are specific to these versions and will drift as the models change.

They measured the difference. This file only translates it into edits. Any error in the translation is this skill's, not theirs.
