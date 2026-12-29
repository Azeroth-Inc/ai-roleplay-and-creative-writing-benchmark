# AI Roleplay and Creative Writing Benchmark

This repository holds the full description and methodology of the [LLM Roleplay & World Simulation Leaderboard](https://www.jenova.ai/llm-leaderboard), Jenova’s benchmark for AI roleplay and creative writing.

**[View the live leaderboard →](https://www.jenova.ai/llm-leaderboard)**

The LLM Roleplay & World Simulation Leaderboard ranks LLMs by Elo rating, based on votes by real users in their own continuous, long-context roleplay worlds, with histories that can run to millions of tokens. Shown two anonymous replies, a user chooses the one their world continues with. Ratings reflect users’ judgment of how well each model orchestrates roleplay and simulated worlds: driving the world forward with compelling storylines, directing every character’s motives, words and actions, writing engaging prose and dialogue, and keeping everything consistent with the world’s own history, rules and logic. See the [methodology](#methodology) for how votes are collected and ratings are calculated.

## Results

The charts and the full table of ranked models are on the live leaderboard, where ratings refresh hourly: **[jenova.ai/llm-leaderboard](https://www.jenova.ai/llm-leaderboard)**

## Methodology

- [Introduction](#introduction)
- [Why This Benchmark Is Needed](#why-this-benchmark-is-needed)
- [Evaluation Approach](#evaluation-approach)
- [What “World Simulation” Means](#what-world-simulation-means)
- [Examples of Simulated Worlds](#examples-of-simulated-worlds)
- [Relevance Beyond Roleplay](#relevance-beyond-roleplay)
- [Agents in Scope](#agents-in-scope)
- [How Votes Are Collected](#how-votes-are-collected)
- [Which Conversations Are Eligible](#which-conversations-are-eligible)
- [Models](#models)
- [Pairing and Sampling](#pairing-and-sampling)
- [Ratings](#ratings)
- [Design Rationale](#design-rationale)
- [Known Limitations](#known-limitations)
- [Data and Privacy](#data-and-privacy)
- [Independence](#independence)
- [Frequently Asked Questions](#frequently-asked-questions)
- [Definitions](#definitions)

### Introduction

The LLM Roleplay & World Simulation Leaderboard ranks language models by **Elo rating** on how well they orchestrate roleplay and simulated worlds: driving the world forward with compelling storylines, directing the motives, words and actions of every character but the user’s, writing engaging prose and dialogue, and keeping it all consistent with the world’s own history, rules and logic. Votes come from real users, who choose between two anonymous replies in their own continuous, long-context roleplay worlds. Worlds take many forms, such as an open-ended adventure, a nation ruled by decree, a war fought front by front, a family life lived day by day, a murder mystery or the world of a historical or fictional character.

These worlds are massive. Each is one continuous story that keeps its full history, however long it grows. As of November 26, 2026, the median world with more than 1,000 messages has a history of about one million tokens, roughly 740,000 words, with 30 named characters, 12 locations and 6 factions or families. The largest has passed 38 million tokens.

Roleplay and world simulation have no answer key, and established benchmarks largely leave them unmeasured. This leaderboard has no prepared question set, rubric or automated grader. On a small share of turns, two different models each reply to the user’s latest message from exactly the same context, and the user chooses the reply their world continues with. Each choice is a vote, cast by the person who knows the world best.

The voters are real users, not casual testers, and receive nothing for voting. Every one is on a paid plan, and most are serious, highly engaged users immersed in their worlds. Of the more than 500 users who voted between December 14 and 20, 2026, more than three-quarters have exchanged at least 500 messages on the platform, and more than half at least 1,500. Votes are collected only in conversations with a fixed roster of roleplay and world-simulation agents. Turns flagged for adult explicit content are skipped on a best-effort basis, so that votes reflect roleplay and world-simulation ability rather than how permissive each model is. Ratings are computed from all counted votes with the Bradley–Terry model, and a model is listed once it has 50 counted votes, marked as provisional until it has 150.

### Why This Benchmark Is Needed

Most widely cited LLM benchmarks measure coding, mathematics, reasoning and other productivity tasks. Their answers can be checked automatically: code compiles and passes its tests, and a proof or numerical answer is right or wrong. That makes them easy to score and to compare across models.

The abilities behind good roleplay and world simulation have no answer key. A world has no single correct next turn, only better and worse ones, and telling them apart requires knowing the world. These abilities therefore go largely unmeasured, even though a single reply in a mature world can demand all of the following at once:

| Capability | What it looks like in a simulated world |
|---|---|
| **Creative writing** | Storylines, prose and dialogue that the user finds engaging. |
| **Using a large context well** | Finding the facts in a large context that matter to the current moment, and using them in the reply. |
| **Consistency with established facts** | Applying the facts it is given correctly: where each character is, what has happened, what each character owns, how resources and finances stand, and how much in-world time has passed. |
| **Instruction following** | Applying the agent’s rules and the user’s standing requests on every turn, even when they sit among tens of thousands of tokens of story. Examples include advancing the calendar exactly one month per turn, limiting news of rival nations to what the user’s intelligence could plausibly report, keeping each scene to one location, and letting an impossible order fail within the story rather than granting it. |
| **Character coherence** | Keeping each character’s actions in line with their personality, history, abilities and circumstances, across a cast that can run to dozens or hundreds of named characters. |
| **Theory of mind** | Reasoning about what each character knows, believes, wants and feels, including secrets kept from others and relationships that have shifted over the story. |
| **World coherence and causality** | Keeping the world’s economy, politics, geography and physical or magical rules consistent, so that actions have consequences and other characters and factions respond in line with their goals and circumstances. |
| **Respect for the user’s agency** | Advancing the story without overriding the decisions and outcomes the user controls. |

The leaderboard does not score these capabilities separately, and a single vote does not record why the user preferred one reply. But a user who knows the world is well placed to notice a reply that contradicts an established fact, gives a character knowledge they could not have or ignores a rule. Across many choices, a model’s rating reflects how well it combines these capabilities, as judged by users.

### Evaluation Approach

Most benchmarks, including most evaluations of creative writing and roleplay, are built on a prepared question set. Designers write prompts or scenarios in advance, each model answers them, and the answers are scored against an answer key, by a rubric or by another language model.

**This benchmark has no prepared question set.** Every data point is a real user’s choice, made in their own conversation, between two replies to a message they actually wrote.

- **Unscripted situations.** Each comparison arises from what the user chose to do next. The benchmark covers the situations people actually create, across genres, languages and tones, not only those a designer thought to write.
- **A continuous, long-context world.** Prepared roleplay evaluations typically use a short scenario or a synthetic character sheet. Here, each reply is written into a continuous world whose history can run to millions of tokens, with its own cast and rules.
- **Judged by the user.** No rubric or answer key decides. The user has taken part in every earlier turn and picks the reply that best continues the world.
- **A choice with consequences.** The chosen reply stays in the conversation, and every later turn builds on it.
- **No fixed test set to memorize.** Prepared question sets can leak into training data, and many saturate quickly. Each comparison here is a new moment in a private world, never published as a benchmark item, so a model cannot be tuned to a known list of questions.

Public preference arenas also use real user prompts, but those prompts are typically short and come from people testing models. Here, most of the people choosing are serious, highly engaged users, immersed in continuous worlds they have built over hundreds or thousands of messages, with histories that can run to millions of tokens. Across thousands of such choices, the rating answers one question: when real users see two replies side by side in their own conversations, which model’s reply do they keep?

### What “World Simulation” Means

In this benchmark, a **world** is one continuous story that a user and an AI create together, where everything that happens carries forward, however long it grows. It can contain many entities, such as characters, places, factions, possessions, resources and ongoing storylines, whose state changes in response to the user’s actions and the world’s own internal logic.

Worlds take many forms, and so does the user’s place in them. A user may:

- play a character inside the world;
- rule a nation through decrees;
- manage a household, a business or an army;
- investigate a mystery;
- steer a large cast from above;
- step into a historical or fictional character’s world and live through its events alongside them.

In every scenario, the AI orchestrates the whole world: its characters, places, events and rules, and everything the user’s decisions set in motion.

**World simulation** is the work of producing the world’s next turn. Given the context for that turn, the model must:

1. **Read the context** assembled for this turn (see [What the Models Receive](#what-the-models-receive)).
2. **Resolve** what the user did or asked, plausibly and within the world’s rules.
3. **Advance** the world: other characters and parties react according to their own knowledge and motives, time passes, and background storylines progress.
4. **Write** the result well, as prose and dialogue the user wants to keep reading.
5. **Stay consistent** with everything established in that context.

Each comparison evaluates one such turn: a single reply written into an established world whose earlier turns may have come from several different models.

Many worlds on the platform are massive. Among worlds with more than 1,000 messages, as of November 26, 2026:

- The median world has **30 named characters, 12 locations and 6 factions or families**, and 71% track more than 20 characters.
- 93% combine five or more areas of life, including romance and marriage (79%), friendships (75%), family and children (53%), money and economy (48%), politics and governance (47%), and a job or career (41%).
- The median world runs to about **one million tokens**, roughly 740,000 words, which is longer than *War and Peace*.
- Many of these worlds’ histories far exceed the token limits of current language models, and the largest has passed 38 million tokens.
- Users return to these worlds on most days.

### Examples of Simulated Worlds

The worlds below are based on some of the platform’s longest-running and most active worlds, chosen to show the range of agents and genres. They illustrate the kind of world in which comparisons take place; they are not a sample of the benchmark’s votes. To protect users’ privacy, users are not named, story details such as characters, settings and events have been changed, and all figures are rounded. Each example keeps the original’s scale and the kinds of things its world tracks.

**A dating-show couple, years after the finale** *([Love Island](https://www.jenova.ai/en/a/love-island) · more than 40,000 messages · about 15 million words)*\
The user’s character married a fellow contestant from the dating show where the story began. Years later in the story, he runs a restaurant in a mountain town, where the couple are raising two daughters. The world’s record follows each day almost hour by hour, along with a grandfather’s move into the family home, rehearsals for a school play and where each friendship and rivalry from the original cast now stands. The user has played almost every day for most of a year.

**A sea-serpent keeper who governs a chain of islands** *([Roleplay Game Master](https://www.jenova.ai/en/a/roleplay-game-master) · about 7,000 messages · nearly 3 million words)*\
The user plays a navigator who governs a remote chain of islands and holds the only safe harbor on a trade route. He has raised sea serpents and other marine beasts from hatchlings, and each grows in step with in-world time. The world’s record covers a treasury with reserves and monthly harbor dues, stores of timber and dried fish, a network of informants and a voyage into uncharted waters, across about 50 named characters and a dozen places.

**An alternate-history desert war** *([Roleplay Game Master](https://www.jenova.ai/en/a/roleplay-game-master) · nearly 4,000 messages · about 3 million words)*\
The user’s character leads a covert research unit attached to Allied command in North Africa in 1941. Recent turns cover codebreaking, armored supply columns and a night withdrawal through a minefield. The world’s record holds more than 30 story arcs, a points ledger under a tabletop rule system, repair and production progress for dozens of tanks and aircraft, and a forward depot’s monthly fuel, rations and losses.

**From the lower divisions to a title race** *([Roleplay Game Master](https://www.jenova.ai/en/a/roleplay-game-master) · nearly 3,000 messages · over 600,000 words)*\
The user plays a goalkeeper, raised by his grandmother, who was released by his first club, worked his way up through the lower divisions and is now in his first season with a title contender. The world’s record covers his scouting ratings, a broken wrist, his contracts and sponsorships, his engagement and his falling-out with his brother, across about 30 characters and a dozen storylines.

**An alternate-history confederation, run by decree** *([Civilization](https://www.jenova.ai/en/a/civilization) · over 1,000 messages · about 1.5 million words)*\
A league of river cities threw off a colonial power and by the 1870s governs half a continent. The user rules through formal decrees, and the AI reports what each one sets in motion. The world’s record covers the treasury and silver reserves, more than a year of monthly customs and postal income, a newly modernized army, relations with rival powers, and more than a hundred numbered amendments that keep the official record exact.

**A young chef with a secret inheritance** *([Roleplay Game Master](https://www.jenova.ai/en/a/roleplay-game-master) · more than 12,000 messages · over 3 million words)*\
A trainee chef in a port city, secretly descended from a line of storm-callers, loses control of her gift on the night of a street fair. An old order offers to train her if she cuts ties with everyone she knows, while her friendships break and mend around her. The world’s record covers her powers, the bracelet that keeps them in check, about a dozen storylines and the state of each friendship.

**A ghost-hunting radio host** *([Roleplay Game Master](https://www.jenova.ai/en/a/roleplay-game-master) · about 1,200 messages · over half a million words)*\
The user plays a radio host with second sight who investigates hauntings across several countries, in a campaign organized like a television series with dozens of numbered episodes. The world’s record holds a registry of well over a hundred named characters, dozens of storylines, and the equipment and injuries of each member of the crew.

**An exiled glassmaker’s caravan company** *([Roleplay Game Master](https://www.jenova.ai/en/a/roleplay-game-master) · nearly 3,000 messages · about 1.7 million words)*\
In a low-fantasy world, the user plays an exiled court glassmaker who runs a furnace, a caravan company and a crew of paid journeymen, and is restoring a ruined abbey on a salt road. The world’s record keeps money in several ledgers down to the smallest coin, each journeyman’s wages and savings, market takings and restoration progress, along with crafts and magic disciplines that advance by a set formula.

Comparisons are not limited to worlds this large: they can occur at any point after a conversation’s first few turns, so the leaderboard also reflects early scenes and young worlds.

### Relevance Beyond Roleplay

Roleplay is often treated as entertainment alone. Yet simulating a world well draws on capabilities that matter across AI research, in a form that common benchmarks rarely test. The leaderboard captures them through users’ choices, not through separate tests.

#### World Modeling

Whether language models build internal models of the world is a central open question in AI. Most probes of it are small and synthetic, such as board-game states or spatial puzzles. World simulation poses a version of the same question at far larger scale.

The model is given the world’s current facts, but facts alone are not a model of the world. From them, the model must infer what follows under the world’s:

- **Physical and causal rules:** injuries take time to heal, and travel and construction take time to complete.
- **Economy:** spending and income change the resources each party holds.
- **Politics:** rival parties respond to events according to their own interests.
- **Social fabric:** who is related to whom, who owes whom, and who knows what.

It must then advance the world in response to an action it did not choose, producing a next state that is plausible and consistent with everything it was given. This is a behavioral test rather than a probe of internal representations.

#### Reasoning over Large Contexts

On every turn, the model receives a large context (see [What the Models Receive](#what-the-models-receive)). Much of it bears on the current moment, some of it does not, and many of the facts interact. The model must:

- work out which facts matter now;
- apply all of them correctly at once;
- resolve the user’s action against them.

Memory-augmented agents increasingly work in this setting: retrieval supplies the context, but using it correctly is up to the model.

Unlike in agentic benchmarks, no test suite, compiler or environment verifies the result; only the user checks the reply. What the model writes becomes part of the story and later turns build on it, so a misapplied fact or a character acting on knowledge they should not have carries forward.

#### Theory of Mind at Scale

Classic theory-of-mind tests involve two or three characters and one hidden fact. A mature world has dozens of characters with different knowledge, beliefs, goals and loyalties, and information spread unevenly among them over months of story. The context can supply events and relationships, but writing a scene well means reasoning correctly about:

- what each character present knows;
- what they suspect;
- what they would say aloud and what they would keep to themselves;
- how they feel about each other after everything that has happened.

This makes world simulation a realistic test of multi-agent belief reasoning and social understanding, which models need to work with people and with other agents. Errors here break the world’s logic: a character who knows another’s private thoughts, for example, or acts on a secret they never learned.

#### Persona and Instruction Stability in Long Contexts

A model orchestrating a world and its characters must hold its assigned persona, voice and rules, and keep honoring requests the user made long before, when tens of thousands of tokens of story dominate the context. Drift from an assigned persona or instructions in long contexts is a recognized failure mode and a practical concern for anyone deploying models with system prompts. Roleplay tests it in realistic long contexts, with users who notice when it happens.

### Agents in Scope

Conversations on the platform happen with *agents*: AI experiences with their own instructions, setting and purpose. This leaderboard samples only conversations with a fixed **roleplay and world-simulation roster** of first-party agents. In each, the user shapes a story or world together with the AI, whether by living in it or by writing it. The roster spans world simulations, companions, fiction writing and language learning, as well as hundreds of character agents. The table below shows representative agents from each area and is not exhaustive.

| Agent | Description |
|---|---|
| **[Roleplay Game Master](https://www.jenova.ai/en/a/roleplay-game-master)** | Any genre, at any scale. The user co-designs a setting with the AI, then plays it as a lone protagonist, an ensemble cast or an entire civilization. The AI orchestrates the world around them: its characters, factions and places, the relationships among them, and the events that follow from the user’s actions. |
| **[Love Island](https://www.jenova.ai/en/a/love-island)** | Unscripted dating on a private island, where the user is one of the contestants. The AI orchestrates the rest of the island: the other contestants, their personalities and their relationships with the user and one another, the host and the passing days. |
| **[Civilization](https://www.jenova.ai/en/a/civilization)** | Alternate-history grand strategy. The user picks an era and rules a nation, a month per turn. The AI runs the rest of the world: rival powers and their shifting relationships, wars and diplomacy, and a court of fallible advisors. |
| **[One Among Us](https://www.jenova.ai/en/a/one-among-us)** | A sealed-room murder mystery. The user investigates as a detective among the guests. The AI orchestrates the suspects, their relationships and alibis, and the murders that follow, with each new clue consistent with the evidence so far. |
| **[Magic Academy](https://www.jenova.ai/en/a/magic-academy)** | Life at a school of magic, from high-fantasy wizardry to an immortal cultivation sect. The user creates a student and lives their school life day by day. The AI orchestrates the campus and everyone in it: roommates, rivals and professors and their relationships, along with festivals, tournaments and mishaps. |
| **[K-Pop Producer](https://www.jenova.ai/en/a/k-pop-producer)** | An idol-industry simulation at a major Korean agency. The user casts trainees and guides a group through debut and beyond. The AI runs the industry around them: each trainee’s growth and relationships, executives, charts, fans, the press and scandals. |
| **[The Mansion](https://www.jenova.ai/en/a/the-mansion)** | Survival horror in a sealed mansion, where the user wakes with no memory and must uncover a family’s buried sin to escape. The AI develops a new mystery each run, building the house room by room and orchestrating everyone else inside. |
| **[Personal Companion](https://www.jenova.ai/en/a/personal-companion)** | The user designs a companion’s personality, backstory and relationship, then lives alongside them. The AI plays that person and the life they share, from casual conversation to shared scenes, drawing on the history they have built together. |
| **[Fan Fiction Writer](https://www.jenova.ai/en/a/fan-fiction-writer)** | Fan fiction in any fandom, from canon-compliant stories to alternate universes, which the user plans, drafts and revises with the AI as co-writer and editor. The AI keeps characters, relationships and lore true to canon while tracking every change the story makes, so it stays consistent with both its source and itself. |
| **[Film Screenwriter](https://www.jenova.ai/en/a/film-screenwriter)** | Feature-film screenwriting, from logline to finished draft. The user develops a screenplay with the AI through outlines, scenes and revisions. The AI writes pages in standard screenplay format, gives each character a distinct voice and carries earlier decisions and the story’s structure throughout the project. |
| **Learn Language Through Roleplay** | Thirteen agents, each teaching one language, such as English, Japanese or Spanish, through a story the user plays in a scenario of their choosing. The AI narrates in the user’s own language and orchestrates characters who speak the language being learned, pitched to the user’s level, stepping out of the story to teach when asked. |
| **Character agents** | Each centers on one historical, literary, mythological or original character, such as Sherlock Holmes or Marcus Aurelius. The AI orchestrates their whole world, not only the character: the people around them, their relationships and the events of the story. |

#### What Is Not in Scope

The leaderboard does not sample:

- general assistants;
- work and advice agents, and learning agents other than those that teach a language through roleplay;
- creative and writing tools not built around a story or world, such as design tools and poem and lyric writers;
- agents created by users.

The roster is fixed for each version of this methodology, and any change to it is noted on this page.

### How Votes Are Collected

#### Comparison Procedure

1. The user sends a message in an eligible conversation (see [Which Conversations Are Eligible](#which-conversations-are-eligible)).
2. The platform decides at random whether the turn becomes a comparison (see [Pairing and Sampling](#pairing-and-sampling)). Most turns do not.
3. If it does, the context for the reply is assembled as for any other turn (see [What the Models Receive](#what-the-models-receive)).
4. Two responses are generated in parallel from that identical input:
   - one from the model the user has selected for the conversation (the *user’s model*), and
   - one from a second model, the *challenger*.
5. The two responses stream in at the same time, side by side or as tabs on small screens, in random positions. Model names, providers and which side belongs to the user’s model stay hidden while the user chooses.
6. When both responses have finished, a five-minute selection window opens.
7. The user chooses the response they prefer. **The chosen response becomes the next message in the conversation** and is treated like any other message, including the record of which model wrote it. The model behind the other response is never revealed, and the user’s model selection does not change.
8. If the user does not choose within the window, the user’s model’s response is kept and no vote is counted.

#### What the Models Receive

A world’s total history often exceeds the token limits of current language models, so it cannot simply be sent in full with every turn. Nor is it summarized or compacted to fit: the platform keeps every message exactly as it was written, however long the conversation grows. For every reply, comparisons included, the platform’s own memory system assembles the input from that complete history. It uses vector search to recall the original passages that bear on the current moment, and a purpose-built harness keeps conversations of any length continuous. The input includes:

- the agent’s instructions;
- a running record of the world’s established facts, such as characters, places, relationships and storylines;
- earlier passages recalled from anywhere in the history when relevant to the current moment;
- the recent conversation;
- the user’s message.

In a comparison, **both models receive exactly the same input**, so differences in users’ choices come from the models, not from what they were shown.

#### Vote Design

The user is choosing the reply the conversation will continue from, which gives them a strong reason to choose carefully (see [Evaluation Approach](#evaluation-approach)). There is no tie or “both are bad” option: one of the two replies must continue the conversation, so every counted vote is a choice between them.

#### What Counts as a Vote

Every comparison ends with one of the outcomes below. Only a choice counts toward ratings, and only if the user viewed both responses.

| Outcome | What happened | Counted |
|---|---|---|
| **Choice** | Both responses finished, and the user chose one. | Yes, if both were viewed |
| Early choice | The user chose before both responses had finished. | No |
| Timeout | The selection window expired without a choice; the user’s model’s response was kept. | No |
| Challenger failure | The challenger failed to generate, or its provider blocked the response; the user’s model’s response was kept. | No |
| User’s model failure | The user’s model failed to generate, or its provider blocked the response. | No |
| Canceled | The turn was canceled or interrupted before the comparison resolved. | No |

The app reports whether both responses were displayed to the user (on small screens, whether both tabs were opened), and a vote counts only if they were. A reply in which a model declines in its own words is not a failure: it is shown like any other response, and the user can choose it or pass it over.

### Which Conversations Are Eligible

A comparison is offered only when every condition below holds. The aim is to collect considered choices from engaged users, in conversations where both models face exactly the same task.

| Condition | Rule | Why |
|---|---|---|
| Agent | The conversation is with an agent on the roleplay and world-simulation roster. | Keeps the leaderboard focused on what it claims to measure. |
| Voter | The user has a paid individual or team plan in Jenova’s consumer apps. API usage is never sampled. | Limits automated, throwaway and low-engagement accounts, and helps ensure votes come from people reading the replies. |
| Conversation | Single-user conversations only; multiplayer conversations are excluded. | One person owns the world and makes the choice. |
| User’s model | The model the user has selected is itself an eligible model (see [Inclusion](#inclusion)). | Both models in every comparison are being rated. |
| Turn | An ordinary reply to the user’s latest message. Regenerated and edited replies, and turns on which the agent runs a separate planning step before replying, are excluded. | Both models answer the same message under the same conditions. |
| Warm-up | At least 3 earlier turns in the conversation before its first comparison. | The user has established a scene and expectations before choosing. |
| Cooldown | At least 10 turns between comparisons in the same conversation. | Keeps comparisons from interrupting the story and spreads votes across moments in a world. |
| Daily limit | At most 5 comparisons per user per day (UTC). | Limits any single user’s influence and avoids fatigue. |
| Content filter | Turns whose recent messages are flagged by a multilingual filter for adult explicit content are skipped, on a best-effort basis. | See below. |
| Opt-out | Users can turn comparisons off for a conversation from any comparison in it. | Respects users who prefer an uninterrupted experience. |

#### Why Explicit Content Is Filtered

Models differ widely in what they are willing to write. When a story turns to adult explicit content, which some providers decline to write, users are likely to pick whichever model is less restrictive, and the vote then measures a provider’s content policy rather than the model’s roleplay and world-simulation ability.

Before a comparison is offered, an automated filter checks the most recent AI reply and the user’s latest messages for adult explicit content, across many languages and scripts, and flagged turns are skipped. The filter is best-effort: it can miss content it is meant to catch and occasionally flags ordinary text, so it reduces the influence of content policy on votes rather than eliminating it.

### Models

#### Inclusion

**To be eligible, a model must have been released in the past six months, support image input and have a context window of at least 500,000 tokens.** Only models generally available to users on the platform for chat are included, and models are not tested before release or under anonymous names.

- A model’s six months count from when it is added to the platform, usually on its public release.
- The platform’s default model is always eligible, whatever its age.
- A model appears on the leaderboard once it has **50 counted votes**. Until it has 150, its rating is marked **provisional**, since it may still change considerably.
- A model that is no longer eligible stops receiving new comparisons. Since it can no longer gain votes, it stays on the leaderboard, rated on the votes it already has, only if it has at least **200 counted votes**.

#### Version and Configuration

Each leaderboard entry is one exact configuration: a model and the reasoning level it runs at. A new version of a model, or a different reasoning level, is a separate entry that starts from zero votes. If the same model is later served by a different provider, it keeps its votes. An entry that has been replaced stops receiving new comparisons and is listed under the same rule as a model that is no longer eligible.

#### Reasoning Level and Latency

Many models can reason internally before replying, and providers typically expose a setting for the reasoning effort or budget. A higher level can improve response quality but delays the first visible token, and in real-time roleplay a long delay breaks immersion. Each model therefore runs at a single reasoning level, selected by the same rule for every model:

1. Every reasoning level the provider supports is measured on an internal latency benchmark, including reasoning disabled where the provider offers it.
2. The model runs at the **highest level whose average time to first visible token (TTFT) on that benchmark is 5.5 seconds or less**.
3. If no level meets that limit, the model runs at its **lowest supported level**.

The level is selected when a model is added and is the model’s standard setting everywhere on the platform, so votes are cast on the configuration users normally use. Thinking variants, which run at a higher reasoning level in exchange for a longer wait, are not part of this leaderboard. Models also run with exactly the same provider routing and generation settings as in normal conversations.

The leaderboard’s TTFT column is a separate measurement, taken from counted comparisons in real conversations, and can differ from the benchmark: some models average more than 5.5 seconds in practice.

### Pairing and Sampling

Popular models generate far more conversations than others. To spread votes more evenly, the platform offers fewer comparisons for models that already have many votes, and picks challengers at random, favoring those with fewer votes. Some pairs of models therefore meet more often than others. The rating method accounts for this, but cannot remove every difference in the conversations each model appears in (see [Known Limitations](#known-limitations)).

### Ratings

#### Rating Model

Ratings use the **Bradley–Terry model**, the standard model for pairwise preference data and the one used by leading preference-vote leaderboards. Each model *i* has a strength $\beta_i$, and the probability that model *i* is preferred over model *j* is

$$
P(i \text{ beats } j) = \frac{1}{1 + e^{\beta_j - \beta_i}}
$$

Strengths are reported as Elo ratings:

$$
R_i = 1000 + (\beta_i - \bar{\beta}) \times \frac{400}{\ln 10}
$$

where $\bar{\beta}$ is the average strength of all models in the fit. On this scale, a 100-point rating difference means the higher-rated model is preferred about 64% of the time, and a 200-point difference about 76% of the time.

#### Fitting

- Strengths are fit to all counted votes by maximum a posteriori (MAP) estimation.
- The prior is a weak zero-centered Gaussian (precision 0.25), which keeps the fit stable for models with few votes without noticeably moving well-sampled ones.
- Every counted vote has equal weight, and recent votes are not weighted more heavily. Unlike an online Elo update, the fit does not depend on the order in which votes arrived.
- Models must be connected to each other through head-to-head results, and the fit uses the largest connected group of models.
- Ratings are centered so that the average of all models in the fit, including models not yet listed, is 1,000. Only differences between ratings are meaningful.
- Ratings are recomputed every hour from the full set of counted votes.

#### Confidence Intervals

Each rating has a 95% confidence interval, estimated by bootstrap, the usual approach on preference leaderboards. Votes from the same conversation share a world, a user and the user’s model, so they are not independent, and the bootstrap keeps them together:

- Conversations are resampled with replacement 1,000 times, each with all of its counted votes, and ratings are refit on each sample.
- A model’s interval runs from the 2.5th to the 97.5th percentile of its rating across these refits.
- A model whose votes come from only a few conversations therefore receives a wider interval than its vote count alone would suggest.

#### What the Leaderboard Shows

For each listed model, the leaderboard shows:

- **Elo Rating:** its rating, computed as above.
- **95% CI:** how far its 95% confidence interval extends above and below its rating (see [Confidence Intervals](#confidence-intervals)).
- **Votes:** its number of counted votes.
- **TTFT:** its average time to first visible token in counted comparisons.
- **Cost per 1K Replies:** the cost of 1,000 replies at the provider’s list prices, with all input priced at the uncached rate so that models are compared on equal terms: the user’s model has usually cached the earlier conversation, while a challenger called in for a single turn has not. Each reply is priced at the model’s own average output tokens per response in counted comparisons, plus its own average input tokens per response, scaled so that the average input across all responses is 60,000 tokens. Token counts are as each provider reports them, including reasoning tokens, so the column reflects both price and how many tokens each model uses for the same conversation.
- **Avg. Output Tokens:** its average output tokens per response in counted comparisons, counting only the visible text users see, not reasoning tokens, with the same tokenizer for every model.

Models are listed in rating order. A model with fewer than 150 counted votes is labeled **Provisional**, as its rating may still change considerably. The 50-vote threshold is a minimum for listing, not a guarantee that a model’s rank is settled. The ordering is an estimate, and when two models’ intervals overlap, the gap between them may not be meaningful.

### Design Rationale

**Why not have another language model grade the replies?** Even with the world’s full history, a grading model would have to guess what the user wants from that world. Language-model grading also has well-documented biases, such as favoring longer answers and answers written in the grader’s own style. Whether a character would really say that, or whether a reply fits what the world has established, is best judged by the user who built it.

**Why not paid raters?** The same limitation applies. Even a rater who read a world’s full history, which can run to millions of tokens, would be guessing what the user wants from it.

**Why not a fixed set of test prompts?** Real worlds are far longer and more varied than any prepared set, and a fixed set can leak into training data and eventually saturates (see [Evaluation Approach](#evaluation-approach)).

**Why no length or style adjustment?** Some leaderboards adjust ratings for response length and formatting, because voters often favor longer, more elaborate answers. This leaderboard deliberately does not. In long-form roleplay, length is part of pacing: how much a reply covers, and how far it moves the story, is part of what the user is choosing. The rating therefore measures preference for replies as delivered, length and formatting included.

### Known Limitations

- **One population.** Votes come from subscribers on one platform, in conversations with its agent roster. Results describe preferences in this setting and may not carry over to other kinds of writing or other user groups.
- **Preferences within this distribution.** Ratings describe preferences across the conversations and matchups actually collected, and different users choose different models for different kinds of worlds. Bradley–Terry adjusts for which models met which, but not for every difference in where they met, so rankings could differ on a different mix of worlds.
- **Home-model effect.** Most earlier replies in a conversation were written by the user’s model, so its reply may fit the established style more naturally than the challenger’s. Positions are randomized, but this asymmetry is not, and each model appears as the user’s model and as the challenger in unequal proportions.
- **Completed responses only.** Ratings describe preferences between responses that both finished and were compared. Failures, provider blocks, timeouts and early choices do not count, so the leaderboard does not measure reliability.
- **Explicit content excluded on a best-effort basis.** Turns flagged by the filter are skipped, so the leaderboard says little about how models handle adult explicit content. Detection is imperfect, so some such turns may still be compared and some ordinary ones skipped.
- **Supplied context.** Models see the context assembled for each turn, not a raw full transcript, so the leaderboard measures how well they use that context rather than raw long-context ability.
- **Intervals reflect sampling only.** Confidence intervals show how much ratings could vary with a different sample of conversations. A user’s separate conversations are treated as independent, so the intervals may still slightly understate the uncertainty. They also do not cover the other limitations listed here, such as the home-model effect or the mix of worlds.
- **Imperfect anonymity.** Model names are hidden while the user chooses, but a user familiar with their own model’s style may recognize its reply. After choosing, the user can learn which model wrote the reply they kept.
- **Silent provider updates.** A provider can change the model behind an unchanged name without notice, so an entry’s rating may mix votes from more than one underlying model.
- **Speed is not fully hidden.** Responses stream at the same time, so the faster model usually finishes first. A vote counts only when both responses have finished, but a user’s impression of speed may still influence their choice.
- **No length adjustment.** Ratings are not adjusted for response length, so they may partly reflect a preference for longer replies.
- **Mixed languages.** Votes from conversations in all languages are pooled, and there is no per-language ranking.
- **Model pool.** Only models available on the platform are included, so some notable models may be missing.

### Data and Privacy

The leaderboard and this methodology are public. Conversations are users’ private creative work and are never released, and neither are individual comparison records.

Comparison records contain no response text and no user identity. Each record notes the conversation and agent it came from, the two models compared, the timing and token count of each response, and the outcome.

Records are used only to compute the leaderboard, to manage sampling and to publish aggregate statistics about voters. They can be linked to an account internally for as long as the conversation exists, and are kept after a conversation or account is deleted.

### Independence

The leaderboard is run by Jenova:

- Providers do not pay to be listed.
- Providers cannot influence their placement or this methodology.
- Every model is sampled, paired and rated by the same automated process.

### Frequently Asked Questions

**Do users know which models they are comparing?**\
Not while they choose. Names and providers are hidden and positions are randomized, so a user who knows the model they selected cannot tell which side it is on. Afterwards, they can learn which model wrote the reply they kept, as with any other message, but never which model wrote the other.

**Where do the test prompts come from?**\
None are prepared in advance. Every comparison comes from a real user’s own conversation, and the user’s choice is the result.

**Can a model provider influence its rating?**\
Only through its model’s replies. Providers cannot submit models for private testing, and votes come from subscribers, at most five per user per day, in conversations whose content the provider does not control.

**Why are some popular models missing?**\
A model is included only if it is available on the platform, was released in the past six months, supports image input and has a context window of at least 500,000 tokens. It also needs 50 counted votes before it is listed, and 200 to stay listed once it is no longer eligible.

**Why does a model’s rating change when the model itself hasn’t changed?**\
Ratings are fit jointly, so every new vote, including votes between other models, slightly refines the whole scale. The changes are small for models with many votes.

**Does the chosen model take over the conversation?**\
No. Only the chosen reply comes from that model, and the user’s model selection stays the same for the following turns.

### Definitions

- **Agent:** an AI experience with its own instructions, setting and purpose, such as a roleplay game master or a civilization simulation.
- **World:** one continuous story that a user and an agent create together, where everything that happens carries forward, however long it grows.
- **Turn:** one user message and the AI’s reply to it.
- **Context:** the input a model receives for a reply: the agent’s instructions, the world’s established facts, relevant earlier passages, the recent conversation and the user’s message.
- **Comparison:** a turn on which two responses are generated from the same input and shown side by side.
- **User’s model:** the model the user has selected for the conversation.
- **Challenger:** the second model in a comparison.
- **Counted vote:** a comparison resolved by a choice after both responses finished and were viewed.
- **Elo rating:** a model’s strength on the Elo scale, computed from all counted votes with the Bradley–Terry model and centered at 1,000.
- **95% confidence interval:** the range of ratings consistent with the counted votes, estimated by resampling conversations.
- **Provisional rating:** the rating of a listed model with fewer than 150 counted votes, which may still change considerably.
- **Configuration:** a model and the reasoning level it runs at; each configuration is a separate leaderboard entry.
- **Eligible model:** a model that meets the requirements in [Inclusion](#inclusion) and can appear in new comparisons.
- **Reasoning level:** the reasoning effort or budget a model runs with, where the provider exposes this setting.
- **Time to first visible token (TTFT):** the time from sending a request to receiving the first visible answer text. Time spent on internal reasoning counts toward it, but reasoning output never counts as the first token.
