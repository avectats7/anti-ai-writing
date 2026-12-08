# Changelog

All notable changes to the `anti-ai-writing` skill.

## [2.3.0]: 2026-12-08

A full reread of the final StoryScope paper (COLM 2026, arXiv:2604.03136v6, appendix included) against every rule in Layer 2. Corrections first, then additions.

### Fixed
- The surface-edit result. The skill said detection "stayed at" or "went to" 93.9% after the surface edit, and the README said scrubbing the surface "did not lower it." The paper reports 95.5% before and 93.9% after, on 278 Gemini stories: a drop of 1.6 points. All three places now say that.
- The corpus description. "One human author" was wrong: each of the 10,272 prompts was reverse-engineered from a different published human story.
- Habit 2. The old rule allowed "one thing that does not serve the main line." The paper's human pattern is the opposite of a random tangent: second threads that echo the main theme (42% vs 21%). The rule now asks for a second thread that bears on the point from another angle.
- The Claude fingerprint. "Low event-type diversity" claimed a direction the paper does not state. It now names the feature without a direction.
- Citations now read "COLM 2026" instead of "preprint."
- Signal 5 described the 42% vs 21% finding as integrating "competing threads rather than aligning everything to one point." That feature is second threads that echo the main theme. The wording now says so.
- The 40 to 200 word band left habit 4 out without saying why. A short email can carry "my stomach dropped." Habit 4 is now in that band, in both `SKILL.md` and `discourse-tells.md`.
- Two discourse examples broke the source test. Example 32 invented an open problem ("pricing table breaks on mobile") and example 34 invented a feeling and a weekday. Both are rewritten from what the draft said, and the discourse pairs now open with a note on where the extra facts in the other After versions come from.
- The chat playbook in `discourse-rewrites.md` added an invented problem to a 27 word message, where the budget is zero additions. Rewritten.
- The register playbooks for client email, client report and landing page now include habit 4, and the landing page playbook includes habit 8, in line with the habit 4 band fix and with `copy-that-sells`.

### Added
- Habit 4 is now "the body and senses report." It covers the paper's whole sensory and embodied group: smell (82% vs 57%), sensory density, nature and weather, setting as mirror, and depth of interior access, with rewrite pairs in `discourse-rewrites.md`.
- Habit 7 now stands on the core feature (investment built before the stakes, shared by all five models), not only on DeepSeek's fingerprint.
- Signal 3 now includes other voices: quote the real person, attributed, under the source test.
- Calibration notes on signals 1 and 4: most human stories never address the reader, and plain labels are the dominant mode in only 29% of them. Range, not a quota.
- Signal 6 now carries the prompt-level rarity result and the caution that rarity belongs to a combination of choices, not one odd move.
- The Claude fingerprint now lists the uncanny mood, the 26 fingerprint count, its separability, and its rare-tail counts.
- "Why one fix is not enough": the dimension ablations. No dimension is sufficient and none is necessary, so the habits travel together.
- "Every core feature, mapped": all 33 core feature rows with human and AI values and the rule each one feeds.
- Two new self-made tells to watch across a set: a reader aside in every piece, and a quote in every piece.
- `anti-ai-writing.md` (the root ruleset) gains a short section on banned structures, pointing to the full discourse rules.
- A narrow exception to the register gate: in technical documentation, procedures and STE, three cuts still apply (the stated takeaway, the unnamed reference, the cheerful paragraph after the result). No restores. This matches the `technical-writing-ste` skill.

### Changed
- The ten-dimension table now matches the paper's dimension labels for each core feature.
- Removed connector dashes from the README, the root ruleset, and the dimension table, and compound hyphens from the new section of the root ruleset, which bans them.

## [2.2.0]: 2026-10-31

### Changed
- Rewrote the instruction text of `SKILL.md`, `references/strict-review.md`, `docs/install.md` and the README install and workflow sections in Simplified Technical English: active voice, one instruction for each sentence, no contractions, conditions first. The rules, thresholds, examples and banned lists did not change.
- Shortened the `SKILL.md` description to fit under the 1024-character limit.
- The README workflow now lists the discourse scan and strict review mode.

## [2.1.0]: 2026-08-20

### Added
- `references/discourse-tells.md`: a "ten dimensions" table mapping the full StoryScope feature space (304 features across 10 discourse dimensions) to the skill's editing habits, showing which dimensions reach short-form prose and which are fiction-only. Drawn from the repo's `taxonomy.json`, not the paper alone.

### Changed
- Sharpened habit 1 (the stated takeaway) with the over-determination finding: AI dialogue serves philosophical debate 59% of the time versus 34%. Added a rule to cut quotes that exist only to voice the moral.
- Expanded the Claude fingerprint with three markers from the paper's per-model analysis: low event-type diversity, avoidance of dream sequences, and the preference for a quiet ending over an "avalanche" ending.
- Citation precision: added the arXiv id (2604.03136) and the exact models studied (Claude Sonnet 4.6, GPT-5.4, Gemini 3 Flash, DeepSeek V3.2, Kimi K2.5) across the reference files, README, and SKILL.md.

## [2.0.0]: 2026-08-20

### Added
- **Discourse layer.** The skill now edits on two layers. Layer 1 (sentence level) is the original banned word / phrase / structure pass. Layer 2 (discourse level) catches tells that survive a surface edit: stated takeaways, single-track structure, manufactured closure, emotion rendered as physical sensation, atmospheric openers, vague unnamed references, front-loaded context, and the closing epilogue paragraph.
- `references/discourse-tells.md`: catalogue of the eight discourse-level tells, each with what it is, why it reads as machine-written, and how to spot it. Adapted from Russell et al. 2026, StoryScope.
- `references/discourse-rewrites.md`: how to fix each discourse tell without flattening the writer's voice.
- **Strict review mode.** A judgement mode that audits a draft against both layers and returns a verdict plus a finding list instead of a rewrite. Triggers on "strict review," "audit this," "score this," "does this pass," "review estricto."
- `references/strict-review.md`: the scoring rubric and output format for strict review mode.

### Changed
- `SKILL.md`: rewritten around the two-layer model and strict review mode.
- `references/examples.md`: expanded with discourse-level before/after pairs.

## [1.0.0]: 2026-05-12

### Added
- Initial release. `SKILL.md` workflow (read, scan, rewrite, reread aloud, output with diagnosis).
- `references/banned-list.md`: full Era 1, Era 2, Era 3 banned word lists. Banned phrases (sycophantic openers, summary phrases, hedgers, vague openers, buzzword phrases, contrastive AI patterns). Banned structural patterns (bulleted bold titles, default rule of three, em dashes, en dashes, compound-word hyphens, formulaic transitions). Weak verb substitution table. Spanish AI tells map. Master alphabetical word list.
- `references/rewrites.md`: word-level substitutions, phrase-level rewrites, em dash position fixes, rule-of-three fixes, bulleted-bold-title fixes, formulaic transition fixes, weak verb rewrites, sentence-level rewrites, rhythm restoration strategies.
- `references/examples.md`: 30 before-and-after pairs across tweets, emails, LinkedIn posts, blog intros, marketing copy, About pages, internal communication, Spanish examples, and edge cases (technical writing, legal register, quoted material).
- `dist/anti-ai-writing.skill`: Cowork install bundle.
- Claude Code plugin manifest + single-plugin marketplace manifest.
