# AstroDaily content (private)

English and Hindi wording for the daily horoscope signals. The engine (public repo `AstroDailyAGPL`)
decides what is true about a day; these files say it in words.

## Format
Each file in `content/` is a JSON list of
`{"signal", "lang" ("en"|"hi"), "variant" (1..), "text", "status" ("draft"|"reviewed"|"retired")}`.
Slots like `{nakshatra}` are filled by the engine. Aim for 3 to 4 variants per signal and language.

## Workflow
1. Draft or edit a line. Keep status `draft`.
2. Check: from the engine repo, `python -m astrodaily.tools.import_content <path-to>/content --check`
   (lint, banned words, slots, coverage).
3. A Jyotish reviewer approves meaning and tone; a native Hindi reader approves Hindi. Then set `reviewed`.
4. Import: `python -m astrodaily.tools.import_content <path-to>/content --version <label>` with `DATABASE_URL`
   set. Nothing with status `draft` reaches users unless `CONTENT_ALLOW_DRAFT=true`.

## Rules of tone
Calm and practical. "Suits" and "go easy", never luck. No illness, loss, accident or death. No certainty
words. Never "ancient" or "classical". Under 160 characters.

Status: 3 variants per signal and language (378 lines), all model-drafted and unreviewed. Hindi needs a native reader.
