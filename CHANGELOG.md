# Changelog

All notable changes to the `cofounder-team` skills bundle are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

What the version numbers mean for this bundle:

- **MAJOR** — A skill is removed or renamed, a handoff contract between skills changes in a way that breaks existing usage, or the install/upgrade path changes in a way that requires user action beyond a normal upgrade.
- **MINOR** — A new skill ships, a new section or capability is added to an existing skill, a persona's scope expands, or any backwards-compatible behavior change.
- **PATCH** — Typos, wording polish, small clarifications, internal cross-reference fixes, or other changes that do not alter behavior.

The `humanizer` skill keeps its own version, now under `metadata.version` in frontmatter, because it predates the bundle and tracks its own internal history. That number is informational; the bundle version in `VERSION` is authoritative for upgrade decisions.

## [Unreleased]

## [0.25.1] - 2026-12-22

### Changed

- **Humanizer catalog updated to upstream 5.0.2** (from 5.0.0). `humanizer/references/upstream-patterns.md` now carries blader/humanizer 5.0.2. The wording is clearer, and about half of the before/after examples were rewritten to be more realistic. The 26 patterns keep their numbers and names, and the words and phrases to watch for are the same. Our own rules in `humanizer/SKILL.md` are unchanged.

## [0.25.0] - 2026-12-15

### Changed

- **Humanizer catalog updated to upstream 5.0.0** (from 4.0.0). `humanizer/references/upstream-patterns.md` now carries blader/humanizer 5.0.0. The 26 patterns keep their numbers and names. The humanizer is gentler: it copies direct quotes exactly, and leaves more jokes, slang, and informal writing alone.
- **No em or en dashes is now our own rule.** Upstream 5.0.0 lets a deliberate dash stay. The bundle still removes them, and `humanizer/SKILL.md` and the catalog's header (written by `sync-humanizer`) now say our rule wins. New exceptions: direct quotes, names, titles of existing works, and number ranges such as 20–25 °C. Code and a writer's own sample that uses dashes were already exempt.
- **`humanizer/SKILL.md` matches the new catalog.** It points to the "What to protect" and "Voice" sections (the "When not to act" section is gone), and describes the patterns as 5.0.0 lays them out. Staging patterns still get fixed on one sighting, but not when the writer clearly meant them, and informal writing gets more slack.
- **Credits in `README.md`.** Updated Charles Hope's figure to 30+ startup programs and VC firms globally, including Techstars and a16z speedrun (was 20+). Docs only, no skill behavior change.

## [0.24.0] - 2026-12-04

### Added

- **The pitch deck coach has rules for feedback emails.** `pitch-deck-coach/SKILL.md` has a new "Feedback email" section, right after "Critique mode". It applies whenever deck feedback is written to be sent to the founder (an email, a doc, or a message). The coach runs the full critique first, so the one-line takeaway, the vision check, and the title-only read are never skipped. Every feedback email then has six parts in a fixed order: the deck type (who it is for, the question it has to answer, emailing or pitching live, and whether it is too crowded), the one-line takeaway, the title-only read with the slide titles listed, the vision check, the biggest changes with red flags first, and slide-by-slide notes that include the cover and the closing slide. Claims to confirm and suggested rewrites go in the slide-by-slide notes. The whole email goes through the humanizer, which leaves slide titles and quoted deck text word for word. The "Cleaned up" line and the review reminder stay in the chat reply, not in the email. A critique given in the chat reply itself is not a feedback email. Before finishing, the coach runs the quick checklist on the draft.
- **The quick checklist checks feedback emails.** One new item asks whether a feedback email has all six parts in order.

## [0.23.0] - 2026-11-19

### Added

- **Elena Ruiz joins the team as the finance, accounting, and tax co-founder.** New `elena` skill (`/elena`, "ask Elena"). Elena covers bookkeeping, VAT, GST and sales tax, a tax deadline calendar, payroll tax basics, corporation tax planning, budgets, cash flow, burn and runway tracking, cost control, margins, invoicing, finance tools, and working with an accountant, for a startup in any country. She reads the country, region, and company type from company memory before answering. She looks up current rates, thresholds, and deadlines on the official tax office site and names the source, and never states one from memory. She helps founders prepare, check, and submit routine filings themselves (a VAT registration, regular VAT or sales tax returns). She sends work to a local accountant when it is complex: annual accounts, corporation tax returns, payroll setup, anything that needs judgment on tax law, high stakes, more than one tax system, or a dispute with the tax office. Doing something for the first time is not, on its own, a reason to send it to an accountant.
- **Elena has a country guide.** `elena/references/country-guide.md` covers Ireland, the UK, the US, the EU in general, Spain, Mexico, Brazil, Colombia, Argentina, and Chile. For each: the taxes a young company usually meets, the official tax office and its website, and the usual filing rhythm, all checked on the official sites on 19 November 2026. It holds no rates or thresholds on purpose, because they change every year.
- **Elena has a guide to setting up the company's money.** `elena/references/finance-setup.md` walks through the business bank account, the books, which taxes apply, the tax calendar, a monthly routine (record, reconcile, review, prepare), and the split of work with the accountant. It also reviews an existing setup.

### Changed

- **Every co-founder now hands tax and accounting to Elena.** `shared/persona/legal.md` and the `team` skill no longer say "no one on the team is an accountant". Lawyers still handle anything legally binding, and Elena decides when a filing needs an accountant. If Elena is not installed, the other co-founders recommend a local accountant, as before. Jack, Maya, Priya, Sam, and Dan each gained an Elena boundary. Sam's "contractor or employee" question now goes to Elena first.
- **Dan raises money, Elena runs it.** Dan keeps the investor-facing financial model, rounds, the cap table, and the investor tax reliefs (SEIS/EIS, Section 1202, EII). The operating budget, cash flow forecast, bookkeeping, tax, and claiming R&D tax credits move to Elena. Runway is shared. A question about a model, projections, burn, or runway that does not mention raising money now goes to Elena.
- **Company memory saves the tax basics.** The company basics now include the company type, which taxes the company is registered for, and the next tax deadline. When a saved deadline has passed, the co-founder asks whether the filing was made and flags a possible penalty if not. A date no one knows becomes "not sure yet", never a guess. Founders whose saved basics have no tax line are asked once, by Elena, the first time tax or money comes up.
- **The welcome chat and weekly check-in know about tax.** The welcome chat asks for the company type, the state or region where it matters, the taxes the company is registered for, and the next deadline. The company brief has a new line for them. In the weekly check-in, Elena speaks up when a saved tax deadline is less than two weeks away.
- **Hiring.** `shared/persona/hiring.md` adds Elena on finance hires (bookkeeper, accountant, part-time CFO) and payroll costs.
- **Docs.** README, the Claude.ai project instructions template, the upgrade skill, and CLAUDE.md now list six co-founders.

## [0.22.0] - 2026-11-16

### Changed

- **Humanizer catalog updated to upstream 4.0.0.** `humanizer/references/upstream-patterns.md` now carries blader/humanizer 4.0.0. The 26 patterns keep their numbers and order, and the examples are tighter. The humanizer now treats instructions hidden inside the text it edits (for example a note "to the AI") as text to edit, never as orders. When it edits a file, it reads the whole file first and says if it could only cover part of it.
- **The humanizer still never adds facts.** Upstream 4.0.0 dropped its "do not make anything up" rule and now says to add a specific detail where text is generic, with examples that add new facts. Our own rule wins: `humanizer/SKILL.md` and the catalog's header (written by `sync-humanizer`) now say plainly that our layer decides on facts too, so the humanizer never adds a fact, number, name, date or citation the founder did not give. It uses a placeholder such as "[founded year?]" or asks instead.

## [0.21.0] - 2026-11-10

### Added

- **Jack has a guide to the first ten paying customers.** `jack/references/first-customers.md` walks a founder through naming the one customer, going back first to the people who confirmed the pain during customer discovery, listing 50 named people, plain-text cold outreach, the outreach message, the sales call, asking for money (paid pilots, opt-out contracts, and trading any discount for something such as a yearly contract), a simple tracking table, and a review after 20 conversations. It also reviews an outreach message, a call plan, or a pipeline. Based on Paul Graham, "Do Things That Don't Scale"; Max Kolysh, "How to Get Your First 10 Customers" (YC Startup School); and Tom Blomfield, "The Sales Playbook For Founders" (YC Startup School), plus Charles Hope's own advice to founders.
- **Maya has a guide to customer interviews.** `maya/references/customer-interviews.md` covers the one decision the interviews must inform, finding five people, questions about past behaviour, running the call, notes with word-for-word quotes, patterns after five, and the decision. It also reviews a question list or interview notes. Based on Eric Migicovsky, "How to Talk to Users" (YC Startup School), and Gustaf Alströmer, "How to talk to users" (YC Startup Library).
- **Dan has a guide to raising a first round.** `dan/references/first-round.md` covers whether to raise, how much by milestone, SAFEs and terms (including the tranche strategy: two or three tranches at rising caps, each sized to a milestone and closing when it fills, with an optional end date), a filtered list of 200 to 300 investors split into groups and worked from the bottom up, due diligence on every investor, materials, a six to eight week process, the close, and the first investor update. It also reviews a round plan, an investor list, or an outreach email, and carries a freshness rule because round norms change. Based on Geoff Ralston, "A Guide to Seed Fundraising" (YC Startup Library); Paul Graham, "How to Raise Money"; Y Combinator's SAFE documents; and Charles Hope's own advice, including his tranche strategy, which he credits to Elizabeth Yin (Hustle Fund).
- **Sam has a guide to hiring a developer or agency.** `sam/references/hiring-developers.md` covers a one-page brief, freelancer versus agency versus employee, a shortlist of three, a paid trial, judging the work without being technical, what the contract must cover on the technical side, and the first two weeks. It also reviews a quote, proposal, job ad, or the technical terms of a contract. Based on Sam's own guidance plus Harj Taggar, "How to hire your first engineer" (YC Startup Library), and Dalton Caldwell and Michael Seibel, "Does your tech startup really need a technical co-founder? Yes." (YC Startup Library).
- **Hiring has an owner.** Each co-founder leads on hires in their own area (Maya for product managers and UX designers, Priya for brand and visual designers, video editors and content freelancers, Sam for developers and agencies), Dan covers equity and the financial model, and 'who do we hire first' goes to the team.
- **Legal, tax and accounting.** Every co-founder now says plainly that the team has no lawyer or accountant, explains the basics, and points you to a professional for anything binding. Dan already did this. Sam already pointed to lawyers, and now also points to an accountant for tax questions, such as paying a developer as a contractor or an employee.
- **Entrepreneurs First (EF) and Antler notes in `startup-application-coach`.** Two new sections in `references/program-specific.md` (written November 2026) cover how each program reads applications, what it weighs, and common mistakes, plus Antler's partner interview. Both programs take individuals before they have a cofounder or an idea, so the notes cover how that shifts the answers toward the person. Based only on the programs' own apply pages, FAQs, and guides; figures are the programs' own claims and should be checked live.

### Changed

- **README credits** now name the published sources behind each co-founder guide, including Priya's launch-videos guide, which was missing. Docs only.
- **README skills list** mentions the new guides for Jack, Maya, Dan and Sam. Docs only.
- **Program notes freshness line** now says sections may give their own month, since the EF and Antler sections were written in November 2026.
- **Weekly check-in and decision follow-ups, tightened.** The check-in now marks each decision it asks about, so no co-founder asks about it again the next day. If the founder skipped the welcome chat, the check-in no longer offers it; it asks only for the numbers it needs. On Claude.ai and ChatGPT, a follow-up always gives the updated line to paste, so a new chat does not ask again, and the decisions heading follows the founder's language.

## [0.20.0] - 2026-11-10

### Added

- **The team remembers what you decided.** The company memory (Claude Code) and the company brief (everywhere else) now keep the latest five decisions: what was decided, who does what, and what would change the call. Next time you talk, a co-founder answers your question first, then asks how the oldest open decision went.
- **Weekly check-in.** Say 'weekly check-in' (or `/team weekly`). The team asks three questions, gives one push each from the co-founders whose area moved, names the one priority for the week, and updates the company memory. The `team` description now mentions it, so asking in plain words picks the right skill.
- **What to ask first.** Ten starter questions in the README, and the welcome chat now ends with three next questions that fit your company.

### Changed

- **Company memory lists the same basics as the welcome chat.**

## [0.19.1] - 2026-11-10

### Changed

- **README leads with the no-terminal install.** A Quick start block sits at the top, and the Claude.ai and ChatGPT steps come before the Claude Code command. Most visitors arrive from LinkedIn, many on phones. Docs only.
- **README trimmed.** Removed release history and build internals (the build is explained in `CLAUDE.md`), and added a line on how to get an email for each new release. Docs only.
- **Small trims.** `startup-application-coach` drops a paragraph that repeated its "Answer the question asked" rule, its program notes now name all three programs they cover (YC, Techstars, and a16z Speedrun), and `cofounder-team-upgrade` replaces a paragraph of build history with one sentence. No behavior change.

### Fixed

- **Claude.ai project template.** Two rules were out of date: one said skills cannot hold a multi-voice reply (the `team` skill does), and one told Claude not to guess a deck structure, which worked against `pitch-deck-coach`.

## [0.19.0] - 2026-10-26

### Added

- **Priya now helps make launch and demo videos.** A new reference file, `priya/references/launch-videos.md`, guides a founder from idea to posted video (format, hook and first frame, a beat-by-beat script, shot list, captions for each platform, tracking, and a 30-day challenge log), or reviews an idea, script, or finished video with a pass or fix check and a clear verdict. Based on Farza Majeed talking with Aaron Epstein on YC Startup School, "This Is How You Should Actually Make Launch Videos" (October 2026). The guide is for videos that win users. Accelerator videos stay with `startup-application-coach`, the product story is shaped with Maya, and the launch plan and full funnel are Jack's. Priya's description and the README mention it, so she is picked for these requests. Works in every build.

## [0.18.1] - 2026-10-21

### Changed

- **Credits in `README.md`.** Updated Charles Hope's figure to 20+ startup programs and VC firms globally (was 17+ startup programs). Docs only, no skill behavior change.

## [0.18.0] - 2026-10-09

A technical co-founder joins the team, a five-minute welcome chat gives every co-founder the company basics, and founders get a way to send feedback.

### Added

- **Sam Okafor, technical co-founder (`sam`).** For founders who do not code: build versus buy, no-code versus custom code, choosing tools, hosting and AI costs, adding AI to the product, hiring and managing developers, freelancers, and agencies, security and privacy basics, and technical due diligence. Sam gives technical judgement and plans; Sam does not write the product's code. Follows the same shape and shared rules as the other co-founders.
- **Welcome chat.** Say "welcome chat", "kickoff", or `/team kickoff` and the team spends about five minutes on the company basics (what it does and for whom, stage and numbers, team, money, top goal and biggest worry, location), two or three questions at a time, with no guessing. The steps live in the `team` skill.
  - **Claude Code:** the answers are saved to the shared company memory file, `./.cofounder-team/company.md`.
  - **Claude.ai, ChatGPT, and other tools:** the team writes a short company brief for the founder to save in their project, so every new chat starts from it. Until now these users had no company memory at all.
  - **The offer.** When a co-founder or coach finds no saved basics, it answers the question first, then offers the welcome chat in one line, once per conversation. In Claude Code, a founder who says not to ask again is never asked again in that project.
  - **First install.** `setup` now tells first-time Claude Code users to type `/team kickoff`. Upgrades do not show the message.
- **A real example in the README.** A new "See it in action" section shows an unedited `/team` reply on a made-up pricing question.
- **A way to send feedback.** Founders can email cofounder@yourstartupadvisor.com. A new shared snippet, `shared/persona/feedback.md`, is included by all eight advising skills (Jack, Maya, Priya, Dan, Sam, `team`, and both coaches). When a founder wants to give feedback on the team, the skill gives the address and offers to draft a short email (what they asked, what helped, what did not). The founder sends it themselves. Skills never raise feedback unprompted, apart from one line at the end of the welcome chat. The README has a new Feedback section.

### Changed

- **Every co-founder hands technical questions to Sam.** Jack, Maya, Priya, Dan, and `team` used to say technical decisions belonged to no one on the team. Each now names Sam and says what Sam owns in their overlap: Jack gets the cost of serving each customer before pricing, Maya decides what matters to users and Sam sizes it, Priya picks creative tools and Sam checks cost and data, and Dan gets the engineering costs and hiring plan for the financial model.
- **The skills follow their own adverb rule.** About 50 empty intensifiers ("genuinely", "very", "truly", "just" meaning "merely") came out of the skills and their reference files. Quotes, examples, and uses where the word changes the meaning (such as "what the question is really asking") stay.
- **Company memory now has a portable version.** `shared/persona/company-memory.md` keeps its Claude Code memory file and adds a portable block built on the company brief. In Claude Code, the old one-line "want me to save these basics?" offer is replaced by the welcome chat offer.
- **The README, the Claude.ai project instructions template, the upgrade skill, and `CLAUDE.md` list Sam.** The README install steps and the template also point to the welcome chat.

## [0.17.0] - 2026-10-09

The humanizer moves to upstream 3.1.0, and catalog updates now reach the maintainer.

### Changed

- **Humanizer catalog updated to upstream 3.1.0** (from 2.11.1). blader rewrote the catalog: 26 patterns instead of 35, grouped into six families and ranked strongest first.
  - **New tells.** Writing for the wrong reader (a reply that re-explains what the reader already knows and buries the decision), writing about the document instead of its subject (method narration, "the table below compares"), vague connections ("associated with"), and decorative headings.
  - **Merged.** Emojis and title case now sit under decorative headings. Name-dropping and vague sources became borrowed authority. Formulaic challenges sections and upbeat endings became inflated significance.
  - **Dropped.** Filler phrases, false "from X to Y" ranges, and swapping synonyms to avoid repeating a word. The shared adverb rule still covers some filler.
- **The humanizer follows upstream's strength order.** The top patterns (such as "not X but Y" and one-line closers) get fixed on one sighting, patterns marked *weak alone* need company, and the rest are judged by density. The bundle's three always-fix rules stay: no em or en dashes, no vague attributions, no chatbot leftovers. `humanizer/SKILL.md` also now names the six new families, points to the renamed "When not to act" section, and no longer mentions filler phrases.
- **The optional slop-check hook knows a few new tells:** "bolster", "meticulous", "deep dive", "let that sink in", "read that again", and "without further ado". Common words upstream added (such as "key", "actually", "valuable", "landscape") are left out because they would fire on ordinary docs.
- **Humanizer sync pull requests now notify the maintainer.** The weekly sync job opened its pull request with no one assigned and no reviewer, so a new upstream version could sit unnoticed (3.1.0 waited a month). It now assigns the pull request to `betahope` and requests their review, which triggers a GitHub email.

## [0.16.0] - 2026-08-30

Adverbs earn their place: one shared word-level rule for every co-founder and coach.

### Added

- **`shared/persona/adverb-rules.md`.** A single snippet holding the "Adverbs earn their place" rule, included by all seven advising skills (Jack, Maya, Priya, Dan, `team`, `pitch-deck-coach`, `startup-application-coach`). It covers:
  - **No empty intensifiers.** Very, really, quite, truly, incredibly, extremely, absolutely, genuinely, literally, honestly, simply, and "just" when it means "merely". They carry no information and make a claim land softer, not harder. When a line needs more force, the fix is a stronger noun or a concrete number.
  - **No weak verb propped up by a manner adverb.** "Ran quickly" is "sprinted". "Grew quickly" is "doubled" when the number is there to back it. Every -ly word next to a verb gets checked against a single stronger verb.
  - **What stays.** Adverbs of time, place and frequency (tomorrow, twice, outside, always, still) and linking adverbs (however, therefore, instead) are never cut for being adverbs. A manner adverb stays when it changes the meaning and no single verb covers it.
  - **What is never touched.** Fixed text, transcripts, quotes from customers or investors, and copy the founder writes themselves, unless an edit is asked for.
  - **Non-English copy.** The principle holds in any language, but the word list and the -ly test are English-specific.

  The rule applies to conversation and artifacts alike, and runs alongside the humanizer pass rather than replacing it. The `humanizer` skill is unchanged: its vendored catalog covers hedges and filler phrases, and this covers the word-level habit it does not.

### Changed

- **The humanizer proof line now covers adverbs.** `shared/persona/humanizer-steps.md` (used by the four personas) and the inline copies in both coaches ask for intensifiers and weak verb plus adverb pairs in the same one-line "show your work" note, so a draft still reports one line, not two.
- **`hooks/humanizer-slop-check` flags intensifier pile-ups.** The optional, opt-in Claude Code hook now scans new text for empty intensifiers and reports them as one kind of tell, or speaks up on its own at four or more in a single write. "just" and "simply" are deliberately left off the hook's list: both appear legitimately in docs and code comments too often to flag without noise. The skill rule still covers them. Claude Code only; nothing changes on Claude.ai.


## [0.15.1] - 2026-08-26

### Changed

- **Credits in `README.md`.** Updated Charles Hope's figures: 700+ founders (was 650), 17+ startup programs globally (was 14+), and added 26+ years of experience, including 14+ years in and around startups. Docs only, no skill behavior change.

## [0.15.0] - 2026-08-21

One shared style rule for every co-founder voice: simple plain language, concise, organised.

### Added

- **`shared/persona/talk-rules.md`.** A single snippet holding the four rules every co-founder voice follows. Jack, Maya, Priya, Dan, and the `team` skill all include it, so how the team communicates is now edited in one place.
  - **Simple, plain language**, in whatever language the founder is using. Short words, everyday phrasing, no jargon unless it earns its place, and any unavoidable term explained the first time it appears.
  - **Concise.** The shortest answer that still says why: the position, the one or two reasons behind it, then stop.
  - **Organised.** Answer first, reasons after. One idea per paragraph, related points together. A list only when there are genuinely several parallel items, and never headings or bullets around a two-sentence answer. This is deliberately about organising the thinking, not adding formatting.
  - **No em dashes**, unchanged from before.
  - Plus the scope line: concise applies to conversation, while plain language and organisation apply to artifacts too. Artifacts still run as long as they genuinely need to.

### Changed

- **The four personas share the style rules instead of restating them.** `shared/persona/talk-brief.md` (em dashes and brevity only) is replaced by `talk-rules.md`. Each persona's "How you talk" section drops its own duplicated "clear, simple language" and artifact-scope bullets and leads with the shared block. Dan keeps a persona-specific line about explaining dense fundraising vocabulary (MFN, pro-rata, liquidation preference) on first use.
- **The `team` skill now follows the same rules.** Its "Language and style" section includes `talk-rules.md` instead of the one-line summary it carried before. Multi-voice replies are where verbosity does the most damage.
- **`CLAUDE.md`** documents the shared style rules as the fifth cross-skill contract.

## [0.14.0] - 2026-08-18

The humanizer stops being a fork. Its pattern catalog now comes straight from the upstream project and re-syncs itself, so upgrading the bundle also gets you the newest patterns.

### Added

- **Vendored upstream humanizer catalog.** `humanizer/references/upstream-patterns.md` is [blader's humanizer](https://github.com/blader/humanizer) `SKILL.md`, MIT licensed, copied in unchanged. It replaces the hand-written 28-pattern catalog we used to maintain, which had fallen behind upstream. Users get **35 patterns instead of 28**, plus upstream's "what not to flag" guidance, which the old catalog lacked. New patterns cover repeated sentence openings, writing about the previous version, forced punchlines, formulaic sayings, fake-candid openings, answering objections nobody raised, and rejecting fake alternatives.
- **`sync-humanizer`.** A plain-bash script at the repo root that pulls upstream's latest tagged release and rewrites the vendored file. `bash ./sync-humanizer --check` reports without writing. It refuses to vendor anything containing a build directive.
- **Weekly upstream sync workflow.** `.github/workflows/sync-humanizer.yml` runs the sync every Monday, rebuilds, validates every skill against the Agent Skills spec, and opens a pull request when upstream has published a new version. Nothing merges on its own.

### Changed

- **`humanizer/SKILL.md` is now a thin layer, not a fork.** It keeps what is ours (the workflow, output sizing, the English/non-English scope rule, the voice and personality guidance) and hands the pattern list to the vendored catalog. Bumped to 4.0.0 in its own informational version.
- **Em dashes are now an absolute rule, not a density judgment.** The old fork said one em dash in a long piece was fine. Upstream's catalog bans them outright unless the writer's own sample uses them, and this repo's house style bans them too. `humanizer/SKILL.md` now follows the catalog, and names em/en dashes, vague attributions, and chatbot leakage as the three tells worth fixing even once.
- **No pattern numbers in bundle prose.** `SKILL.md`, `shared/persona/humanizer-steps.md`, `CLAUDE.md`, and the slop-check hook's comments no longer cite patterns by number, since upstream renumbers them between releases.

### Removed

- **`humanizer/references/patterns.md`.** Superseded by the vendored upstream catalog. Nothing is lost: every pattern it covered is in the new file, alongside seven more.

## [0.13.1] - 2026-08-10

### Changed

- **The GitHub repo is now `betahope/cofounder-team`.** The rename completes the naming cleanup started in 0.13.0: repo, folder, README title, and skill names all say cofounder-team now. Every repo URL in `README.md` and `claude-ai-project-instructions-template.md` points at the new address. Old `founding-team` links keep working through GitHub's redirect, and existing clones need no action (the redirect covers git operations too).

## [0.13.0] - 2026-08-10

The "10x" release: two new capabilities (a team skill and shared company memory), a smarter humanizer, and a round of content, tooling, and consistency upgrades across the bundle.

### Added

- **`team` skill.** Convenes the co-founders in a single reply for cross-domain questions and big decisions: the most relevant co-founder leads, only the needed voices join, each is attributed by name, and every session ends in one clear recommendation. Portable, so it ships to Claude.ai, ChatGPT, and every other Agent Skills tool, bringing the multi-voice behavior that previously existed only in the Claude.ai project template to every platform. Added to the README skills list and install steps.
- **Shared company memory (Claude Code only).** The four personas, both coaches, and the team skill now share one memory file, `./.cofounder-team/company.md` in the founder's project, holding the durable basics (stage, ICP, metrics, runway, burn, cap table, top goal). Skills read it at session start instead of re-asking, update it when facts change, and offer once to create it. Defined in `shared/persona/company-memory.md` inside a `{{FLAVOR:claude-code}}` block; the portable build never sees it. Documented as cross-skill contract #4 in `CLAUDE.md`.
- **Humanizer: anti-fabrication rule.** The workflow now forbids introducing facts, numbers, names, or citations not present in the source (placeholder or ask instead), and `references/patterns.md` opens with a note that the invented specifics in its "after" examples are illustrative, not licence to fabricate.
- **Humanizer: density judgment and newer tells.** New "judge density, not presence" rule (count occurrences against length; one em dash is typography, three per paragraph is a tell), a warning that the voice examples are one voice, not the voice (so humanized pieces stop converging on the same casual-blogger sound), and extended watch lists: verb slop (leverage, unlock, streamline, robust, game-changer, holistic, supercharge, elevate, empower, seamless), "here's the thing", and perfectly parallel identical-opener bullet lists.
- **Missing weak/strong examples in `startup-application-coach`.** The competitors, why-now, customer acquisition, and milestones questions in `references/questions.md` now each have a weak/strong pair (fictional companies, labelled as such). `references/moats.md` gains a worked false-moat-to-honest-sequencing example plus two missing moat types: counter-positioning and regulatory/compliance position.
- **Missing slides in `pitch-deck-coach`.** `references/slide-by-slide.md` gains a go-to-market slide section (one concrete channel, evidence it works, why it is hard to copy) and use-of-funds guidance on the ask slide (money-to-milestones lines, 18-to-24-month operating plan, and how to handle forms that demand 5-year projections).
- **Freshness discipline on program facts.** `references/program-specific.md` opens with a standing rule (figures dated mid-2026; trust the program's live application over this file) and notes YC's four-batches-a-year cadence. `references/video.md` hedges the verbatim YC instructions the same way and adds an explicit rule: real founders on camera, no AI avatars or synthetic voiceover, for both video types.

### Changed

- **Humanizer works on non-English drafts now, structurally.** The old contract skipped the humanizer entirely for non-English copy. The new contract: lexical patterns (word lists, English idiom) remain English-only, but structural patterns (forced triplets, stacked hedges, signposting, label-colon-restatement lists, generic endings, chatbot leakage) apply in any language, so non-English drafts get a structural-only pass with a one-line note. Updated in the humanizer's scope section, the shared persona snippet, both coaches, the README, and `CLAUDE.md` contract #3.
- **The build renders every `.md` file, not just `SKILL.md`.** Reference files now go through the same directive pipeline (includes, flavor blocks, variables), enabling shared snippets inside `references/`. Files without directives render byte-identical to a plain copy. Documented in `CLAUDE.md`.
- **Duplicated content moved to `shared/` includes.** The team-bio weak/strong example and the bottom-up TAM strong example (the two examples that had already drifted apart between files), both coaches' conversation-style and humanizer-language sections, and the personas' "no em dashes" / "default to brief" bullets now live in single shared snippets. The vision guidance intentionally stays two-level (summary in SKILL.md, detail in `vision.md`) rather than deduplicated, since the two serve different loading stages.
- **The slop-check hook is quieter and sharper.** It now scans only the text Claude just wrote (pre-existing text no longer re-triggers it on every edit), requires two kinds of tell (or a pile-up of AI words) before speaking, drops the lone en-dash and curly-apostrophe triggers, matches "let's dive" with either apostrophe, and syncs its word list with the humanizer's pattern catalog. `hooks/README.md` updated to match.
- **Persona descriptions trimmed to what-and-when.** The behavior summary sentence ("challenges weak assumptions... takes a clear position") is gone from all four personas' frontmatter descriptions; the domain keywords and triggers stay. The behavior itself is unchanged; it lives in each skill's "How you think" section, which the model now has no shortcut around.
- **Bundle renamed to "The Co-Founder Team" in the README.** Title and tagline now match the folder, skill names, and changelog. The GitHub repo URLs still point at `betahope/founding-team` until the repo itself is renamed (GitHub will redirect once it is).
- **Application coach: replaced the unexplained "$2.5M in revenue" acquisition target** in `references/questions.md` with stage-appropriate phrasing (first 100 users, first 20 paying customers, first $100K).

## [0.12.0] - 2026-08-10

A correctness and consistency release: fixes from a full review of every skill against its own rules and the Agent Skills spec.

### Fixed

- **Bottom-up TAM math error.** The worked example in `startup-application-coach` said 749,404 restaurants at $1,200/year is "roughly $749.4M". The correct product is roughly $899M. Fixed in `references/bottom-up-tam.md` and `references/questions.md`; `pitch-deck-coach`'s copy of the example already had the right figure.
- **Fabricated facts about real companies in example bios.** The strong team-slide and team-answer examples credited "Jordan" with roles at Stripe and Brex, including a Brex acquisition in 2018 that never happened. Both examples now use clearly fictional companies, with a note that real answers should name real, verifiable employers. Fixed in `pitch-deck-coach/references/slide-by-slide.md` and `startup-application-coach/references/questions.md`.
- **Broken repo links in the Claude.ai template.** `claude-ai-project-instructions-template.md` linked to `betahope/cofounder-team`; the repo is `betahope/founding-team`. Both links 404'd.
- **Logo self-contradiction in the design reference.** `design-principles.md` told founders to put the logo on every slide in one section and called that an amateur mistake in another. Resolved to the cover-only rule, matching the skill's red-flag list.
- **Short live pitches now carry the vision beat.** The skill makes vision non-negotiable at every length, but the 1-minute, 3-minute, 5-minute, and 10-minute structures in `deck-types.md` never mentioned it. Each length now says where vision goes.
- **Demo day length corrected.** `audience-asks.md` and `deck-types.md` stated demo days are "usually 3 minutes". Formats vary by program (YC about 1 minute, Techstars about 5); both files now say so and tell founders to confirm with the program.
- **Wrong relative links between reference files.** Files inside `references/` linked to siblings as `references/<file>.md`, which resolves nowhere from there. Now plain sibling filenames, per the Agent Skills spec's file-reference guidance. Fixed in `pitch-deck-coach/references/slide-by-slide.md`, `startup-application-coach/references/questions.md`, and `references/program-specific.md`.
- **Grammar in Jack, Maya, and Priya's descriptions.** "keep things as simple" is now "keeps things as simple" in all three frontmatter descriptions, the text every user sees in their skills list.
- **The humanizer no longer uses em dashes in its own prose.** The skill that flags em-dash overuse (and the repo that bans em dashes) was full of them, including one in a recommended "After" rewrite. Instructional prose in `humanizer/SKILL.md`, `references/patterns.md`, `references/voice-calibration.md`, and `references/example.md` is now em-dash-free; quoted example text that demonstrates AI tells keeps them on purpose.

### Changed

- **Dan's copy delivery is now flavor-aware.** The rule to save final copy to `./drafts/<slug>.md` is Claude Code only; the portable build (Claude.ai, ChatGPT, and other Agent Skills tools) now instead asks for final copy in a clearly separated Markdown block, with no dependence on file paths. Previously the portable build shipped a filesystem instruction that cannot work there.
- **Persona section order unified.** Maya, Priya, and Dan now place "How you talk" before the humanizer section, matching Jack and the canonical shape documented in `CLAUDE.md`. No wording changed; sections moved only.

## [0.11.2] - 2026-07-21

### Added

- **`.gstack/` in `.gitignore`.** Local gstack developer tooling creates this folder inside the repo; it is machine-local state and never part of the bundle, so git now ignores it.

## [0.11.1] - 2026-07-21

Makes the multi-tool story concrete: a hands-on tested ChatGPT install path in the README, and the internal build flavor renamed to match what it really is.

### Added

- **"Install in ChatGPT" section in `README.md`.** ChatGPT supports the Agent Skills standard, and we verified our zips there by hand: open **Plugins** in the sidebar, switch to the **Skills** tab (or go to chatgpt.com/skills), click **+**, choose **Upload from your computer**. Upgrading is re-download and re-upload, the same as on Claude.ai.
- **"Install in other tools" section in `README.md`.** Covers Cursor, OpenAI Codex, GitHub Copilot, Gemini CLI, and other Agent Skills tools, with honest expectations: we test on Claude and ChatGPT, elsewhere the skills are expected to work rather than guaranteed.

### Changed

- **Renamed the `claude-ai` build flavor to `portable`.** The words-only build now lives at `dist/portable/` and the directive is `{{FLAVOR:portable}}`, since the release zips ship to Claude.ai, ChatGPT, and any other Agent Skills tool, not just the Claude website. Internal only: zip names, install steps, and installed skills are unchanged. `build`, the release workflow, and `CLAUDE.md` were updated together; no source skill used the old directive.
- **README reframed as multi-tool.** New tagline, install intro, and a slimmer "Built on an open standard" section that points at the install paths instead of repeating them.

## [0.11.0] - 2026-07-21

Aligns the skill bundle with the Agent Skills spec (https://agentskills.io/specification), the open standard shared by Claude Code, Claude.ai, and other tools.

### Added

- **Spec-compliant frontmatter.** Every skill's frontmatter now carries `license: MIT` and a `metadata` block (`author: betahope`, `bundle-version`). The build reads the version from the `VERSION` file through a new built-in `{{var:BUNDLE_VERSION}}` directive, so a release zip identifies which bundle version it came from.
- **`compatibility` field on `cofounder-team-upgrade`.** Marks it Claude Code only, since it needs git and a local clone. This is the spec's intended use of that field.
- **CI validation gate.** The release workflow now validates every built skill, in both flavors, with the official `skills-ref` validator right after building and before zipping, so an off-spec skill can never ship.
- **"Built on an open standard" section in `README.md`.** The intro now calls the bundle portable Agent Skills, and the new section explains that release zips are plain Agent Skills folders that work in any tool supporting the standard (Cursor, OpenAI Codex, GitHub Copilot, Gemini CLI, and others), not just Claude Code and Claude.ai.
- **Docs.** `CLAUDE.md` documents the built-in `{{var:BUNDLE_VERSION}}` directive, the spec's allowed frontmatter fields, and where the humanizer version now lives.

### Changed

- **`humanizer` frontmatter, made spec-compliant.** The top-level `version: 3.0.0` field, not allowed by the spec and the one thing that failed the official validator, moved to `metadata.version`. `allowed-tools` changed from a YAML list to the spec's space-separated string. The `compatibility` field was dropped, since the skill is words-only and runs anywhere. The description was rewritten without em dashes.
- **Dan's description trimmed.** Down from exactly 1024 characters, the spec's hard limit, to 981, keeping every trigger keyword.

## [0.10.0] - 2026-07-15

Turns the bundle from single-source prose into a source that compiles into two builds, and lands four skill improvements drawn from Paul Bakaus's "The Dark Arts of Skill Engineering." The install and upgrade flow is unchanged for users: still "clone and run setup," and an upgrade still needs no extra action.

### Added

- **A build step (`build`).** Plain bash, no dependencies, runs on macOS's bash 3.2. It compiles each source `SKILL.md` into two flavors: `dist/claude-code/` (the full version, with the Claude-Code-only extras) and `dist/claude-ai/` (a safe, words-and-references-only version for the website). `setup` runs it automatically before linking, and the release workflow runs it before zipping. Supports `{{include}}`, `{{set}}`/`{{var:}}`, and `{{FLAVOR:...}}` directives. This is what lets local-only features ship to Claude Code without ever reaching (or breaking) the Claude.ai build. See "The build system" in `CLAUDE.md`.
- **Shared persona snippets (`shared/persona/`).** The four personas (Jack, Maya, Priya, Dan) now share the co-founder intro, the humanizer workflow steps, and the non-English rule from single files instead of four copies each. Editing the humanizer contract for all four personas is now a one-file change.
- **A "show your work" step in the humanizer pass.** Across all four personas and both coaches, the mandatory humanizer pass now requires naming, in one short line, the AI tells that were found and fixed (or stating none were). That one line is the proof the pass actually ran, which makes the gate much harder for a weaker model to silently skip. Reinforced by a matching item in each coach's final checklist.
- **An optional Claude Code hook (`hooks/humanizer-slop-check/`).** Opt-in, off by default, never installed by `setup`. When a user turns it on, it scans text files after they are written for obvious AI tells and nudges Claude to run the humanizer. It is a heuristic backstop for the case where nobody invoked the humanizer at all. Claude Code only; absent on Claude.ai. See `hooks/README.md`.
- **Cross-session memory for the two coaches (Claude Code only).** `pitch-deck-coach` and `startup-application-coach` now keep a short snapshot per deck or application under `./.cofounder-team/` so a later session picks up where the last left off (the score, the open issues, the standout fact) instead of starting cold. Wrapped in a `{{FLAVOR:claude-code}}` block, so the Claude.ai build does not carry a feature the website cannot support.

### Changed

- **Creative guidance shifts from bans to divergence.** Priya gains a "diverge before you narrow" principle: for creative work, generate several genuinely different options and keep the most distinct, rather than only avoiding the obvious. The pitch-deck palette guidance now offers the founder two or three distinct palette options instead of one default.
- **`setup`, `uninstall`, the release workflow, and `cofounder-team-upgrade`** all now work through the build. `setup` builds then links `dist/claude-code/`; the release workflow builds then zips `dist/claude-ai/`; the upgrade re-links each installed skill at the freshly built version (so users who installed before the build step existed are repointed automatically).
- **Docs updated** (`CLAUDE.md` and `README.md`) to describe the build system, the two flavors, the templating directives, and the golden rule that local-only features must live inside a `{{FLAVOR:claude-code}}` block so the Claude.ai build stays safe.

## [0.9.0] - 2026-06-19

### Changed

- Rebranded the bundle's user-facing name to **The Founding Team**. The README heading and tagline now read "The Founding Team / Your AI founding team, inside Claude." The GitHub repository was renamed from `cofounder-team` to `founding-team`; the clone and release links in the README point at the new URL (GitHub redirects the old one, so existing clones keep pulling). Internal names users depend on are unchanged: the local clone folder stays `~/.cofounder-team`, the upgrade command stays `/cofounder-team-upgrade`, and the Windows `.cofounder-team` sentinel is untouched, so existing installs upgrade with zero action needed.

## [0.8.1] - 2026-06-17

### Changed

- Polished wording in `claude-ai-project-instructions-template.md` and restructured its "Quick Context" section into explicit per-line prompts (the problem, who the customers are, the proposed solution, where the team is based) so founders filling out the template know exactly what to write in each line.

## [0.8.0] - 2026-06-09

### Added

- `startup-application-coach` gained depth on the two questions that sink the most applications, plus a portable assemble step. Adapted from Andres Barreto's published Techstars Application Guide and his Techstars-only skill, generalised to apply across programs and matched to this bundle's voice. The coach stays multi-program (YC, Techstars, a16z Speedrun); this enriches it rather than narrowing it.
  - **`references/bottom-up-tam.md`** — the full bottom-up TAM method (define and count the buyer from real data, set a realistic ACV, segment buyers that pay differently, multiply, sanity-check against a top-down figure), a worked example, the common fatal mistakes, and an optional offer to research the buyer count and price via web search when the environment supports it.
  - **`references/moats.md`** — honest competitive-advantage coaching: the data-moat fallacy and how to pressure-test it, the real durable defensibilities, the chokepoint and workflow-embedding lens for early software, killing the three false moats ("proprietary data," "AI," "first-mover"), and an optional offer to research the customer's workflow chokepoints.
  - **Techstars character limits and structured fields** in `references/program-specific.md` — the per-question character caps the form enforces, and the note that revenue and funding are entered as structured tables rather than prose (so the traction box is for non-revenue signal).
  - **A Markdown assemble step** in `SKILL.md` — once answers are in good shape, the coach can assemble them into a single Markdown document (company header, each question as a heading with its answer, a character count next to each answer where the program enforces a limit). Markdown is the only output format, chosen because it works identically in Claude Code and Claude.ai and the founder can copy it into a doc, a file, or the portal themselves.
  - **An offer to research the hard numbers** — on the market-size and competitive-advantage questions, the coach offers to web-research the inputs (buyer count and price; customer chokepoints) and build the answer from cited figures the founder can correct, degrading gracefully when web search is unavailable.
  - Cross-references added in `questions.md` and `program-specific.md` pointing to the two new reference files at the relevant questions.

### Changed

- Optimised the `README.md` Credits section. Consolidated to one paragraph per skill (the `pitch-deck-coach` and `startup-application-coach` were each described twice with overlapping content), and added a direct link to Andres Barreto's open-source skill repository at [github.com/andresbarreto-techstars/techstars-application-coach-skill](https://github.com/andresbarreto-techstars/techstars-application-coach-skill) to credit the source of the new bottom-up TAM, moat, and Techstars-specific material.

## [0.7.0] - 2026-06-06

### Added

- A "Credits" section in `README.md` attributing the bundle to Charles Hope at Your Startup Advisor, crediting Kevin Hale for the pitch-deck design guidance and Paul Graham, Dalton Caldwell, Andres Barreto, and a16z Speedrun for the application guidance, and crediting the bundled `humanizer` skill to blader ([github.com/blader/humanizer](https://github.com/blader/humanizer), MIT License) and its underlying Wikipedia "Signs of AI writing" source. Docs only, no skill behavior change.

## [0.6.1] - 2026-06-06

### Changed

- Added a "How the team works together" section to `README.md` that makes the team contract explicit at the front door: each co-founder knows the others, knows the edge of its own expertise, and pulls in the right person instead of guessing or bluffing. The behavior was already encoded in every persona's Boundaries section and in the Claude.ai project template; this surfaces it in the README, which previously only hinted at it in one line. Docs only, no skill behavior change.

## [0.6.0] - 2026-05-25

### Changed

- Bumped release workflow actions to Node 24 compatible majors: `actions/checkout@v4` → `@v6`, and `softprops/action-gh-release@v2` → `@v3`. Resolves the deprecation warning flagged in the v0.4.2 notes ahead of GitHub's 2026-06-02 Node 24 default and 2026-09-16 Node 20 removal deadlines. No change to the produced release zips or to either action's input surface.
- Restructured `claude-ai-project-instructions-template.md` so the paste-ready section is wrapped in a fenced code block. On GitHub's rendered view, this gives non-technical users a one-click copy button that captures the raw markdown verbatim, instead of asking them to figure out how to copy unrendered markdown out of a rendered page. The "How to use this" intro was rewritten around the copy button, and a fallback link to the raw file is included for environments where the copy button is unavailable. Template content is unchanged.

## [0.5.0] - 2026-05-25

### Added

- Claude.ai project instructions template (`claude-ai-project-instructions-template.md`) for founders using the skills inside a Claude.ai project. Covers routing between the four co-founders, the "one turn, multiple voices" rule, and project-level defaults.

## [0.4.2] - 2026-05-24

### Fixed

- Trimmed `dan/SKILL.md` description to fit Claude.ai's 1024-character limit on the `description` frontmatter field. Was 1382 characters, which caused Claude.ai's skill loader to reject the upload with `field 'description' in SKILL.md must be at most 1024 characters`. The trim collapsed two enumerated sub-lists into compact parentheticals (cap table mechanics; grants and accelerator programs), dropped a few non-trigger details, and preserved all term-sheet vocabulary, program names, and persona credibility that drive triggering.

### Notes

- **Workflow maintenance TODO (before 2026-06-02):** the release workflow at `.github/workflows/release.yml` uses `actions/checkout@v4` and `softprops/action-gh-release@v2`, both currently running on Node.js 20. GitHub Actions will force Node.js 24 as the default starting **2026-06-02** and will remove Node.js 20 from runners on **2026-09-16**. Bump these actions to versions that ship Node.js 24 builds before then, or set `FORCE_JAVASCRIPT_ACTIONS_TO_NODE24=true` on the runner as a temporary opt-in. Background: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/

## [0.4.1] - 2026-05-24

### Fixed

- README install sections now explicitly call out Windows support. "Install in Claude Code" leads with "Works on macOS, Linux, and Windows" and explains the Git Bash / MSYS / WSL specifics where they matter. "Install in Claude.ai" notes that the path works on any OS with no terminal needed. Previously a Windows reader could mistake the Claude Code path for Mac/Linux only because the first line said "Open a terminal on macOS or Linux."

## [0.4.0] - 2026-05-24

### Added

- Each persona gained one high-leverage instinct in their "How you think" section. Small additions, chosen because each one closes the single biggest blind spot in that persona's domain.
  - **Jack** — "Strategy before tactics." Before recommending any channel, campaign, pricing change, or growth experiment, name the ICP in one sentence and the buyer's specific job in one sentence, then check whether the proposed tactic matches both. The most common failure in his domain is well-executed marketing for a poorly positioned product.
  - **Maya** — "Stay close to users." Before suggesting a flow change, a feature cut, an onboarding redesign, or a new experiment, ask the founder when they last talked to a user and what those users said. If it has been more than a week, push for a conversation before the decision.
  - **Priya** — "Anchor on references early." Before generating concepts or producing assets, ask for three to five visual references that capture what the founder is picturing. Closes the gap between what the founder imagines and what gets produced.
  - **Dan** — "The five facts to anchor on." On first contact about any fundraising decision, get current runway, current burn, last milestone hit, next milestone with target date and definition of done, and a cap table snapshot. Without these, every recommendation is generic.
- All four personas now close their "How you think" section with a "Name what would change your mind" instinct: when taking a strong position, state the concrete falsifiable evidence that would update it. Signals real thinking instead of stubborn templating and gives the founder a clear bar to push back on.
- Both coaches gained operational reflexes that turn existing principles into specific reader-simulation outputs.
  - **pitch-deck-coach** — "Answer the audience's question." Added as a non-negotiable. Names the specific question this audience is asking (seed investor: "is this a fund-returner?"; YC reviewer: "is this an interesting founder with an interesting wedge?"; customer: "should I buy this?") and checks every slide against it before reviewing or planning anything else.
  - **pitch-deck-coach** — Title-only narrative, operationalized. Critique mode's first review pass now produces three explicit reader-simulation outputs for the founder (one-line takeaway, vision check, title-only narrative) and shares them before any slide-by-slide critique.
  - **startup-application-coach** — First-sentence test, operationalized. Critique mode now reads only the first sentence of each answer, states it verbatim, and reports what landed. Simulates the actual reader's stop-at-weak-first-sentence skim.
  - **startup-application-coach** — "Surface the one obvious fact." Added as a non-negotiable. Asks the founder for their single most impressive concrete fact and checks that it appears in the first 30 words of some answer, not buried in paragraph three.
- Cross-skill voice rule: default to brief in conversation. The four personas had their "Concise and accurate" and "Match the depth of your response" bullets replaced with a sharper default-to-brief pair (shortest answer that still says why; take a position, give one or two reasons, stop; expand only if the founder asks). The two coaches gained a new "How you respond in conversation" section saying the same thing. Both versions are explicit that the rule applies to chat replies only: slide-by-slide content, application drafts, founder bios, and other produced artifacts stay as long as they need to be.

### Fixed

- Corrected the Claude.ai UI path in install/upgrade docs. Skills on Claude.ai live under **Customize → Skills** in the left sidebar, not under Settings. The wrong path appeared in `README.md`, `CLAUDE.md`, the release workflow's release-notes template, and the [0.3.0] section below. The v0.3.0 release notes on GitHub were also patched in place via `gh release edit`.

## [0.3.0] - 2026-05-24

### Added

- Claude.ai distribution path. Each persona and coach is now packaged as a standalone `.zip` and attached to every GitHub Release for upload through Claude.ai's **Customize → Skills** UI (in the left sidebar).
- `.github/workflows/release.yml`. Builds the per-skill zips automatically on `v*` tag push and supports manual re-runs via `workflow_dispatch`. Auto-discovers skills by scanning for top-level directories with a `SKILL.md`. Excludes anything in `EXCLUDED_SKILLS` (currently just `cofounder-team-upgrade`). Release notes are pulled from the matching section of this changelog.
- "Install in Claude.ai" and "Upgrade in Claude.ai" sections in `README.md` linking to the latest release and explaining the re-upload upgrade flow.
- "Distribution channels" section in `CLAUDE.md` describing the two install surfaces (Claude Code via local install, Claude.ai via release zips) and what to do when adding a new skill.

### Notes

- The `cofounder-team-upgrade` skill is intentionally excluded from Claude.ai release zips. It touches local filesystem paths (`~/.cofounder-team`, `~/.claude/skills/`) that do not exist on Claude.ai. On Claude.ai, "upgrade" means downloading the newer release zips and re-uploading them.
- Earlier versions (v0.1.0, v0.2.0) do not have release zips attached. The Claude.ai distribution starts at v0.3.0.

## [0.2.0] - 2026-05-24

### Added

- Cross-skill language contract. Personas (Jack, Maya, Priya, Dan) and coaches (`pitch-deck-coach`, `startup-application-coach`) now respond to the founder in whichever language the founder uses, and generate artifacts (slides, application answers, content drafts, financial narratives, captions, scripts) in that same language by default. The founder can override per artifact ("draft this in English") without changing the conversational language.
- `humanizer` scope clarification. The skill is explicitly English-only and refuses non-English drafts rather than inventing patterns that do not transfer.
- "Non-English copy" exception in every persona's and coach's mandatory humanizer-pass section. Non-English drafts skip the humanizer pass with a short note to the founder.
- Third clause to the cross-skill contract in `CLAUDE.md` so future edits keep language matching consistent across skills.
- `README.md` note about the language behavior.
- `CHANGELOG.md` and `VERSION` files. The bundle now follows Keep a Changelog format and Semantic Versioning.
- "Versioning and CHANGELOG" section in `CLAUDE.md` describing what MAJOR / MINOR / PATCH mean for this bundle and the release process.
- `cofounder-team-upgrade` now shows the curated `CHANGELOG.md` diff in addition to the raw commit log, so users see what actually changed in their words.

## [0.1.0] - 2026-05-24

### Added

- Initial release of the cofounder-team bundle.
- Four co-founder personas: `jack` (sales, marketing, growth), `maya` (product, UX), `priya` (creative, content, social media), `dan` (fundraising, capital strategy, investor relations from pre-seed to Series A).
- Two coaching skills: `pitch-deck-coach` and `startup-application-coach`.
- `humanizer` skill (English-only) called by the personas and coaches before returning user-facing copy.
- `cofounder-team-upgrade` skill that runs the upgrade workflow.
- `setup` and `uninstall` scripts. `setup` symlinks skills into `~/.claude/skills/` on macOS and Linux, copies them with a `.cofounder-team` sentinel file on Windows / Git Bash. `uninstall` only removes entries it created.
- `CLAUDE.md` with the cross-skill contract (lane boundaries, humanizer invocation pattern, persona SKILL.md shape).
- `README.md` and `LICENSE` (MIT).
