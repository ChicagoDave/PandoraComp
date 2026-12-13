# Adversarial Assessment — Rules Draft 1

**Reviewed**: the doc "GenAI IF competition rules" at revision 16 (R1–R5, ten entry types), on 2026-12-13.
**Reviewer**: Claude, in the same session that drafted the doc. This is not an independent read; the owner chose an inline review over a separate reviewer.

## Role

Three hostile readers at once:

- **An entrant** who wants a mostly model-made game accepted and will comply with the letter of every rule.
- **An organizer** who must decide a disputed entry using only the text.
- **A critic** from the IF community who expects the rules to be cover for "anything goes."

## Verdict

The draft does not survive. Five findings are blocking: the rule cannot be complied with or cannot be enforced as written. Six more are serious, and three are minor. None of the five rules needs to be withdrawn; each needs a boundary or a mechanism it does not yet have.

## What holds up

- R1's definition of vision as design, not typing, is clear and gives every later rule something to refer to.
- R3 is the tightest rule in the draft: it names what the model may do and what it may not.
- R4's fixed endpoint is a real constraint on a model-directed game and separates it from an open-ended chat.
- R5 is a bright line an author can follow without asking anyone.

## Blocking findings

### B1. R1 can be passed with a model-made design

**Scenario.** An entrant asks a model for a complete game design, pastes the result into a document called "my brief", has a model write the prose from it, and declares "human-designed, model-written."

**Why the text fails.** R5 makes the entrant ship the prompt that produced the prose, which is the brief. Nothing makes them disclose what produced the brief. Design is the one layer R1 protects and the one layer no rule asks anyone to account for.

**Recommended fix.** State that the design originates with the author, and extend R5's prompt condition to any design material a model produced.

**Partly ruled 2026-12-13.** R1 now states that the design must originate with the author. Still open: how an entrant's claim of origination is checked, which is finding B5.

### B2. R1 does not say whether choosing counts as vision

**Scenario.** In the collaborator type a model proposes ten plots, twenty puzzles and a cast. The author picks from each list. Every decision was the author's, as the type's table row requires.

**Why the text fails.** "The author chooses" describes curation. R1 says "more human vision than GenAI vision" and never says whether vision means originating the design or selecting it. The collaborator type has no ceiling, so it admits the entry R1 exists to exclude.

**Recommended fix.** Rule on origination versus selection, then give the collaborator type a limit that follows from the answer.

**Ruled 2026-12-13.** The design must originate with the author, and a model contributes nothing to the original story. The collaborator type is removed; nine types remain.

### B3. R1 and R4 contradict each other during play

**Scenario.** A model-directed entry fixes only the ending. During play the model invents the characters, the obstacles and how they are overcome, differently each time.

**Why the text fails.** R1 lists world, characters and puzzles as vision. R4 lets a directing model "change things" with one limit, reaching the endpoint. The entry satisfies R4 and, by R1's own list, is mostly model vision — and no two judges see the same evidence.

**Recommended fix.** Bound what a directing model may change: it may add incidental detail, but may not replace or remove the actors, puzzles and goals the author defined.

**Partly ruled 2026-12-13.** A model may add text only within the story, aligned with it, and contributes nothing to the original story. Still open: whether a character or puzzle solution invented during play is aligned text or a change to the original story.

### B4. R2 cannot be complied with

**Scenario.** An entry has model-written prose, an LLM parser, a model help system and a generated cover. Another entry is entirely human-made except for a generated cover. A third uses no model at all.

**Why the text fails.** R2 asks for the type that describes the entry. The first entry is four types. The second and third are none: no type covers generated art, and no type covers a game without a model. The doc says "ten types of entry are acceptable", which a hostile reader takes as exhaustive, making the second and third entries ineligible.

**Recommended fix.** Have authors declare who did each layer, keep the named types as common presets, and say outright whether a game with no model involvement may enter.

**Partly ruled 2026-12-13.** The author declares every type that applies, so an entry is no longer forced into one type. A game with no model involvement may not enter (R8). Still open: no type covers an entry whose only model use is generated art or music, and R8 makes the least qualifying involvement an eligibility question (see M1).

### B5. Nothing says who decides, on what evidence, or what happens

**Scenario.** A judge posts that an entry's prose "reads like AI" and its author declared it human-written. Or the reverse: an undeclared model-written entry wins.

**Why the text fails.** No rule names who rules on a dispute, what counts as proof, or the consequence of a false declaration. Detection tools are unreliable, so without a stated standard the competition is decided by accusation, and human authors get accused.

**Recommended fix.** Make the declaration an attestation, name the organizers as the deciders, state the remedy (correction, relabeling or disqualification), and state that detector output alone is not evidence.

**Partly ruled 2026-12-13.** R7: the organizers decide, and an entry that breaks a rule is disqualified. Still open: what evidence the organizers rely on and whether detector output counts, whether an author may correct a breach first, and a breach found after judging closes.

## Serious findings

### S1. The strictest limit falls on the lightest use

LLM-parsed entries may show no model text at all (R3). Narrator-only, character and help-system entries may show unlimited model text, with no rule. An entrant blocked by R3 simply declares "narrator only." These three types are the "anything goes" the competition set out to avoid. **Fix:** one rule for all model text shown during play — at minimum that it may not contradict or extend the game's state.

**Partly ruled 2026-12-13.** R1 now limits any model text to text within the story that is aligned with it, which gives narrator and character entries a limit. Still open: what "aligned" requires and who judges it, and whether a help system's text counts as within the story.

### S2. R5 makes authors ship their spoilers

The prompt for model-written prose is the author's brief, which contains every puzzle solution and the ending. For a model-directed entry the prompt is the whole structure. R5 puts both "in the game's contents", where players and judges can read them before playing. **Fix:** say where prompts go — a separate file, organizers only, or released when judging closes.

**Ruled 2026-12-13.** The author may lock the prompts or include them openly. For locked prompts the key goes only to the competition organizers, or to a judge who asks for it. Judging is open to the public (R10), so anyone who judges may ask for the key; the lock guards against accidental spoilers and does not keep prompts secret.

### S3. R5 polices the words in a prompt, not what the prompt does

Three ways to copy a creator with a clean prompt: describe the work without the name ("fragmented cubist anti-war mural, 1937"); use a model tuned on one artist with the prompt "a portrait"; upload the artist's image as a reference. **Fix:** either extend the ban to reference material and style-tuned models, or state that R5 is deliberately a bright line on naming and accept the gap.

### S4. During play, the player writes part of the prompt

In a narrator, character or directed entry, the player's input goes to the model. A player types "describe this like Hemingway." The prompt now directs copying a creator, and the author never wrote it. The same route lets a player push a model into offensive output or straight to the ending. **Fix:** say whether the author must guard against this, and who answers for it.

**Partly ruled 2026-12-13.** R6 requires the author to build guardrails so the player cannot escape the story and use the game as an open chatbot. Still open: the standard the guardrails must meet, the consequence when they are broken, and an in-story request for a named creator's style.

### S5. R4's terms are undefined and it reaches further than intended

"Clear lines of play" has no meaning in the text. "Reaches a set endpoint" applies to every entry, including human-made ones, so it excludes endless, looping and sandbox works that IF competitions routinely accept. For a model-directed entry no walkthrough can show the endpoint is reachable. **Fix:** define the terms, decide whether R4 is meant for all entries or only those with a model during play, and say how reachability is shown.

**Partly ruled 2026-12-13.** "Clear lines of play" means the author supplies enough design material — plot, theme, goals, actors, scenery — for a model to function well repeatedly. Still open: how that is checked, how it applies where no model works from the design during play, and whether R4 excludes endless or looping works.

### S6. An entry can obey every rule and be unplayable

A hosted model's key runs out in week two of judging, or the model is retired after the competition. Nothing requires an entry to stay playable through judging or to be archivable. **Fix:** an availability rule for the judging period, and a stated position on archiving.

**Partly ruled 2026-12-13.** R9: the author provides and pays for the model, or hosts freely available weights. A model that stops answering during judging is treated as a bug, and the organizers work with the author to decide whether the entry stays eligible. Still open: archiving.

## Minor findings

- **M1. No threshold for "use."** Spellcheck, code autocomplete and model testing change nothing the player sees. Without a floor, every author is unsure what to declare, and "model-tested" marks an entry without informing anyone. Procedural text generation, long established in IF, is neither included nor excluded by the doc's definition of a model. **Partly ruled 2026-12-13:** R8 requires a model to be involved in the game itself or in coding it, and a generated cover alone does not qualify. Testing counts as coding, so model testing alone qualifies. Generated art or music alone does not qualify, inside the game or as a cover.
- **M2. A parser can play the game for the player.** R3 allows mapping input onto existing actions. "Solve the puzzle" maps onto the correct sequence of existing actions.
- **M3. Pastiche by hand is allowed, pastiche by prompt is not.** R5 bans prompting for a creator's style, and nothing stops an author writing the same pastiche themselves. That may be intended; the rules should say so, since IF has a long tradition of homage.

## Root cause and recommendation

The doc states five rules and no purpose. Each rule protects something different — human creative control (R1), transparency (R2, R5), creator protection (R5), a playable shaped work (R3, R4) — and where a case falls between rules there is no principle to resolve it. Most findings above are that gap showing through.

1. Write the competition's purpose as two or three principles before fixing individual rules. Several fixes then follow instead of being invented.
2. Rule on B2 first. Whether vision is origination or selection decides B1, B3 and the collaborator type.
3. Then B4, per-layer declaration, which also removes the need for the testing-only type questioned in M1.
4. Then B5 and S1, the two places where the text is silent rather than unclear.
