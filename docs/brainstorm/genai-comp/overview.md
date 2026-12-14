# GenAI IF Competition (working title)

A new interactive fiction competition, hosted from this repository, that admits GenAI-related entries under an enumerated set of rules — not "anything goes."

## Brainstorm Progress

- [ ] **Problem & Vision** — What problem does this solve? Who has this problem? What does success look like?
- [ ] **Core Concepts** — Key entities, terms, and relationships in the domain
- [ ] **User Activities** — What do users actually do? Workflows, interactions, jobs-to-be-done
- [ ] **Structural Patterns** — How are things organized? Hierarchies, categories, lifecycles, states
- [ ] **Competitive Landscape** — What exists today? Where do they fall short? What's the differentiation?
- [ ] **Tech Stack** — Languages, frameworks, infrastructure, data stores, protocols → `techstack.md`
- [ ] **Architecture** — Layers, boundaries, hosting model, data ownership, integration points → `techstack.md`
- [ ] **Role Assessments** — Evaluate the design from stakeholder perspectives → `{role}-assessment.md` per role
- [ ] **Thought Exercises** — Stress-test with concrete scenarios: "What does this look like for [specific use case]?"
- [ ] **Revenue & Business Model** — How does this make money? Pricing, tiers, monetization strategy
- [ ] **MVP Scope** — What ships first? What's explicitly out of scope? What's the minimal working loop?
- [ ] **Open Questions** — Unresolved decisions, unknowns, things to research

## Role Assessments

- `adversarial-assessment.md` — rules draft 1 read as a hostile entrant, organizer and critic (2026-12-13). Five blocking, six serious and three minor findings; none ruled on yet.

## What is known so far

Stated by the owner on 2026-12-13:

- This repository will be the host of a new IF competition.
- GenAI-related entries are allowed.
- It is not "anything goes" — the owner will enumerate the rules.
- The story is the target. A model's involvement counts when it is in the story or the coding of the game; art and music are enhancements (R8).
- It is a competition for GenAI-involved games only. Games made without GenAI belong in Spring Thing or IFComp, which places this competition beside those two, not in place of them (R8).

Stated by the owner on 2026-12-14:

> eventually the website will be hosted in the repo, though I have no inclination to define that right now

- The competition's website will eventually be hosted in this repository. The owner has chosen not to define it for now.

## Rules

Rules are recorded in the owner's words as stated, then refined below each one.

The reader-facing draft of the rules is the doc "GenAI IF competition rules" (draft 1, 2026-12-13): https://claude.ai/artifact/19aXjUQbWhwd5pD9tLSdLa. This file stays the working record of how each rule was reached.

### R1 — Human vision outweighs GenAI vision

> A game must contain more human vision than GenAI vision.

Settled for R1:

- "Vision" is the design behind the game — world, plot, characters, puzzles, tone — not who typed the prose. An entry whose design is entirely the author's passes R1 even when a model wrote every word the player reads (owner, 2026-12-13).

- The design must originate with the author. Choosing among designs a model proposed is not enough (owner, 2026-12-13, answering finding B2 of the adversarial assessment).
- A model contributes nothing to the original story. It may add text only within the story itself, and that text must be aligned with the story. In the owner's words: "I never said the model can suggest anything of the original story - the model can inject aligned text only within the story itself" (2026-12-13).
- During play in a model-directed entry, R1 holds through R4: the model may change things, but the story must progress to the endpoint the author set (owner, 2026-12-13).

Not yet settled for R1:

- Where the floor is — how thin the author's design can be before the model's vision outweighs it.
- Whether a directing model that invents a character or a puzzle solution during play is adding aligned text or changing the original story.
- What "aligned" requires of text a model writes during play, and who judges it.
- How "more than" is established — the organizers decide under R7; what they rely on is open.
- Whether non-text assets (art, audio, cover) count toward the balance.

### R2 — Authors identify their entry's type

> that would be one type of acceptable game and we'd ask authors to identify their story as such

> the author declares every type that applies

Acceptable entries fall into types, and each author declares every type that applies to their entry. An entry is not limited to one type (owner, 2026-12-13, answering the overlap half of finding B4 of the adversarial assessment).

Not yet settled for R2:

- Whether generated art or music is declared under R2, or is covered by sharing its prompts under R5. Art and music are not entry types: R8 treats them as enhancements to the story.

### R3 — An LLM parser only maps input onto the game's existing actions

> only map input onto the game's existing actions

In an LLM-parsed entry the model translates what the player typed into an action the game already defines. It does not write text the player reads; every response comes from the authored game.

### R4 — Every game has clear lines of play and progresses to a set endpoint

> every game has to have clear lines to play, so I'd allow model-changes, but overall the story has to progress to a set endpoint

Applies to every entry, whatever its type. In a model-directed entry the model may change things during play — it is not confined to staging only what the author's structure defines — but the story as a whole must still progress to an endpoint the author set.

> as we agreed - plot, theme, goals, actors, scenery, etc: the author must provide enough material design for an LLM to repeatedly function well

"Clear lines to play" means the author supplies enough design material — plot, theme, goals, actors, scenery and the like — for a model to function well repeatedly. The test is sufficiency and repeatability: the same material must carry the model through play after play (owner, 2026-12-13, answering the undefined-term half of finding S5 of the adversarial assessment).

Not yet settled for R4:

- How it is checked that the design material is enough for a model to function well repeatedly.
- How the test applies to an entry where a model only codes or tests, and no model works from the design during play.
- Whether this design material is also the measure of human vision under R1, which would settle R1's floor.
- Whether a "set endpoint" is a single ending or may be several author-defined endings.
- How it is shown that a model-directed entry reliably reaches its endpoint.

### R5 — Generated art, music and prose carry their prompts and copy no creator

> GenAI created art is allowed as long the author shares the prompt used to create the art in the game contents and the prompt never directs an LLM to copy an existing creator (you can't make a Picaso-like image). Same with music.

> yes, same conditions apply to prose

Applies to any entry containing art, music or prose made with a model. Two conditions: the prompt used is included in the game's contents, and the prompt never directs the model to copy an existing creator. The owner's example of a banned prompt names Picasso, so the ban is not limited to living creators.

> the prompts can be encrypted for judges, but the author can add them openly to the contents of the game or provide the key to anyone.

> I meant the prompts can be locked if the author chooses and only provide the key to judges when asked or to the competition organizer(s)

An author may lock the prompts so that reading them does not spoil the game, or include them openly. For locked prompts the author gives the key only to the competition organizers, or to a judge who asks for it. The second statement corrects Claude's first reading, which had the author free to give the key to anyone or no one. This answers finding S2 of the adversarial assessment (owner, 2026-12-13).

Consequence: in a human-designed, model-written entry, the author's detailed brief is the prompt, so it ships in the game's contents. That gives R1 a visible record of the author's vision for that type.

Not yet settled for R5:

- How an author confirms that someone asking for a key is a judge, now that anyone may judge (R10).
- How the prompt condition is met for prose a model writes during play, where no single prompt produces each line.
- Whether prompts used for code and testing are shared.
- Whether a prompt may name an art movement or genre rather than a creator.
- Whether reference images or audio fed to a model fall under the same ban as a named creator.
- Whether every prompt in a chain of attempts is shared, or only the one that produced the final piece.
- Whether generated voice and sound effects are covered.

### R6 — A model that receives the player's text is kept inside the story

> the author must have guardrails in its game when an LLM receives user text - the user shouldn't be able to escape the story to use it as an open LLM chatbot

Applies to any entry in which a model receives text the player typed. The author builds guardrails into the game so the player cannot escape the story and use it as an open chatbot. This answers part of finding S4 of the adversarial assessment.

> I would wrap every user-driven prompt through a containerized prompt that first asks if the prompt is "aligned" with the story and if it is, run it..if not, return a polite error

The guardrail the owner has in mind is a wrapper around every prompt the player drives. It first checks whether the input is aligned with the story, runs it if so, and otherwise returns a polite error. "Containerized" is read here as a wrapping prompt, not a software container (owner, 2026-12-13).

```mermaid
flowchart LR
    P["Player's text"] --> G{"Aligned with<br/>the story?"}
    G -- yes --> M["Model runs it"]
    G -- no --> E["Polite error"]
```

*The alignment gate: nothing the player types reaches the game's model until the wrapper has passed it.*

> required for every entry where a model receives player text and we probably can share a template for the check-prompt for authors

The wrapper is required of every entry in which a model receives player text. The competition will probably share a template for the check prompt; the owner said "probably", so this is an intention, not yet a commitment. If it happens, the template is something this repository hosts (owner, 2026-12-13).

Not yet settled for R6:

- Whether authors must use the shared template for the check prompt, or may write their own.
- Whether the polite error is text the author wrote. R3 allows an LLM-parsed entry no model-written text.
- Whether guardrails must hold against every attempt, or a good-faith effort is enough.
- What happens to an entry when a judge breaks its guardrails.
- Whether a player's in-story request for a named creator's style puts the entry in breach of R5.

### R7 — The organizers decide, and a rule-breaking entry is disqualified

> the organizers decide, and a rule-breaking entry is disqualified

Applies to every entry. The competition organizers decide whether an entry breaks a rule, and an entry that does is disqualified. This answers the core of finding B5 of the adversarial assessment (owner, 2026-12-13).

Not yet settled for R7:

- What evidence the organizers rely on, and whether the output of an AI detector counts.
- Whether an author may correct a declaration or fix a breach before being disqualified.
- What happens when a breach is found after judging has closed.

### R8 — Every entry involves GenAI

> no - those games should go to Spring Thing or IFComp

Applies to every entry. A game with no GenAI involvement at all is not eligible; such games belong in Spring Thing or IFComp. This answers the eligibility half of finding B4 of the adversarial assessment (owner, 2026-12-13).

> no, the model has to be involved in the game itself or the coding of them game - if it's just a cover image, the author should just submit to the other comps and commission an artist

A model must be involved in the game itself or in coding it. A generated cover image alone does not make a game eligible (owner, 2026-12-13).

> yes, testing counts as coding

> testing counts because model-testing will reveal things normal testing wouldn't

Testing counts as coding, so a game a model only tested is eligible and the "human-made, model-tested" type stands. The reason: testing by a model reveals things other testing would not, so it shapes the game (owner, 2026-12-13).

> no, art or music alone doesn't count because they still are enhancements to the story and the story is the target

Generated art or music alone does not make a game eligible, whether it is a cover image or sits inside the game. Art and music enhance the story, and the story is the target (owner, 2026-12-13).

Nothing is open on R8.

### R9 — The author supplies the model an entry calls during play

> the author provides and pays for the model or hosts free-weights model(s)

Applies to entries that call a model during play. The author provides and pays for the model, or hosts one or more models whose weights are freely available. Players do not bring their own key, and the competition does not host models. This answers the first half of finding S6 of the adversarial assessment (owner, 2026-12-13).

> that's a bug - the organizer would work with the author to determine sustained elegibility

A model that stops answering during judging is a bug, not an automatic disqualification. The organizers work with the author to decide whether the entry stays eligible (owner, 2026-12-13).

Not yet settled for R9:

- Whether other bugs found during judging may be fixed, and whether a fixed entry is judged again.
- Whether the entry must remain playable after the competition, and whether it can be archived.

### R10 — The public judges

> anyone from the public who plays and votes

Applies to every entry. Anyone from the public who plays the entries may vote, as at IFComp (owner, 2026-12-13).

Consequence for R5: a locked prompt's key goes to "a judge who asks", and anyone may judge, so anyone who judges may ask. The lock protects against accidental spoilers; it does not keep prompts secret.

Not yet settled for R10:

- How an author confirms that someone asking for a key is a judge.
- Whether an entry's declared types are shown to judges, and whether they affect voting.
- Whether judges and reviewers may use a model.

## Entry Types

Labels are working names until the owner names them.

| Type | Design | Puzzles | Prose | Code | Testing | During play | Source |
|---|---|---|---|---|---|---|---|
| Human-designed, model-written | Human | Human | Model, lightly edited by the author | Not stated | Not stated | No model | Owner, 2026-12-13 |
| Human-written, model-coded | Human | Human | Human | Model | Model | No model | Owner, 2026-12-13 |
| Human-made, model-tested | Human | Human | Human | Human | Model | No model | Owner, 2026-12-13 |
| LLM-parsed | Not stated | Not stated | Not stated | Not stated | Not stated | Model maps the player's input onto existing actions only (R3) | Owner, 2026-12-13 |
| Human-structured, model-directed | Human: plot, theme, actors, objects, goals | Human | Model, during play | Model | Model | Model directs the story and writes the text; may change things but must reach the author's endpoint (R4) | Owner, 2026-12-13 |
| Model as help system | Not stated | Not stated | Not stated | Not stated | Not stated | Model gives the player help | Owner, 2026-12-13 |
| Model as editor or translator | Human | Human | Human; a model copyedits, proofreads or translates | Not stated | Not stated | No model | Raised by Claude, added by owner 2026-12-13 |
| Model as character | Not stated | Not stated | Not stated | Not stated | Not stated | Model voices one or more characters in conversation, inside an otherwise authored game | Raised by Claude, added by owner 2026-12-13 |
| Model as narrator only | Not stated | Not stated | Not stated | Not stated | Not stated | Authored game logic decides what happens; the model words the responses | Raised by Claude, added by owner 2026-12-13 |

```mermaid
flowchart LR
    subgraph before["Before release"]
        direction LR
        D["Design<br/>world, plot, characters, tone"] --> P["Puzzles"] --> W["Prose"] --> C["Code"] --> T["Testing"]
        A["Art and music<br/>prompt shared, no creator copied (R5)"]
    end
    subgraph play["During play"]
        direction LR
        I["Parsing<br/>player input"] --> S["Direction<br/>what happens next"] --> N["Narration<br/>text the player reads"]
        H["Help<br/>hints outside the story"]
    end
    T --> I
    classDef human fill:#dff0d8,stroke:#3c763d,color:#1b3a1b
    classDef open fill:#fcf8e3,stroke:#8a6d3b,color:#3a2e12
    class D,P human
    class W,C,T,A,I,S,N,H open
```

*The layers of an entry. Green layers originate with the author in every type; a model contributes nothing to them. Yellow layers are handed to a model in at least one type. Design and puzzles stay the author's even in the type where a model directs and narrates during play.*

Not yet settled for entry types:

- Whether a help-system model writes its own hints or only selects hints the author wrote, and how much of the solution it may see.
- Whether two judges playing an entry that uses a model during play are playing the same game, and whether it can be archived.
- Who codes and tests a human-designed, model-written entry.
- Whether a model-tested entry still needs human play-testing.
- Whether the declared type is shown to players and judges, and whether it affects judging.

## Timeframe

The owner's constraint (2026-12-13): the competition should stay clear of Spring Thing and IFComp. Overlap is not ruled out, but it is impolite.

> next we need to pick a timeframe - we need to escape Spring Thing and IFComp, though overlap isn't necessarily a bad thing...it's just impolite

### The IF year

Dates are from the 2025 and 2026 editions, looked up on 2026-12-13. Neither IFComp nor Spring Thing had a 2027 schedule that the search found, so next year's dates are inferred from the pattern.

| Event | Entries due | Public play and voting | Source edition |
|---|---|---|---|
| Spring Thing | About 30 March | 6 April to 9 May | 2025 deadline, 2026 run |
| ParserComp | 28 June | Not confirmed; follows the deadline | 2026 |
| IntroComp | 1 August | 1 August to 1 September | 2026 |
| IFComp | Intents 1 July to 1 August; entries 28 August | 1 September to 15 October | 2025 |
| EctoComp | 31 October | Not confirmed; follows the deadline | 2024 |
| IF Short Games Showcase | 23 November to 1 January | Not confirmed | 2025 |
| IFDB Awards | Not a games deadline | Voting closes 15 February | 2025 |

IFComp moved one month earlier in 2024. Its voting now runs 1 September to 15 October, not 1 October to 15 November.

```mermaid
gantt
    title The IF year and three candidate judging windows (2025 and 2026 dates on one calendar)
    dateFormat YYYY-MM-DD
    axisFormat %b
    section Spring Thing
    Festival open            :2026-04-06, 2026-05-09
    section ParserComp
    Submissions              :2026-04-26, 2026-06-28
    section IntroComp
    Voting                   :2026-08-01, 2026-09-01
    section IFComp
    Intents                  :2026-07-01, 2026-08-01
    Entries due 28 Aug       :milestone, 2026-08-28, 0d
    Voting                   :2026-09-01, 2026-10-15
    section Candidates
    A winter                 :2026-01-20, 2026-02-28
    B early summer           :2026-05-20, 2026-06-30
    C late autumn            :2026-11-01, 2026-12-15
```

*Three stretches are clear of both Spring Thing and IFComp voting. Winter is the widest and the furthest from both.*

### Schedule chosen

> Intents by December 1st, final entries by January 15th, results on February 28th

The owner chose the winter window with these dates (2026-12-13):

| Milestone | Date |
|---|---|
| Intents to enter due | 1 December |
| Final entries due | 15 January |
| Voting opens | As soon as the organizers release the entries |
| Voting closes | 28 February |
| Results announced | 28 February |

> voting opens as soon as organizers release them, ends on February 28th

> voting ends, organizers compile results and releast them, usually within hours, so final voting is frb 28 and stop changing mu dates

Final voting is 28 February. When voting ends, the organizers compile the results and release them, usually within hours. These dates are the owner's and are settled; they are not to be reopened.

1 December 2026 has already passed, so the first edition can open no earlier than intents due 1 December 2027, entries due 15 January 2028 and results on 28 February 2028. The owner gave no year; this is the calendar's consequence, not a ruling.

Not yet settled for the schedule:

- How long the organizers take to release entries after 15 January.
- The year of the first edition.
- When the competition is announced and intents open.

### Candidate windows

Raised by Claude. The owner chose the winter window, with the dates above.

| Window | Entries due | Judging | Earliest first edition | What it sits near |
|---|---|---|---|---|
| A. Winter | Mid January | Late January to end of February | 2028 | IFDB Awards voting, which looks back at the past year; Spring Thing intents follow in March |
| B. Early summer | Mid to late May | Late May to end of June | 2027 | Entries fall due days after Spring Thing closes; ParserComp submissions are open; IFComp intents open 1 July |
| C. Late autumn | Late October | November to mid December | 2027 | Starts two weeks after IFComp voting ends; EctoComp; the holidays |

### IFComp's 2026 rule on generative AI

IFComp changed its rules on generative AI for 2026. Forum and blog accounts describe the change as barring generated text and art and barring entries that need an outside AI service during play. The official rule text was not read, so this is unverified. If accurate, it matches R8's direction that hand-made games go to IFComp or Spring Thing, and it means GenAI entries have fewer places to go.

### Sources

- https://ifcomp.org/about/schedule
- https://nest.iftechfoundation.org/IFComp_2025
- https://intfiction.org/t/ifcomp-2025-now-accepting-intents/75514
- https://intfiction.org/t/announcing-spring-thing-2026/77737
- https://intfiction.org/t/spring-thing-is-almost-here-submission-deadline-was-march-30/74207
- https://itch.io/jam/parsercomp-2026
- https://www.ifwiki.org/IntroComp_2026
- https://itch.io/jam/if-short-games-showcase-2025
- https://intfiction.org/t/2025-ifdb-awards-are-open-closing-feb-15th/78867
- https://intfiction.org/t/ifcomp-2026-rule-update/78851
- https://blog.lauramichet.com/ifcomp-2026-will-have-new-rules-around-generative-ai/
- https://intfiction.org/t/interactive-fiction-competitions-open-to-genai-entries-2026/77758

## Gaps Raised for the Owner's Ruling

Raised by Claude on 2026-12-13 at the owner's request. None of these is a decision; each stays here until the owner rules on it.

**Structure**

- The five types are combinations of the same eight layers, and real entries will mix them — model-written prose with an LLM parser, for example. Authors could declare who did each layer, with the named types kept as common presets, instead of picking exactly one type.

**Candidate types** — editor or translator, character and narrator only were added to Entry Types by the owner on 2026-12-13. "Model as collaborator" was added with them and removed the same day: its description (a model suggests design ideas, the author chooses) was Claude's wording, and the owner ruled that a model suggests nothing of the original story.

**Missing layer**

- Art and music: ruled by the owner on 2026-12-13 as R5. Still open: generated voice and sound effects, and whether assets count toward R1's balance.

**Edges of eligibility**

- An entry with no GenAI involvement: ruled out by the owner on 2026-12-13 as R8.
- An explicit list of what is out: a design that originated with the model, an open-ended chat with no structure or endpoint, and undisclosed use.

**Rules beyond types**

- Evidence for R1: whether authors submit the design document or brief that carries their vision.
- How detailed the declaration is: which model, and whether prompts are shared.
- Author responsibility for what a model says during play, including content the author never saw.
- Provenance: other people's text or art used as prompts, reference material or tuning data.
- Whether judges and reviewers may use a model.

## Open Questions

- What this repository hosts: the website, eventually (owner, 2026-12-14). Defining it — what the site covers, and whether submission and judging run from here — waits until the owner takes it up; it is deferred by the owner's choice, not blocked.
- Which kinds of GenAI involvement are in bounds, and which are out? (The rules have not been enumerated yet.)
- Why does this competition need to exist alongside the existing IF competitions?
- What is the competition's name? The owner looked for a name honoring the inventors of the technology and found the eight transformer authors hard to name it after (2026-12-13). Candidates raised by Claude, none chosen and none checked for clashes with existing events: "Attention" (from the paper's title, "Attention Is All You Need"); "Jill Anna" (an exact anagram of the eight authors' first initials: Ashish, Noam, Niki, Jakob, Llion, Aidan, Łukasz, Illia); "Eliza" (Joseph Weizenbaum's 1966 conversation program, the work of one person).
