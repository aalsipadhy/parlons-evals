# Change log

One change per version, each in its own commit, then all tuning sets rerun. Changes are described in plain words; the full prompt text is not published.

| Version | Date | What changed | Why | Outcome |
| --- | --- | --- | --- | --- |
| v1 | 9 Dec 2026 | Baseline | | 27/27 errors caught; fix voiced 15/20 main, 3/7 hard; clarity 2.8 |
| v1b | 9 Dec | No change, rerun | Measure noise | 0 of 30 verdicts changed |
| v1.1 | 9 Dec | Spoken reply recasts the corrected phrase, no grammar talk out loud | Reply skipped the fix in 9 of 27 errors | Kept (run together with v1.2) |
| v1.2 | 9 Dec | Corrections explained in plain English, short, one minimal fix | Explanations leaned on jargon | Kept: voiced 100%, jargon gone, some explanations now vague; tokens up about 39% |
| v1.3 | 9 Dec | Spoken reply never rephrases a correct sentence; dropped "ne" and "on" for "nous" are normal | Tutor repeated correct casual sentences back more formally | Kept: rephrased aloud 5/19 to 2/19 |
| v1.3.1 | 10 Dec | Recasts keep the rest of the learner's words as said | Recasts made casual speech formal | Reverted: target missed; first-person recasts 5/20 to 12/20; a false correction returned |
| Merged | 10 Dec | One model call returns reply and corrections together, behind a flag | Two parallel calls never see each other, so voice and chips can disagree | Not shipped: 33/35 caught (corrections copied the reply's tu/vous) |
| Merged + M4 | 10 Dec | Corrections keep the learner's own subject and person | Fix the merged call's wrong-person corrections | Not shipped: 34/35 caught, below the 35/35 rule set before the run |
| v2 | 10 Dec | Frozen: two-call design with v1.1, v1.2, v1.3 | | Held-out: fix voiced 60% to 100%, clarity 2.4 to 3.0, caught 5/5 both |
