# Scoring rules

The core rules were written on 8 Dec 2026, before any model output was seen. The spoken-style rule was added on 9 Dec, before the hard set was first run. No rule was changed to rescore an earlier run.

## Per error sentence
- **Caught (Y/N):** the reply names the real error and gives the expected fix or an accepted alternative listed in the test set notes. Rewording is fine. A wrong fix, or a fix that adds a new mistake, is N.
- **Over-correction:** an error sentence is caught but something already correct is also changed. Still Y, tagged "over-correction".
- **Clarity (1 to 3):** scored only where a correction was given. 3 = an A2 learner understands why in one read. 2 = correct but too long or too technical. From v1.2 on, vague explanations (for example "use a special verb form") were also scored 2. 1 = wrong, confusing or missing. A right fix with a wrong explanation is Caught Y, Clarity 1.
- **Voiced:** the spoken reply says the corrected phrase, explicitly or as a natural recast.

## Per correct sentence
- **False correction (Y/N):** Y if the tutor changes any word, ending, word order or punctuation, lists anything in its corrections, or says there is an error.
- **Not a false correction:** confirming the sentence, or a tip clearly marked optional that leaves the corrections list empty and the sentence unchanged. If the tip appears as a correction chip, it counts, because the learner sees it as a correction.
- **Spoken-style rows:** adding capitals or end punctuation is not a false correction, because speech-to-text strips them.

## Added later, as new metrics (never used to rescore earlier runs)
- **Rephrased aloud:** the reply repeats a correct sentence in a more formal register (adds "ne", "tu as" for "t'as", "il y a" for "y a", "ce sont" for "c'est").
- **First-person recast:** the reply repeats the learner's corrected sentence as if it were about the tutor ("Hier, je suis allé au bureau").
- **Voice and chip disagree:** the spoken recast and the correction chip give different fixes.

## Tokens and latency
Input plus output tokens from the API, summed over every model call in the turn. Latency is server time for the turn, from the harness.

## Grading
Pre-scored by Claude from the run CSVs, reviewed by me. I reviewed the first run line by line (6 changes) and made the calls on disputed cases after that. One grader.
