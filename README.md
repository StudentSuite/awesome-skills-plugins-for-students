<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./logo-lockup-dark.svg">
  <img src="./logo-lockup.svg" alt="Awesome Skills & Plugins for Students" width="440">
</picture>

# Awesome Skills & Plugins for Students

**A curated list of AI coding agent skills & plugins built for students.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
![Skills](https://img.shields.io/badge/skills-210-blue)
![Plugins](https://img.shields.io/badge/plugins-31-purple)
[![Changelog](https://img.shields.io/badge/changelog-v1.1.0-lightgrey.svg)](CHANGELOG.md)
![Claude Code](https://img.shields.io/badge/Claude%20Code-%E2%9C%93-orange)
![Cursor](https://img.shields.io/badge/Cursor-%E2%9C%93-1e90ff)
![Copilot](https://img.shields.io/badge/Copilot-%E2%9C%93-2ea043)
![Gemini CLI](https://img.shields.io/badge/Gemini%20CLI-%E2%9C%93-4285f4)

</div>

---

Skills and plugins that run inside your AI coding agent (**Claude Code, Cursor, GitHub Copilot, or Gemini CLI**) to help with IB/IGCSE coursework, exam prep, academic writing, STEM problems, CS projects, and college applications. Every entry links out to its own repo; nothing is hosted here.

> Within each section, entries are ordered alphabetically. See the [Quality Standards](#quality-standards) for what earns a spot.
>
> A 🔑 marks entries that need a paid API key or a separate account before they work, beyond a local agent install.
>
> A 🌐 marks entries that always call out to a live external service (a search index, a public dataset API, a domain registry) to do their job, so they won't work fully offline, even though they don't need a paid key or account like a 🔑 entry does.
>
> None of the entries below need browser automation or full computer-use access beyond a standard local agent install. If you add one that does, note it in your PR so we can introduce a marker for it.
>
> Every [Plugins](#plugins) entry also carries a sub-area glyph in its trailing tag: 📋 Study & Productivity, 🔎 Research, 📝 Note-Taking, 💼 Career, or ⚙️ General-Purpose. See that section's intro for what each covers.
>
> Maintained by [StudentSuite](https://github.com/StudentSuite) &middot; [Report a broken link](https://github.com/StudentSuite/awesome-skills-plugins-for-students/issues/new/choose) &middot; [Changelog](CHANGELOG.md) &middot; [Discussions](https://github.com/StudentSuite/awesome-skills-plugins-for-students/discussions)
>
> Written your own skill or plugin? Post it in [Show and tell](https://github.com/StudentSuite/awesome-skills-plugins-for-students/discussions/categories/show-and-tell) — a maintainer can turn it into a list entry from there.

---

## Install a bundle in one command

Install a themed bundle of skills into Claude Code with one command, via the
[Claude Code plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces) —
no cloning or hand-copying files:

```sh
claude plugin marketplace add StudentSuite/awesome-skills-plugins-for-students
claude plugin install ib-igcse-bundle
```

Swap `ib-igcse-bundle` for any bundle below, or install one entry on its own
by its slug in [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json)
(e.g. `claude plugin install jakedahn-pomodoro`).

| Bundle | Skills | Install |
| --- | :-: | --- |
| IB & IGCSE Coursework | 11 | `claude plugin install ib-igcse-bundle` |
| Study & Productivity | 31 | `claude plugin install study-productivity-bundle` |
| Coding & CS Education | 37 | `claude plugin install coding-cs-bundle` |
| STEM Subjects | 27 | `claude plugin install stem-bundle` |
| Writing & Humanities | 29 | `claude plugin install writing-humanities-bundle` |
| Language Learning | 20 | `claude plugin install language-learning-bundle` |
| College Applications & Career | 26 | `claude plugin install college-career-bundle` |
| Google Workspace for Students | 21 | `claude plugin install google-workspace-bundle`¹ |

Every 🔑 entry (needs a paid API key or separate account) is excluded from
every bundle by design, so a default bundle install never silently expects
one — install those individually if you want them.

¹ This bundle spans three separately-authenticated tools, not one coherent
toolset: the official `googleworkspace/cli` **gws-\*** skills, the unrelated
`openclaw/gogcli` **gog-\*** skills, and the independent, unofficial
`omriariav/workspace-cli` **gws-groups** skill. Installing the bundle pulls
in all three at once, but each still needs its own separate install/OAuth
setup before it works — see the [Google Workspace for
Students](#google-workspace-for-students) section intro for the full
breakdown.

This covers Claude Code specifically: Cursor, Copilot, and Gemini CLI don't
have an equivalent one-command bundle mechanism today (see
[Compatibility Paths](#compatibility-paths) below), so for those, install
individual skills by hand at the paths listed there. `.claude-plugin/marketplace.json`
and `bundles/` are generated from `data/skills.json` / `data/plugins.json` by
`scripts/generate-marketplace.mjs`, the same way README.md's catalogue is —
see [CONTRIBUTING.md](CONTRIBUTING.md#install-bundles) for how it's kept in sync.

---

## Table of Contents

| | Section | Count |
| :-: | --- | :-: |
| 📚 | [IB & IGCSE Coursework](#ib--igcse-coursework) | 11 skills |
| 🗂️ | [Study & Productivity](#study--productivity) | 36 skills |
| 💻 | [Coding & CS Education](#coding--cs-education) | 37 skills |
| 🔬 | [STEM Subjects](#stem-subjects) | 30 skills |
| ✍️ | [Writing & Humanities](#writing--humanities) | 29 skills |
| 🗣️ | [Language Learning](#language-learning) | 20 skills |
| 🎓 | [College Applications & Career](#college-applications--career) | 26 skills |
| 🔵 | [Google Workspace for Students](#google-workspace-for-students) | 21 skills |
| 🧩 | [Plugins](#plugins) | 31 plugins |

[Install a bundle in one command](#install-a-bundle-in-one-command) &middot; [Compatibility Paths](#compatibility-paths) &middot; [Security Notice](#security-notice) &middot; [Quality Standards](#quality-standards) &middot; [Contributing](#contributing) &middot; [Contributors](#contributors) &middot; [More from StudentSuite](#more-from-studentsuite) &middot; [Sister lists](#sister-lists) &middot; [License](#license)

---

## IB & IGCSE Coursework

IA, EE, and TOK helpers: citation formatting, rubric feedback, and document tooling.

See [EXAMPLES.md](EXAMPLES.md) for a worked walkthrough chaining several of these skills for one full IB Extended Essay, start to finish.

Three entries overlap on IA/EE research and drafting with no prior note on how they differ. **davila7/claude-code-templates - literature-review** runs the research stage: systematic literature searches across academic databases with formatted citations. **Imbad0202/academic-research-skills** covers the full pipeline end to end — research, write, review, revise, and finalize — for when you want one skill to carry a draft the whole way. **David-Saeteros/claude-skills - academic-writing** is for once you already have a draft: it reviews and cites what you've written against supervisor feedback and style guides, rather than researching or drafting from scratch.

<details open>
<summary>Show 11 skills</summary>

- **[anthropics/doc-coauthoring](https://officialskills.sh/anthropics/skills/doc-coauthoring)** - Collaborative document editing and co-authoring, handy for group IAs or shared EE drafts.
- **[anthropics/pdf](https://officialskills.sh/anthropics/skills/pdf)** - Extracts text from PDFs, creates new PDFs, and fills forms, useful for working with past papers and mark schemes.
- **[David-Saeteros/claude-skills - academic-writing](https://github.com/David-Saeteros/claude-skills/tree/main/skills/academic-writing)** - Reviews and cites thesis or essay drafts against supervisor feedback and style guides.
- **[davila7/claude-code-templates - literature-review](https://github.com/davila7/claude-code-templates/tree/main/cli-tool/components/skills/scientific/literature-review)** - Runs systematic literature searches across academic databases with formatted citations, handy for EE research.
- **[dbosk/introagents - honor-defense-prep](https://github.com/dbosk/introagents/tree/main/students/event-202605/skills/honor-defense-prep)** - Rehearses defending your own submission through examiner-style questions.
- **[grahamlittle/ib-companion](https://github.com/grahamlittle/ib-companion)** - Tutors IB DP students on IAs, Extended Essay, and TOK without writing the work.
- **[hameefy/claude-latex-skill](https://github.com/hameefy/claude-latex-skill)** - Produces compilable LaTeX for math proofs, derivations, and Beamer slides.
- **[Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills)** - Full research-to-publication pipeline: research, write, review, revise, and finalize, useful for IA and EE drafts.
- **[LittleJakub/PraxIS - ib-sciences-praxis-coach](https://github.com/LittleJakub/PraxIS/tree/main/skills/ib-sciences-praxis-coach)** - Coaches IB Biology, Chemistry, and Physics IAs against the four criteria.
- **[saulmcphd/apa-style](https://github.com/saulmcphd/apa-style)** - Proofreads papers against APA 7th edition rules with inline corrections.
- **[SJY051/music-composition](https://github.com/SJY051/music-composition)** - Guides music composition and analysis across harmony, melody, form, and genre conventions, useful for IB Music investigations.

</details>

---

## Study & Productivity

Spaced repetition, time and task management, note-taking, and focus.

Several spaced-repetition study tools overlap here. To pick one: **hluaguo/learn-faster-kit** is a general learning coach with syllabi and progress tracking; **bevibing/tutor-skills** turns source material into an Obsidian vault with quizzes; **sickn33/agentic-awesome-skills - examprep-ai** ranks topics into a scored study roadmap; and **mordor-forge/study-skill** runs FSRS-scheduled lesson review sessions with git-tracked progress.

Three entries generate exam-prep material with no prior note on how they differ. **sickn33/agentic-awesome-skills - examprep-ai** (this section) ranks syllabus topics into a scored roadmap with MCQs and question prediction; **pinakdhabu/Exam-prompt** (this section) generates exam answers, notes, and study plans for any university; and **HashemALSKKkAF/exam-prep-mcq** (under [Google Workspace for Students](#google-workspace-for-students)) turns study material into an MCQ quiz delivered as a Google Form.

<details open>
<summary>Show 36 skills</summary>

- **[0x-man/mindmap-skill](https://github.com/0x-man/mindmap-skill)** - Generates interactive mind maps and concept maps from notes, topics, or documents.
- **[Agents365-ai/zotero-cli-ai - zotero-cli](https://github.com/Agents365-ai/zotero-cli-ai/tree/main/skill/zotero-cli)** - 🔑 Imports, organizes, tags, and generates bibliographies from a Zotero library.
- **[anthropics/docx](https://officialskills.sh/anthropics/skills/docx)** - Creates and edits Word documents with tracked changes, comments, and formatting.
- **[anthropics/internal-comms](https://officialskills.sh/anthropics/skills/internal-comms)** - Writes status reports, newsletters, and FAQs, good for group project updates and lab reports.
- **[anthropics/pptx](https://officialskills.sh/anthropics/skills/pptx)** - Creates, edits, and reads PowerPoint slide decks and templates.
- **[anthropics/xlsx](https://officialskills.sh/anthropics/skills/xlsx)** - Creates and analyzes spreadsheets with formulas, charts, and data cleaning.
- **[bevibing/tutor-skills](https://github.com/bevibing/tutor-skills)** - Turns PDFs, docs, or codebases into Obsidian study vaults with interactive quizzes.
- **[ComposioHQ/awesome-claude-skills - file-organizer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/file-organizer)** - Organizes files and folders, finds duplicates, and cleans up your digital workspace.
- **[eddiebelaval/squire - habit-tracker](https://github.com/eddiebelaval/squire/tree/main/skills/habit-tracker)** - Builds habits and tracks streaks using behavioral-science techniques.
- **[finewood2008/centaurai-team - team-project-tracker](https://github.com/finewood2008/centaurai-team/tree/team/skills/builtin/team/team-project-tracker)** - Tracks a group project's tasks, owners, and deadlines on a shared markdown kanban board.
- **[hluaguo/learn-faster-kit](https://github.com/hluaguo/learn-faster-kit)** - AI learning coach with spaced repetition, syllabi, and progress tracking.
- **[InvisCat/mnemonic-skill](https://github.com/InvisCat/mnemonic-skill)** - Builds personal phonetic mnemonics to help remember hard vocabulary.
- **[jakedahn/pomodoro](https://github.com/jakedahn/pomodoro)** - Pomodoro timer skill that tracks and learns from your focus sessions.
- **[Jellypod-Inc/school-skills - lecture-to-study-guide](https://github.com/Jellypod-Inc/school-skills/tree/main/skills/lecture-to-study-guide)** - Turns lecture notes and slides into a structured study guide.
- **[JeromeWang6066/syllabus-reader-skill](https://github.com/JeromeWang6066/syllabus-reader-skill)** - Extracts syllabus deadlines, flags workload collisions, and exports an ICS calendar.
- **[kleinpanic/canvas-lms](https://github.com/kleinpanic/canvas-lms)** - Reads your Canvas courses, assignments, grades, and deadlines via a read-only API wrapper.
- **[Koloyaaa/academic-translation-toolkit - foreign-academic-translator-lite](https://github.com/Koloyaaa/academic-translation-toolkit/tree/main/skills/lite/skills/foreign-academic-translator-lite)** - Translates foreign academic handouts into Chinese with subject glossaries.
- **[mattpocock/skills - handoff](https://github.com/mattpocock/skills/tree/main/skills/productivity/handoff)** - Compresses a long study session into a handoff doc so a fresh agent can continue where you left off.
- **[mattpocock/skills - teach](https://github.com/mattpocock/skills/tree/main/skills/productivity/teach)** - Multi-session instructor that scaffolds HTML lessons, tracks learning records, and builds reference cheat sheets.
- **[mordor-forge/study-skill](https://github.com/mordor-forge/study-skill)** - Builds spaced-repetition study workspaces with FSRS-based lesson review scheduling.
- **[openai/transcribe](https://officialskills.sh/openai/skills/transcribe)** - 🔑 Transcribes audio files to text with optional speaker diarization, great for recording and reviewing lectures.
- **[peter209393/anki-card-skills](https://github.com/peter209393/anki-card-skills)** - Builds importable Anki decks with basic, reversed, and cloze cards.
- **[pinakdhabu/Exam-prompt](https://github.com/pinakdhabu/Exam-prompt)** - Generates exam answers, notes, and study plans for any university.
- **[ReMynd](https://remyndai.com)** - macOS desktop app that gives your computer local photographic memory for you and your AI agents. Captures focused windows and runs local audio transcription on your Mac, stored on your computer by default.
- **[SeanZoR/claude-speed-reader](https://github.com/SeanZoR/claude-speed-reader)** - Speed-reads long responses at 600+ WPM using RSVP with ORP highlighting.
- **[sickn33/agentic-awesome-skills - bulletmind](https://github.com/sickn33/agentic-awesome-skills/tree/main/skills/bulletmind)** - Converts any input into clean hierarchical bullet points for note-taking and summarization.
- **[sickn33/agentic-awesome-skills - examprep-ai](https://github.com/sickn33/agentic-awesome-skills/tree/main/skills/examprep-ai)** - Converts syllabi, past papers, or notes into a ranked High Score Roadmap with MCQs and question prediction.
- **[ssam-lll/papermd-skill - papermd](https://github.com/ssam-lll/papermd-skill/tree/main/skill)** - 🌐 Compiles Markdown with LaTeX, Mermaid, and charts into APA 7, IEEE, or Basic DOCX/PDF.
- **[Taz33m/learnly.sh - learnly](https://github.com/Taz33m/learnly.sh/tree/main/skills/learnly)** - 🌐 Teaches your class on a live whiteboard, then marks your answers.
- **[thiagoigfraga/active-reading-adhd-audhd](https://github.com/thiagoigfraga/active-reading-adhd-audhd)** - Coaches active reading with chunked recall, Feynman checks, and flashcards.
- **[TranscriptFetch/youtube-transcript-skill](https://github.com/TranscriptFetch/youtube-transcript-skill)** - 🔑 Fetches timestamped YouTube transcripts for lecture notes and revision.
- **[tubeagentkit/youtube-transcript-skills - youtube-transcript](https://github.com/tubeagentkit/youtube-transcript-skills/tree/main/skills/youtube-transcript)** - 🔑 Fetches YouTube lecture transcripts for notes, summaries, and quizzes.
- **[yylo-dev/yylo-skills - ledger-tasks-yylo](https://github.com/yylo-dev/yylo-skills/tree/main/skills/ledger-tasks-yylo)** - Retrieves and manages YYLO Ledger tasks, records, and dependencies.
- **[yylo-dev/yylo-skills - plan-ledger-tasks-yylo](https://github.com/yylo-dev/yylo-skills/tree/main/skills/plan-ledger-tasks-yylo)** - Breaks big projects into requirements and sized, tracked agent tasks.
- **[zai-org/GLM-OCR - glmocr-handwriting](https://github.com/zai-org/GLM-OCR/tree/main/skills/glmocr-handwriting)** - 🔑 Transcribes handwritten notes from images and PDFs into editable text.
- **[zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides)** - Builds animation-rich HTML presentations from scratch or converted from PowerPoint files.
- **[zyx1121/i-have-dyslexia](https://github.com/zyx1121/i-have-dyslexia/tree/main/skills/i-have-dyslexia)** - Reformats AI replies into short, skimmable, fixed-layout text for dyslexic readers.

</details>

---

## Coding & CS Education

Algorithm and debugging explainers, learn-to-code starters, and CS project tooling.

<details open>
<summary>Show 37 skills</summary>

- **[0xsarwagya/ontoly](https://github.com/0xsarwagya/ontoly)** - Maps codebases into graph-backed architecture evidence.
- **[actionbook/rust-skills - m14-mental-model](https://github.com/actionbook/rust-skills/tree/main/skills/m14-mental-model)** - Explains Rust ownership and borrowing with analogies, for learners coming from other languages.
- **[agamm/claude-code-owasp - owasp-security](https://github.com/agamm/claude-code-owasp/tree/main/.claude/skills/owasp-security)** - Reviews code for OWASP Top 10, ASVS, and LLM/agentic security risks.
- **[aidankinzett/claude-git-pr-skill](https://github.com/aidankinzett/claude-git-pr-skill)** - Runs consistent, professional GitHub pull-request reviews with pending reviews and code suggestions.
- **[anthropics/web-artifacts-builder](https://officialskills.sh/anthropics/skills/web-artifacts-builder)** - Builds complex claude.ai HTML artifacts with React and Tailwind, useful for CS project demos and interactive coursework submissions.
- **[anthropics/webapp-testing](https://officialskills.sh/anthropics/skills/webapp-testing)** - Automates browser testing of local web apps with Playwright, handy for verifying CS class projects.
- **[ComposioHQ/awesome-claude-skills - artifacts-builder](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/artifacts-builder)** - Builds multi-component React/Tailwind HTML artifacts for interactive demos and projects.
- **[ComposioHQ/awesome-claude-skills - developer-growth-analysis](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/developer-growth-analysis)** - Analyzes your Claude Code chat history to surface coding patterns and learning gaps.
- **[DanielPodolsky/ownyourcode - database-fundamentals](https://github.com/DanielPodolsky/ownyourcode/tree/main/.claude/skills/fundamentals/database)** - Reviews schema design, normalization, indexes, and migrations against a junior-dev checklist.
- **[egouilliard-leyton/python-tutor-skill](https://github.com/egouilliard-leyton/python-tutor-skill)** - Teaches Python fundamentals to beginners through exercises and Socratic feedback.
- **[ericboy0224/learn-docker-and-k8s](https://github.com/ericboy0224/learn-docker-and-k8s)** - Teaches Docker, Linux, networking and Kubernetes through an interactive game.
- **[FlorianBruniaux/claude-code-ultimate-guide - self-assessment](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/tree/main/.claude/skills/self-assessment)** - Assesses your Claude Code skill level and generates a personalized learning path.
- **[fn-jakubkarp/dsa-tutor](https://github.com/fn-jakubkarp/dsa-tutor)** - Tutors data structures and algorithms fundamentals with staged hints, not spoilers.
- **[hmohamed01/SQL-Expert](https://github.com/hmohamed01/SQL-Expert)** - Guides writing, optimizing, and debugging T-SQL queries, good for SQL coursework practice.
- **[ibtihal2/smart-code-tutor](https://github.com/ibtihal2/smart-code-tutor)** - Tutors Python, Java, and C++ with hint ladders in Arabic, Hebrew, or English.
- **[karanb192/algo-sensei](https://github.com/karanb192/algo-sensei)** - Generates LeetCode-style problems with progressive hints and mock interviews.
- **[kirilxd/claude-tutor](https://github.com/kirilxd/claude-tutor)** - Personal tutor with adaptive quizzes and SM-2 spaced repetition.
- **[mattpocock/skills - diagnosing-bugs](https://github.com/mattpocock/skills/tree/main/skills/engineering/diagnosing-bugs)** - Disciplined debug loop: reproduce, minimize, hypothesize, instrument, fix.
- **[mattpocock/skills - git-guardrails-claude-code](https://github.com/mattpocock/skills/tree/main/skills/misc/git-guardrails-claude-code)** - Blocks dangerous git commands (push, reset --hard, clean) via Claude Code hooks.
- **[mattpocock/skills - tdd](https://github.com/mattpocock/skills/tree/main/skills/engineering/tdd)** - Guides test-driven development with red-green-refactor cycles and behavior-focused tests.
- **[mayakas/Claude-Bash-Tutor-Skill](https://github.com/mayakas/Claude-Bash-Tutor-Skill)** - Teaches terminal and bash fundamentals from zero across 17 sandboxed units.
- **[muhcihan/tinkercad-blockly-arduino-skill](https://github.com/muhcihan/tinkercad-blockly-arduino-skill)** - Translates Tinkercad Blockly to Arduino C and drafts beginner circuits.
- **[NickCrew/Claude-Cortex - regex-master](https://github.com/NickCrew/Claude-Cortex/tree/main/skills/regex-master)** - Builds, explains, and debugs regular expressions token by token.
- **[openai/jupyter-notebook](https://officialskills.sh/openai/skills/jupyter-notebook)** - Creates clean, reproducible Jupyter notebooks for experiments and tutorials, essential for data science coursework.
- **[Project-A-L-I-C-E/Skills-ADHD-mentor - adhd-algorithms-tutor](https://github.com/Project-A-L-I-C-E/Skills-ADHD-mentor/tree/main/skills/adhd-algorithms-tutor)** - Explains algorithms and Big-O complexity one concept at a time.
- **[Project-A-L-I-C-E/Skills-ADHD-mentor - adhd-comp-arch-tutor](https://github.com/Project-A-L-I-C-E/Skills-ADHD-mentor/tree/main/skills/adhd-comp-arch-tutor)** - Tutors RISC-V computer architecture one layer at a time.
- **[raiyanyahya/Superlearn - superlearn](https://github.com/raiyanyahya/Superlearn)** - 🌐 Builds interactive learning boards with concepts, diagrams, and runnable code.
- **[rwgb/vibe-guardrails - save-points](https://github.com/rwgb/vibe-guardrails/tree/main/skills/save-points)** - Teaches git commits and branches from zero as project save points.
- **[shauryagangrade/intent-drift-skill](https://github.com/shauryagangrade/intent-drift-skill)** - Detects when AI-assisted coding drifts from the original goal and prompts you to re-align.
- **[sickn33/agentic-awesome-skills - code-documentation-code-explain](https://github.com/sickn33/agentic-awesome-skills/tree/main/skills/code-documentation-code-explain)** - Explains complex code through narratives, visual diagrams, and step-by-step breakdowns.
- **[Tibsfox/gsd-skill-creator - computational-thinking](https://github.com/Tibsfox/gsd-skill-creator/tree/main/examples/skills/coding/computational-thinking)** - Teaches decomposition, pattern recognition, abstraction, and algorithm design.
- **[vostride/agent-qa - agent-qa-authoring](https://github.com/vostride/agent-qa/tree/main/skills/agent-qa-authoring)** - Authors web and mobile regression tests for CS projects.
- **[weike-zhang/grounded-ai-tutor](https://github.com/weike-zhang/grounded-ai-tutor)** - Explains computing concepts for non-technical learners, from processes to networks.
- **[xper1os/java-tutor](https://github.com/xper1os/java-tutor)** - Teaches Java by building a project from scratch, in Portuguese.
- **[yappologistic/CSharp-Tutor - csharp-oop](https://github.com/yappologistic/CSharp-Tutor/tree/master/csharp-oop)** - Teaches beginner-friendly OOP fundamentals, SOLID, and design patterns in C#.
- **[yylo-dev/yylo-skills - understand-project-yylo](https://github.com/yylo-dev/yylo-skills/tree/main/skills/understand-project-yylo)** - Inspects architecture, dependencies, and validation loops before planning a change.
- **[zarazhangrui/codebase-to-course](https://github.com/zarazhangrui/codebase-to-course)** - Turns any codebase into an interactive HTML course for beginners.

</details>

---

## STEM Subjects

Math, physics, chemistry, and data analysis helpers.

<details open>
<summary>Show 30 skills</summary>

- **[24kchengYe/human-skill-tree - k12-mathematics](https://github.com/24kchengYe/human-skill-tree/tree/master/skills/01-k12-mathematics)** - Tutors K-12 math with AP Calculus, IB Math, SAT, and A-Level exam strategies.
- **[24kchengYe/human-skill-tree - k12-sciences](https://github.com/24kchengYe/human-skill-tree/tree/master/skills/01-k12-sciences)** - Tutors K-12 physics, chemistry, and biology through Socratic, inquiry-based questioning.
- **[24kchengYe/human-skill-tree - medical-health-tutor](https://github.com/24kchengYe/human-skill-tree/tree/master/skills/02-medical-health-tutor)** - Tutors anatomy, physiology, and pharmacology through case-based clinical reasoning.
- **[abelsr/Computational-Physics](https://github.com/abelsr/Computational-Physics)** - Solves physics problems with Python and Jupyter notebooks, from mechanics to electromagnetism.
- **[beita6969/ScienceClaw - neuroscience](https://github.com/beita6969/ScienceClaw/tree/main/skills/neuroscience)** - Guides neuroscience research: brain imaging, neural modeling, cognitive experiments.
- **[BradleyBrewington/student-ai-study-loop - socratic-handwriting-tutor](https://github.com/BradleyBrewington/student-ai-study-loop/tree/main/skills/socratic-handwriting-tutor)** - Finds the first error in handwritten STEM work and gives a hint without solving it.
- **[cdmorozov/claude-tutors - math-tutor](https://github.com/cdmorozov/claude-tutors/tree/main/math-tutor)** - Explains math, probability, and statistics concepts directly, then guides practice.
- **[chrisvoncsefalvay/claude-d3js-skill](https://github.com/chrisvoncsefalvay/claude-d3js-skill)** - Builds interactive D3.js charts, graphs, and network diagrams for data analysis and reports.
- **[fitelson/proof-craft](https://github.com/fitelson/proof-craft)** - Writes and reviews readable proofs using standard textbook techniques.
- **[flowful-ai/cad-skill](https://github.com/flowful-ai/cad-skill)** - Generates parametric, 3D-printable CAD models from part descriptions with CadQuery.
- **[gemini-cli-extensions/datacommons](https://github.com/gemini-cli-extensions/datacommons)** - 🔑 Queries Data Commons public statistical datasets in natural language for research and coursework.
- **[ghutchis/chem-skill](https://github.com/ghutchis/chem-skill)** - Renders 2D structure diagrams and 3D molecule viewers from chemical names.
- **[googlarz/math-skill](https://github.com/googlarz/math-skill)** - Solves math problems step by step with built-in verification.
- **[huanglibo389/math-olympiad-skills - math-olympiad](https://github.com/huanglibo389/math-olympiad-skills/tree/main/skills/math-olympiad)** - Solves and reviews olympiad proofs across number theory, algebra, and geometry.
- **[huggingface/hugging-face-datasets](https://officialskills.sh/huggingface/skills/hugging-face-datasets)** - 🔑 Creates and manages datasets with SQL querying, useful for statistics and data science projects.
- **[jantoney/SamStudies - biology-tutor](https://github.com/jantoney/SamStudies/tree/main/.agents/skills/biology-tutor)** - Explains cell biology, genetics, ecology, and evolution with diagrams.
- **[jantoney/SamStudies - chemistry-tutor](https://github.com/jantoney/SamStudies/tree/main/.agents/skills/chemistry-tutor)** - Covers organic, inorganic, physical, and analytical chemistry with worked examples.
- **[juanlurg/data-science-claude-skills - experiment-tracker](https://github.com/juanlurg/data-science-claude-skills)** - Logs, compares, and visualizes lab experiment runs and results with local JSON storage.
- **[K-Dense-AI/scientific-agent-skills - astropy](https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/astropy)** - Solves astrophysics problems with Astropy: coordinates, cosmology, FITS, WCS.
- **[K-Dense-AI/scientific-agent-skills - biopython](https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/biopython)** - Runs Biopython for sequence analysis, BLAST searches, and phylogenetics.
- **[K-Dense-AI/scientific-agent-skills - uncertainty-and-units](https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/uncertainty-and-units)** - Propagates measurement uncertainty and checks units in lab calculations.
- **[markpitt/claude-skills-gcse-tutors - gcse-physics-tutor](https://github.com/markpitt/claude-skills-gcse-tutors/tree/main/skills/gcse-physics-tutor)** - Tutors GCSE Physics across AQA, Edexcel, OCR, and WJEC syllabuses.
- **[openai/spreadsheet](https://officialskills.sh/openai/skills/spreadsheet)** - Creates, edits, analyzes, and visualizes spreadsheets with formulas, handy for physics data tables and chemistry calculations.
- **[somenssarkar/gurukul-ai - gurukul-ai-physics](https://github.com/somenssarkar/gurukul-ai/tree/main/.claude/skills/gurukul-ai-physics)** - Tutors physics concepts via Socratic questioning, diagrams, and misconception checks.
- **[Stab-Rabbit-coding/SecureControllers - statics-and-dynamics](https://github.com/Stab-Rabbit-coding/SecureControllers/tree/main/.claude/skills/statics-and-dynamics)** - Solves statics and rigid-body dynamics problems with free-body diagrams.
- **[SteadfastAsArt/geoscience-skills](https://github.com/SteadfastAsArt/geoscience-skills)** - Applies earth science and climate skills: seismic, well logs, 3D modelling, geostatistics.
- **[synthetic-sciences/openscience - dimensional-analysis](https://github.com/synthetic-sciences/openscience/tree/main/backend/cli/skills/physics/dimensional-analysis)** - Checks units and non-dimensionalizes physics problems with Buckingham Pi.
- **[wentorai/research-plugins - inaturalist-api](https://github.com/wentorai/research-plugins/tree/main/skills/domains/ecology/inaturalist-api)** - 🌐 Queries the iNaturalist API for biodiversity observation data.
- **[WolframResearch/skills - astro-observation-planner](https://github.com/WolframResearch/skills/tree/main/skills/astro-observation-planner)** - 🔑 Plans a night's stargazing: twilight, Moon phase, planets, and deep-sky objects.
- **[zLanqing/codex-claude-academic-skills - scientific-toolkit-skill](https://github.com/zLanqing/codex-claude-academic-skills/tree/main/scientific-toolkit-skill)** - Runs MATLAB/Python scientific computing, simulations, and publication-ready figures.

</details>

---

## Writing & Humanities

Essay structuring, academic research, and literature analysis. See [Language Learning](#language-learning) for target-language translation, vocabulary, and grammar practice.

Four entries overlap on planning and drafting a paper with no prior note on how they differ. **kgraph57/paper-writer-skill** is scoped to IMRAD-structured scientific manuscripts — lab reports and write-ups with a fixed intro/methods/results/discussion shape. **Master-cai/Research-Paper-Writing-Skills** is a general-purpose planning-and-writing package for a research paper, not tied to one structure. **lishix520/academic-paper-skills** covers the same ground but adds reviewer-simulated quality checkpoints at each stage, for when you want the draft pressure-tested as you go. **tizzy916/humanities-writing-companion** is for humanities writing specifically, guiding the process from research question through revision rather than a lab-report format.

<details open>
<summary>Show 29 skills</summary>

- **[24kchengYe/human-skill-tree - arts-design-tutor](https://github.com/24kchengYe/human-skill-tree/tree/master/skills/02-arts-design-tutor)** - Teaches art history, visual analysis, and design principles through critique.
- **[24kchengYe/human-skill-tree - business-economics-tutor](https://github.com/24kchengYe/human-skill-tree/tree/master/skills/02-business-economics-tutor)** - Tutors micro/macroeconomics and business cases with graphs and real-world anchors.
- **[anthropics/claude-for-legal - case-brief](https://github.com/anthropics/claude-for-legal/tree/main/law-student/skills/case-brief)** - Scaffolds law-student case briefs, making you state the holding first.
- **[basicmachines-co/basic-memory - memory-literary-analysis](https://github.com/basicmachines-co/basic-memory/tree/main/skills/memory-literary-analysis)** - Analyzes literary works into a searchable knowledge graph.
- **[ComposioHQ/awesome-claude-skills - content-research-writer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/content-research-writer)** - Researches sources, improves hooks, iterates on outlines, and adds citations to essays and articles.
- **[CooperWu-star/A-Level-Econ-Marking-Sample - cie-econ-essay](https://github.com/CooperWu-star/A-Level-Econ-Marking-Sample/tree/main/cie-econ-essay)** - Marks and writes CIE A-Level Economics essays to grade descriptors.
- **[davila7/claude-code-templates - email-composer](https://github.com/davila7/claude-code-templates/tree/main/cli-tool/components/skills/enterprise-communication/email-composer)** - Drafts professional emails, handy for messaging professors or admissions offices.
- **[e06084/claude-screenwriting - screenwriting](https://github.com/e06084/claude-screenwriting/tree/main/skills/screenwriting)** - Coaches screenplay structure, beat sheets, and character arcs via classic frameworks.
- **[gnurio/nurijanian-skills - rulebook-for-arguments](https://github.com/gnurio/nurijanian-skills/tree/main/skills/rulebook-for-arguments)** - Builds and audits philosophical arguments using Weston's Rulebook for Arguments.
- **[haowjy/creative-writing-skills - creative-writing-craft](https://github.com/haowjy/creative-writing-skills/tree/main/skills/creative-writing-craft)** - Drafts, revises, and line-polishes fiction with prose and scene technique.
- **[haowjy/creative-writing-skills - story-review](https://github.com/haowjy/creative-writing-skills/tree/main/skills/story-review)** - Gives editorial feedback on fiction and poetry drafts: voice, pacing, and craft.
- **[human-avatar/skills-for-humanity - s4h-writing-rhetoric](https://github.com/human-avatar/skills-for-humanity/tree/main/skills/s4h-writing-rhetoric)** - Analyzes a text's rhetorical situation, appeals, and framing.
- **[human-avatar/skills-for-humanity - s4h-writing-technical](https://github.com/human-avatar/skills-for-humanity/tree/main/skills/s4h-writing-technical)** - Writes and audits technical documentation for gaps and clarity.
- **[jamditis/claude-skills-journalism - data-journalism](https://github.com/jamditis/claude-skills-journalism/tree/master/journalism-core/skills/data-journalism)** - Acquires, cleans, analyzes, and verifies data for a news story.
- **[kgraph57/paper-writer-skill](https://github.com/kgraph57/paper-writer-skill)** - Drafts IMRAD-structured scientific manuscripts, useful for lab reports and write-ups.
- **[lishix520/academic-paper-skills](https://github.com/lishix520/academic-paper-skills)** - Plans and drafts academic papers through reviewer-simulated quality checkpoints.
- **[markpitt/claude-skills-gcse-tutors - gcse-english-literature-tutor](https://github.com/markpitt/claude-skills-gcse-tutors/tree/main/skills/gcse-english-literature-tutor)** - Tutors GCSE English Literature essays, including unseen-poetry commentary.
- **[Master-cai/Research-Paper-Writing-Skills](https://github.com/Master-cai/Research-Paper-Writing-Skills)** - Skill package for planning and writing research papers.
- **[NeoLabHQ/context-engineering-kit - write-concisely](https://github.com/NeoLabHQ/context-engineering-kit/tree/master/plugins/docs/skills/write-concisely)** - Applies *The Elements of Style* principles to tighten essays and cut wordiness.
- **[OneWave-AI/claude-skills - debate-simulator](https://github.com/OneWave-AI/claude-skills/tree/main/debate-simulator)** - Runs structured debates with opposing personas: openings, rebuttals, cross-exam, closings.
- **[phuryn/pm-skills - grammar-check](https://github.com/phuryn/pm-skills/tree/main/pm-toolkit/skills/grammar-check)** - Flags grammar, logic, and flow errors with targeted fixes, no full rewrite.
- **[Project-A-L-I-C-E/Skills-ADHD-mentor - adhd-presentation-coach](https://github.com/Project-A-L-I-C-E/Skills-ADHD-mentor/tree/main/skills/adhd-presentation-coach)** - Builds a talk stage by stage, then times the rehearsal.
- **[tizzy916/humanities-writing-companion](https://github.com/tizzy916/humanities-writing-companion)** - Guides humanities writing from research question through revision and disclosure.
- **[UCHIHA-MADARA-ANUJ/CCA-Mun - mun-core-protocol](https://github.com/UCHIHA-MADARA-ANUJ/CCA-Mun/tree/main/skills/01_mun_core_protocol)** - Guides Model UN research, position papers, resolutions, and procedure.
- **[wentorai/Research-Claw - citation-styles](https://github.com/wentorai/Research-Claw/tree/main/skills/citation-styles)** - Formats in-text citations and reference lists in MLA, APA, and Chicago style.
- **[wentorai/research-plugins - history-research-guide](https://github.com/wentorai/research-plugins/tree/main/skills/domains/humanities/history-research-guide)** - Guides primary-source criticism, archival research, and historiography for history papers.
- **[xeichelberger/how-to-speak-](https://github.com/xeichelberger/how-to-speak-)** - Coaches talk openings, slides, and rehearsal using Patrick Winston's speaking rules.
- **[xwmxcz/papers-skill](https://github.com/xwmxcz/papers-skill)** - 🌐 Searches 200M+ papers on Semantic Scholar, inspects citations, and downloads arXiv PDFs.
- **[yha9806/academic-writing-toolkit - audit](https://github.com/yha9806/academic-writing-toolkit/tree/main/.claude/skills/audit)** - Audits a thesis manuscript for cross-chapter consistency and terminology drift.

</details>

---

## Language Learning

Translation practice, vocabulary drilling, and grammar correction in a target (non-English) language, for IB Language A/B and IGCSE second-language coursework.

<details open>
<summary>Show 20 skills</summary>

- **[13rianK/japanese-tutor](https://github.com/13rianK/japanese-tutor)** - Runs daily Japanese lessons with vocabulary, grammar, and graded practice.
- **[24kchengYe/human-skill-tree - k12-languages](https://github.com/24kchengYe/human-skill-tree/tree/master/skills/01-k12-languages)** - Practices reading, writing, listening, and speaking in a second language.
- **[ahmeddabak/claude-arabic-writing](https://github.com/ahmeddabak/claude-arabic-writing)** - Writes, translates, and proofreads natural Arabic in MSA and four dialects.
- **[ahmtsahin/deutsch-loop](https://github.com/ahmtsahin/deutsch-loop)** - Tutors German and files each mistake by root cause for spaced review.
- **[dinqe/language-tutor](https://github.com/dinqe/language-tutor)** - Diagnoses your level and runs adaptive per-language tutoring sessions with an error ledger.
- **[gislio/claude-language-tutor](https://github.com/gislio/claude-language-tutor)** - Assesses your CEFR level and runs adaptive lessons in any target language.
- **[hamsamilton/lang-tutor](https://github.com/hamsamilton/lang-tutor)** - Gives grammar corrections and vocabulary help in your target language.
- **[htlin222/toefl-skill](https://github.com/htlin222/toefl-skill/tree/main/toefl)** - Runs a 12-week TOEFL iBT study plan with drills, mock tests, and graders.
- **[JeremyJC67/super-translator](https://github.com/JeremyJC67/super-translator)** - Translates text and explains it through your mother language.
- **[LuchoBazz/skills - ielts-listening-generator](https://github.com/LuchoBazz/skills/tree/main/skills/ielts-listening-generator)** - Generates IELTS-style listening transcripts and audio configs for practice.
- **[m98/fluent](https://github.com/m98/fluent)** - Drills vocabulary and corrects target-language writing using spaced repetition.
- **[mpuche3/ipa-transcribe](https://github.com/mpuche3/ipa-transcribe)** - Transcribes English text into stress-marked IPA to teach precise pronunciation.
- **[Project-A-L-I-C-E/Skills-ADHD-mentor - adhd-language-tutor](https://github.com/Project-A-L-I-C-E/Skills-ADHD-mentor/tree/main/skills/adhd-language-tutor)** - Explains GRE and TOEFL vocabulary through word roots and dialogue.
- **[Santimator/x3-suite - graded-reader](https://github.com/Santimator/x3-suite/tree/main/ai-tools/graded-reader)** - Writes HSK-leveled Chinese graded readers chapter by chapter with vocabulary validation.
- **[SkillMedev/skills - language-learning](https://github.com/SkillMedev/skills/tree/main/skills/language-learning)** - Plans language study with mandatory shadowing and early speaking practice.
- **[Tashamet/portuguese-brasil-tutor](https://github.com/Tashamet/portuguese-brasil-tutor)** - Teaches Brazilian Portuguese with audio lessons and spaced-repetition review.
- **[tianmind-studio/english-coach](https://github.com/tianmind-studio/english-coach)** - Corrects English mistakes and teaches a micro-lesson during real conversations.
- **[uriva/language-learning](https://github.com/uriva/language-learning)** - Runs SLA-research-based language lessons across 11 languages with comprehensible input.
- **[vini-porto/interlocutor](https://github.com/vini-porto/interlocutor)** - Practices any language through adaptive conversation with CEFR level tracking.
- **[YANZHANLIN/ielts-claude-skills](https://github.com/YANZHANLIN/ielts-claude-skills)** - Coaches IELTS prep across writing grading, reading drills, and speaking.

</details>

---

## College Applications & Career

Personal statements, resume building, interview prep, and side-project launches.

Personal-statement tools overlap here too. To pick one: **pscher** generates statements for Hong Kong university applications specifically; **SOP_Consultant** is scoped to grad-school statements of purpose; and **pm-claude-skills - personal-statement** drafts a university or grad-school statement from scratch around motivation and fit.

Several resume tools overlap here. To pick one: **tailored-resume-generator** and **resume-tailoring-skill** do plain tailoring to a single job description; **ResumeSkills** adds ATS-compatibility scoring and interview prep; **career-ops** wraps a full job-search workflow that also scores listings and tracks applications; **resume-tailor-plugin** (under [Plugins](#plugins)) is the same tailoring packaged as a full Claude Code plugin rather than a single skill; and **danielrosehill/Claude-Career-Plugin** (also under [Plugins](#plugins)) bundles resume, cover-letter, and interview-prep commands into one broader career-operations plugin.

<details open>
<summary>Show 26 skills</summary>

- **[24kchengYe/human-skill-tree - k12-exam-systems](https://github.com/24kchengYe/human-skill-tree/tree/master/skills/01-k12-exam-systems)** - Coaches SAT, ACT, AP, and IB exam strategy with error analysis and study plans.
- **[24kchengYe/human-skill-tree - university-guide](https://github.com/24kchengYe/human-skill-tree/tree/master/skills/02-university-guide)** - Guides major choice, applications, and university planning for students.
- **[borghei/Claude-Skills - research/grants](https://github.com/borghei/Claude-Skills/tree/main/research/grants)** - Structures a scholarship or grant proposal around fit, narrative, and budget instead of boilerplate.
- **[Canhada-Labs/ceo-orchestration - study-abroad-advisory](https://github.com/Canhada-Labs/ceo-orchestration/tree/main/.claude/skills/domains/edtech/skills/study-abroad-advisory)** - Advises on study-abroad destinations, school lists, essays, and visa prep.
- **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** - Scores job listings, tailors resumes, and tracks applications for a job search.
- **[ComposioHQ/awesome-claude-skills - domain-name-brainstormer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/domain-name-brainstormer)** - 🌐 Generates domain name ideas and checks availability across TLDs for side projects.
- **[ComposioHQ/awesome-claude-skills - tailored-resume-generator](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/tailored-resume-generator)** - Analyzes job descriptions and tailors resumes to highlight relevant experience and skills.
- **[CreativesLibrary/oss-launch](https://github.com/CreativesLibrary/oss-launch)** - Shipped a side project? Scaffold the OSS launch files (README/LICENSE/CI/launch plan) and use it as application signal.
- **[davila7/claude-code-templates - interactive-portfolio](https://github.com/davila7/claude-code-templates/tree/main/cli-tool/components/skills/creative-design/interactive-portfolio)** - Scaffolds a personal portfolio or project website to link from applications.
- **[davila7/claude-code-templates - salary-negotiation-prep](https://github.com/davila7/claude-code-templates/tree/main/cli-tool/components/skills/career/salary-negotiation-prep)** - Researches market pay and drafts a salary negotiation or counter-offer script.
- **[espindolavinicius/linkedin-growth-skill](https://github.com/espindolavinicius/linkedin-growth-skill)** - Audits and rewrites LinkedIn profiles into a monthly content calendar.
- **[Haadhi76/SOP_Consultant](https://github.com/Haadhi76/SOP_Consultant)** - Drafts and critiques grad-school statements of purpose using genre-analysis research.
- **[jshchnz/claude-jobs](https://github.com/jshchnz/claude-jobs)** - 🌐 Searches tech company job boards for intern and entry roles by location.
- **[jurgendn/agent-skills - gre-quant-coach](https://github.com/jurgendn/agent-skills/tree/main/skills/test-prep/gre-quant-coach)** - Coaches GRE quant: comparison tactics, error triage, and timed drills.
- **[kevinryan-au/claude-cover-letter](https://github.com/kevinryan-au/claude-cover-letter)** - Turns a pasted job posting into a tailored, one-page cover letter.
- **[mohitagw15856/pm-claude-skills - credential-recognition](https://github.com/mohitagw15856/pm-claude-skills/tree/main/skills/credential-recognition)** - Maps foreign degree recognition: assessing body, evidence checklist, and bridging options.
- **[mohitagw15856/pm-claude-skills - personal-statement](https://github.com/mohitagw15856/pm-claude-skills/tree/main/skills/personal-statement)** - Drafts university and grad-school personal statements around motivation and fit.
- **[noamseg/interview-coach-skill](https://github.com/noamseg/interview-coach-skill)** - Coaches networking outreach, informational-interview requests, and referral asks for job seekers.
- **[Paramchoudhary/ResumeSkills](https://github.com/Paramchoudhary/ResumeSkills)** - Resume optimization, ATS scoring, and interview prep skills.
- **[rx290/grant-compass](https://github.com/rx290/grant-compass)** - 🌐 Finds fully-funded scholarships and matching professors scored against your grades.
- **[shauryagangrade/scout-issue](https://github.com/shauryagangrade/scout-issue)** - Finds and ranks GitHub issues matched to your skills, experience, and time for open-source contributions.
- **[sourikduttanyu/interview-prep](https://github.com/sourikduttanyu/interview-prep)** - Builds a tailored interview prep kit from your resume and a job description.
- **[tydev-new/10xcolleges - financial-aid](https://github.com/tydev-new/10xcolleges/tree/main/college-apps/skills/financial-aid)** - Tracks FAFSA/CSS Profile deadlines and audits college award letters.
- **[tydev-new/10xcolleges - rec-request](https://github.com/tydev-new/10xcolleges/tree/main/college-apps/skills/rec-request)** - Plans recommenders, drafts ask scripts and brag sheets, tracks letter requests.
- **[varunr89/resume-tailoring-skill](https://github.com/varunr89/resume-tailoring-skill)** - AI-powered resume tailoring for specific job descriptions.
- **[X-tong6/pscher](https://github.com/X-tong6/pscher)** - Generates English personal statements for Hong Kong university applications.

</details>

---

## Google Workspace for Students

Skills for Google's tools: Docs, Slides, Classroom, and more. Useful if your school runs on Google Workspace for Education.

Two entries touch Google Slides: **googleworkspace/gws-slides** is a general-purpose CLI tool for reading and writing slide presentations as part of the `gws` suite, while **eranw2000/google-slides-skill** is a specialized visual design and branding tool that redesigns existing decks and visually verifies the output.

Three different projects answer to `gws` or a lookalike name. **googleworkspace/gws-\*** (hosted on officialskills.sh) and **googleworkspace/cli - gws-\*** are the *same* official `gws` CLI: officialskills.sh just mirrors the skills already published in the `googleworkspace/cli` repo, so either link installs the identical tool. **omriariav/workspace-cli - gws-groups** is a separate, unofficial `gws` binary from an independent author that only shares the command name — install and authenticate it on its own, not via the official `gws` setup below. **openclaw/gogcli - gog-\*** is a third, unrelated CLI (`gog`, not `gws`) covering Google Photos and Sites.

**HashemALSKKkAF/exam-prep-mcq** generates exam-prep MCQs like **sickn33/agentic-awesome-skills - examprep-ai** and **pinakdhabu/Exam-prompt** (both under [Study & Productivity](#study--productivity)), but its distinguishing feature is delivering the quiz as a native Google Form.

<details open>
<summary>Show 21 skills</summary>

- **[ai-tollings/drive-organizer-agent](https://github.com/ai-tollings/drive-organizer-agent)** - Organizes Google Drive into folders via a local CLI with dry-run moves.
- **[eranw2000/google-slides-skill](https://github.com/eranw2000/google-slides-skill)** - Redesigns Google Slides decks against branding and visually verifies output.
- **[googleworkspace/cli - gws-meet](https://github.com/googleworkspace/cli/tree/main/skills/gws-meet)** - Manages Google Meet conference spaces, recordings, and transcripts via the `gws` CLI.
- **[googleworkspace/cli - gws-people](https://github.com/googleworkspace/cli/tree/main/skills/gws-people)** - Manages Google Contacts: search, create, update, and export via the `gws` CLI.
- **[googleworkspace/gws-calendar](https://officialskills.sh/googleworkspace/skills/gws-calendar)** - Manage calendars, events, and free/busy queries via the `gws` CLI.
- **[googleworkspace/gws-chat](https://officialskills.sh/googleworkspace/skills/gws-chat)** - Manages Google Chat spaces, messages, and memberships via the `gws` CLI.
- **[googleworkspace/gws-classroom](https://officialskills.sh/googleworkspace/skills/gws-classroom)** - Manages Google Classroom courses and coursework for teachers/TAs via the `gws` CLI (not student-facing).
- **[googleworkspace/gws-docs](https://officialskills.sh/googleworkspace/skills/gws-docs)** - Read and write Google Docs documents via the `gws` CLI.
- **[googleworkspace/gws-drive](https://officialskills.sh/googleworkspace/skills/gws-drive)** - Manage Google Drive files, folders, and shared drives, handy for keeping coursework organized.
- **[googleworkspace/gws-forms](https://officialskills.sh/googleworkspace/skills/gws-forms)** - Create Google Forms, edit questions, and read responses via the `gws` CLI, handy for quizzes and surveys.
- **[googleworkspace/gws-gmail](https://officialskills.sh/googleworkspace/skills/gws-gmail)** - Send, read, and manage Gmail messages, labels, and drafts via the `gws` CLI.
- **[googleworkspace/gws-keep](https://officialskills.sh/googleworkspace/skills/gws-keep)** - Manages Google Keep notes via the `gws` CLI.
- **[googleworkspace/gws-sheets](https://officialskills.sh/googleworkspace/skills/gws-sheets)** - Read and write Google Sheets spreadsheets via the `gws` CLI.
- **[googleworkspace/gws-slides](https://officialskills.sh/googleworkspace/skills/gws-slides)** - Read and write Google Slides presentations via the `gws` CLI.
- **[googleworkspace/gws-tasks](https://officialskills.sh/googleworkspace/skills/gws-tasks)** - Manage Google Tasks task lists and tasks via the `gws` CLI.
- **[HashemALSKKkAF/exam-prep-mcq](https://github.com/HashemALSKKkAF/exam-prep-mcq)** - Generates MCQ quizzes from study material and delivers them as a Google Form.
- **[jpmalich/google-sites-architect](https://github.com/jpmalich/google-sites-architect)** - Plans and writes step-by-step build guides for Google Sites.
- **[minicoohei/ai-agent-camp - gas-clasp-ops](https://github.com/minicoohei/ai-agent-camp/tree/main/skills/gas-clasp-ops)** - Pushes, deploys, and runs Google Apps Script projects via the clasp CLI.
- **[omriariav/workspace-cli - gws-groups](https://github.com/omriariav/workspace-cli/tree/main/plugins/gws/skills/groups)** - Lists Google Groups and members via a separate `gws` CLI (requires Workspace admin rights).
- **[openclaw/gogcli - gog-photos](https://github.com/openclaw/gogcli/tree/main/.agents/skills/gog-photos)** - Manages Google Photos: search, list, and download via the `gog` CLI.
- **[openclaw/gogcli - gog-sites](https://github.com/openclaw/gogcli/tree/main/.agents/skills/gog-sites)** - Looks up and searches Google Sites via the `gog` CLI.

</details>

The **googleworkspace/gws-\*** and **googleworkspace/cli - gws-\*** skills above share one install: get the [Google Workspace CLI (`gws`)](https://officialskills.sh/googleworkspace/skills/gws-shared), authenticate once, and every official `gws-*` skill works. (Note: Google Vids itself exists, but there is currently no official `gws-vids` skill in the `gws` CLI.) **omriariav/workspace-cli - gws-groups** needs its own, separately installed `gws` binary and its own OAuth setup — see that project's own README, not the link above.

---

## Plugins

Full Claude Code, Cursor, or Copilot plugins for students: bundles of commands, agents, hooks, or MCP servers.

Each entry's parenthetical tag is its sub-area, so the flat list below stays scannable as it grows: **📋 Study & Productivity** (tutoring, note capture, flashcards, lesson/course generation), **🔎 Research** (literature review, citation management, research pipelines), **📝 Note-Taking** (video/lecture notes, notebook organization), **💼 Career** (resume, applications, interview prep), or **⚙️ General-Purpose** (not tied to a subject or workflow above).

<details open>
<summary>Show 31 plugins</summary>

- **[22rahulrai/simple-explainer](https://github.com/22rahulrai/simple-explainer)** - Explains concepts, errors, and code plainly, ending on a next step (⚙️ General-Purpose).
- **[acehoapt/studykit](https://github.com/acehoapt/studykit)** - Scaffolds essay assignments and gives feedback matching your own writing voice (📋 Study & Productivity).
- **[alirezarezvani/claude-skills - productivity/capture](https://github.com/alirezarezvani/claude-skills/tree/main/productivity/capture)** - Organizes a brain-dump of mixed thoughts, tasks, and ideas into an actionable list (📋 Study & Productivity).
- **[alirezarezvani/claude-skills - productivity/deep-work](https://github.com/alirezarezvani/claude-skills/tree/main/productivity/deep-work)** - Time-blocks the day into deep and shallow work with focus blocks, Cal Newport style (📋 Study & Productivity).
- **[alirezarezvani/claude-skills - research/litreview](https://github.com/alirezarezvani/claude-skills/tree/main/research/litreview)** - Turns a research question into a planned mini literature review as a Word document (🔎 Research).
- **[alirezarezvani/claude-skills - research/meta-research](https://github.com/alirezarezvani/claude-skills/tree/main/research/meta-research)** - Runs a multi-source research pipeline with citations for high-stakes research questions (🔎 Research).
- **[alirezarezvani/claude-skills - research/syllabus](https://github.com/alirezarezvani/claude-skills/tree/main/research/syllabus)** - Builds a supplementary reading list and discussion questions from a course syllabus (🔎 Research).
- **[chakkyy/agent-utils](https://github.com/chakkyy/agent-utils)** - Bundles small, focused agent utilities: time-awareness, evidence-first checks, and more (⚙️ General-Purpose).
- **[dair-ai/dair-academy-plugins - lesson-generator](https://github.com/dair-ai/dair-academy-plugins/tree/main/plugins/lesson-generator)** - Generates multi-lesson HTML courses with flashcards, quizzes, objectives, and source links (📋 Study & Productivity).
- **[dair-ai/dair-academy-plugins - wiki-builder](https://github.com/dair-ai/dair-academy-plugins/tree/main/plugins/wiki-builder)** - Builds and maintains structured research wikis with sources, compiled pages, and derived artifacts (🔎 Research).
- **[dair-ai/dair-academy-plugins - youtube-notetaker](https://github.com/dair-ai/dair-academy-plugins/tree/main/plugins/youtube-notetaker)** - Turns YouTube talks into local study notes with slides, transcripts, and editable annotations (📝 Note-Taking).
- **[danielrosehill/Claude-Career-Plugin](https://github.com/danielrosehill/Claude-Career-Plugin)** - Bundles resume tailoring, cover letters, and interview prep in one plugin (💼 Career).
- **[dominiquevienne/claude-job-hunt](https://github.com/dominiquevienne/claude-job-hunt)** - 🌐 Scans job boards, scores openings, and drafts tailored resumes and cover letters (💼 Career).
- **[emili-kosik/admission-skills](https://github.com/emili-kosik/admission-skills)** - Tracks college deadlines, coaches essays, and runs mock admissions interviews (💼 Career).
- **[GaZmagik/iso-24495](https://github.com/GaZmagik/iso-24495)** - Rewrites writing, code, and documents to ISO 24495 plain-language rules (⚙️ General-Purpose).
- **[jacquardlabs/study-skills](https://github.com/jacquardlabs/study-skills)** - Turns lecture slides into flashcards, quizzes, and study milestones (📋 Study & Productivity).
- **[JeanDiable/academic-research-plugin](https://github.com/JeanDiable/academic-research-plugin)** - Plugin for literature surveys, paper reviews, and citation management (🔎 Research).
- **[jeffersongoncalves/claude-code-obsidian-notes](https://github.com/jeffersongoncalves/claude-code-obsidian-notes)** - Persists documentation, decisions, and summaries as notes in an Obsidian vault (📝 Note-Taking).
- **[jgcosme/claude-obsidian-memory](https://github.com/jgcosme/claude-obsidian-memory)** - Keeps git-tracked, Obsidian-friendly notes with auto-journaling across sessions (📝 Note-Taking).
- **[JoshuaOliphant/claude-plugins - mochi-creator](https://github.com/JoshuaOliphant/claude-plugins/tree/main/plugins/mochi-creator)** - 🔑 Creates evidence-based spaced-repetition flashcards and pushes them to Mochi (📋 Study & Productivity).
- **[JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)** - Compresses agent responses into concise caveman-style language, reducing token usage while preserving technical accuracy (⚙️ General-Purpose).
- **[K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)** - 140+ science skills covering biology, chemistry, medicine, and 100+ scientific databases (🔎 Research).
- **[kepano/obsidian-skills](https://github.com/kepano/obsidian-skills)** - Reads, writes, and organizes Obsidian notes, canvases, and databases via the Obsidian CLI (📝 Note-Taking).
- **[makenotion/claude-code-notion-plugin](https://github.com/makenotion/claude-code-notion-plugin)** - 🔑 Searches, creates, and edits Notion pages and databases from Claude Code (📝 Note-Taking).
- **[obra/superpowers](https://github.com/obra/superpowers)** - 20+ skills for spec-to-code workflows with TDD, brainstorming, and subagent-driven planning commands (⚙️ General-Purpose).
- **[olegvg/resume-tailor-plugin](https://github.com/olegvg/resume-tailor-plugin)** - Claude Code plugin that tailors your resume to a job post (💼 Career).
- **[shinchit/gtd-zettelkasten](https://github.com/shinchit/gtd-zettelkasten)** - Builds a linked Zettelkasten note vault from daily GTD captures (📝 Note-Taking).
- **[shnavii11/opportunity-finder](https://github.com/shnavii11/opportunity-finder)** - 🌐 Finds internships and hackathons matched to your resume, discovery only (💼 Career).
- **[tydev-new/10xcolleges](https://github.com/tydev-new/10xcolleges)** - Builds a balanced reach/target/safety college list with cited research and coaching (💼 Career).
- **[WenyuChiou/zotero-skills](https://github.com/WenyuChiou/zotero-skills)** - Searches, tags, and organizes Zotero references from your agent (🔎 Research).
- **[yarikleto/claude-teacher-plugin](https://github.com/yarikleto/claude-teacher-plugin)** - Tutors any subject via Socratic quizzes, flashcards, and progress tracking (📋 Study & Productivity).

</details>

---

## Compatibility Paths

Install a skill by copying its folder into the path for your tool:

| Tool | Project path | Global path | Docs |
| --- | --- | --- | --- |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` | [Skills docs](https://code.claude.com/docs/en/skills) |
| Cursor | `.cursor/rules/` | `~/.cursor/rules/` | [Cursor rules](https://cursor.com/docs/rules) |
| GitHub Copilot | `.github/copilot-instructions.md` | N/A | [Copilot custom instructions](https://docs.github.com/en/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot) |
| Gemini CLI | `.gemini/skills/` | `~/.gemini/skills/` | [Gemini CLI Agent Skills docs](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/skills.md) |

Claude Code plugins (full bundles) install via `.claude-plugin/marketplace.json`. See the [Claude Code plugin docs](https://code.claude.com/docs/en/plugins). Cursor, Copilot, and Gemini CLI have no equivalent bundle format: pull the individual skill files out of the plugin's folder and drop each one into that tool's path above.

---

## Security Notice

> [!WARNING]
> This list curates links; it does not vet or host the code behind them. Before installing any skill or plugin:
>
> - **Read the source.** A skill or plugin runs with the same permissions as your coding agent.
> - **Check the author and repo activity.** Prefer maintained repos with real usage over brand-new, unreviewed ones.
> - **Never paste credentials, exam content, or personal data** into a skill you have not read.
>
> Found a listed entry that looks unsafe or abandoned? Open an issue or PR removing it.

---

## Quality Standards

Every entry in this list meets all of the following:

- [ ] **Public repo** - cloneable without requesting access. A few entries link to [officialskills.sh](https://officialskills.sh) instead of a GitHub repo directly (`anthropics/*`, `openai/*`, `huggingface/*`, `googleworkspace/gws-*`) — that's fine as long as the page is public and the skill's source is inspectable there; it does not need its own separate GitHub repo.
- [ ] **Documented** - has a README or SKILL.md explaining what it does and how to install it.
- [ ] **Works** - built for at least one of the tools in the compatibility table above.
- [ ] **Real, not a stub** - actual working skill, not a placeholder created to pad this list.
- [ ] **Short description** - one line, plain language, no marketing copy.

---

## Contributing

PRs adding a skill or plugin are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the entry format and PR checklist.

## Contributors

Thanks to everyone who has added a skill, fixed an entry, or improved the format. See [CONTRIBUTORS.md](CONTRIBUTORS.md) for maintainers and how to get listed.

[![Contributors](https://contrib.rocks/image?repo=StudentSuite/awesome-skills-plugins-for-students)](https://github.com/StudentSuite/awesome-skills-plugins-for-students/graphs/contributors)

## More from StudentSuite

Looking for software, tools, textbooks, and other resources beyond skills and plugins? See the sibling list: [awesome-student-resources](https://github.com/StudentSuite/awesome-student-resources).

## Sister lists

- [awesome-student-resources](https://github.com/StudentSuite/awesome-student-resources) - Tools, textbooks and channels for students.
- [awesome-study-resources](https://github.com/StudentSuite/awesome-study-resources) - Exam and subject study material.

A resource isn't meant to appear on more than one of these three lists. See [CONTRIBUTING.md](CONTRIBUTING.md#overlap-with-the-sister-lists) for how overlap is decided.

## License

Released under the [MIT License](LICENSE). The license covers this list itself (README, CONTRIBUTING.md, curation structure), not the skills and plugins linked from it. Each of those is owned and licensed by its author in its own repo.
