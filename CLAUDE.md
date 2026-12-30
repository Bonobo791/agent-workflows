# CLAUDE.md

@AGENTS.md

## Claude Code notes

- Use the Read tool before Edit or Write on any existing file.
- For commits and PR footers, use the attribution lines from the session's attribution reminder, and only those.
- Create campaigns only with the commands in AGENTS.md. Do not hand-write `APPROVED` files.
- A live run of `run` spends money (Claude calls, ElevenLabs voiceovers). Do not start one without the owner's go-ahead.

## Test rule

Test core mechanics, not scenarios. Test each mechanic in isolation with invariants (rules that always hold) and metamorphic properties (change one input, check the direction of the result) over generated inputs. Never assert on one named scenario, date, seed or exact outcome. Every test must fail when its mechanic is broken.
