# QA and testing

The reviewed plugin package contains a 20-question evaluation set and an offline script self-test. Their presence does not mean they have been run for this repository or that a score has been achieved.

## 20-question evaluation set

The package's `evals/README.md` describes 20 prompts across Quick, Standard, and Deep work, covering macroeconomics, finance, literature, industry, marketing, strategy, ESG, HR, supply chains, policy, and technology. Two trap questions check that the plugin does not invent data for a made-up brand and does not present a future forecast as actual data. The question text remains in the package and is not duplicated here.

The package rubric scores seven dimensions from 0 to 2 each (maximum 14): factual accuracy, citation accuracy, recency, completeness, source quality, analysis, and efficiency/UX. Its method is to run every question in a fresh chat, keep each run folder, and compare scores between versions. For each run, it recommends opening cited URLs and checking five summary figures for value, unit, and period.

No evaluation run or score is claimed in this repository. A score should be published only with the version, question set, run records, and spot-check evidence.

## Offline script self-test

The package includes `skills/research/scripts/selftest.py`; the package evaluation README documents running it from the package root:

```text
python3 skills/research/scripts/selftest.py
```

The script is described as requiring no network or API keys. Its seven checks cover IMF input parsing, AI-response JSON parsing, Excel data-pack generation, audit formulas and coverage, Word report generation with QA, FRED offline CSV/JSON parsing and keyless URL generation, and chart gaps not being treated as zero. It reports individual PASS/FAIL results and writes temporary files.

This repository does not include that script or the evaluation set. The self-test was not run as part of this documentation change, and no PASS result is asserted here. If the package changes, run the packaged test in its own approved environment and report the actual output.
