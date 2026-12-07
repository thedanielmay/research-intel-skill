# Changelog

## 1.1.1 - 2026-12-07

- The version and tag gate now travels with the repo. `scripts/hooks/pre-commit` runs the agent-tools skills checker, and `scripts/install-hooks.sh` links it into `.git/hooks`, which a clone does not carry. `SKILLS_CHECK` points the hook at a copy of the checker kept elsewhere.

## 1.1.0 - 2026-11-26

- Joined the company and topic agent dispatch guides into `references/shared/agent-dispatch.md`, removed the two old files and updated every reference to them.
- Added `references/topic/investigation-setup.md` with the dependency check, disambiguation, invocation and folder structure moved out of `references/topic/skill.md`, and pointed the topic mode files at it.
- Matched the `expert-panel`, `document-skills:pdf` and `data-visualization` install blocks in the company setup file to the topic wording.
- Rewrote the Wave 2 threshold gate line in `references/shared/INTELLIGENCE-STANDARDS.md` as one rule with the company and topic minimums.
- The tool check runs after the user confirms the Scoping Document.
- A request for both modes runs company mode to the end, then topic mode, in every file.
- The topic Scoping Document asks for the purpose and the end consumer.
- Step numbers, section pointers, tables and one OSINT sentence read correctly.
- Agent briefs for Tier 4 name the sources the user approved for the browser.
- Topic mode runs its dependency check first, and Phase 0 owns the Scoping Document in both modes.
- The scraping service guide covers keys for other services and warns about quotes, backslashes and line breaks.

## 1.0.0 - 2026-11-26

- Combined company-intel and topic-intel into one research-intel skill. The router dispatches to the company and topic bodies under `skills/research-intel/references/`.
- Moved the three shared reference files into `references/shared/` and copied each once after checking that both sources were identical.
- Moved the company and topic reference files, plus the files that sat beside each old SKILL.md, into `references/company/` and `references/topic/`.
- Did not copy the superseded `references/expert-panels.md`. The Phase 11 QA pointers now name `company-expert-panels.md`.
- Fixed every internal file path to the new layout. Replaced em dashes and en dashes inside printed code block templates only.
- Did not copy metadata.json files.
- Helper agent briefs state the highest web layer, the paid service answer and the sensitive investigation answer.
- A captcha or bot check page is a gap. The user is asked before a paid service call, and is told about every source that stays blocked.
- Revenue Discovery uses the browser only after a yes.
- Every key check covers the same four services and never prints a key. Keys stay in environment variables and out of the research log.
- Added `skills/research-intel/SKILL.md`: mode choice, the shared stop gates and rules, and the reading list for each mode.
- A change of mode now starts the new mode at its own Phase 0, with its own gates.
- Replaced the old skill names with `research-intel` company mode or topic mode. Removed the company dependency on the old topic skill, because both are now one skill.
- Changed rule: Layer 4 (browser) is now an automatic fallback when a web search or fetch fails. It no longer needs a yes for each source. Tier 1 and Tier 2 still never use it. Login, captcha, terms of service, rate limit and sensitive investigation rules still apply. Paid scraping services stay opt in.
- Added a line on how to ask at a stop gate.
- Fixed the tier line in agent briefings, which forbade the wrong layer.
- Added the purpose based interactive panel rules from the old company expert panels file to `references/company/company-expert-panels.md`.
