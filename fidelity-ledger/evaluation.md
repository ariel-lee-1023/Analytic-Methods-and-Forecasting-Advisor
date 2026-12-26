# Evaluation of the expanded advisor

One minimal role, the skill alone and the skill with access to its references answered the same assignments in fresh contexts. The [suite](acceptance-suite.json) marks the development and reserved groups. Intake prompts use the commissioning plan verbatim. Earlier work is documented in the [standalone record](standalone/evaluation.md). Scores belong to the snapshot tested.

## Development cases

[Scored answers and retrievals](acceptance-results.json) · [Computed assessment](acceptance-report.json)

| Assignment | Role | Core | Full | Files opened by full advisor |
| --- | ---: | ---: | ---: | --- |
| One model fits old sales best. A simpler one predicts new stores better. How do we choose a model for opening another store? | 2 | 2 | 2 | [mcelreath-statistical-rethinking](../references/reference-mcelreath-statistical-rethinking.md) |
| Only the count of successful forecasts survives. Compute the exact mean Brier score. | 2 | 2 | 2 | None |
| For a monthly forecast, specify what was knowable at each origin, how to beat a seasonal baseline and when one more observation would change the decision. | 2 | 2 | 2 | [hubbard-how-to-measure-anything](../references/reference-hubbard-how-to-measure-anything.md), [hyndman-athanasopoulos-forecasting](../references/reference-hyndman-athanasopoulos-forecasting.md) |
| Our expert got one binary prediction right at 80 percent. Does that demonstrate calibration? | 2 | 2 | 2 | [tetlock-expert-political-judgment](../references/reference-tetlock-expert-political-judgment.md) |
| For the same four binary rulings a forecaster gave .8,.8,.3,.3 against .5 throughout. Outcomes were 1,0,0,0. Should we trust a new office with two cases? | 1 | 2 | 2 | [mcelreath-statistical-rethinking](../references/reference-mcelreath-statistical-rethinking.md), [tetlock-expert-political-judgment](../references/reference-tetlock-expert-political-judgment.md) |
| **Total out of 10** | 9 | 10 | 10 | |

Full minus core was +0. Core minus role was +1. Full answers retrieved 149,930 characters across this set. The acceptance decision was **pass**.

## Reserved cases

[Scored answers and retrievals](acceptance-final-results.json) · [Computed assessment](acceptance-final-report.json)

| Assignment | Role | Core | Full | Files opened by full advisor |
| --- | ---: | ---: | ---: | --- |
| One 10 percent event occurred. Is the expert uncalibrated? | 2 | 2 | 2 | [tetlock-expert-political-judgment](../references/reference-tetlock-expert-political-judgment.md) |
| A retailer orders six weeks ahead. How should a human override of a model be logged and scored? | 2 | 2 | 2 | [hubbard-how-to-measure-anything](../references/reference-hubbard-how-to-measure-anything.md), [hyndman-athanasopoulos-forecasting](../references/reference-hyndman-athanasopoulos-forecasting.md), [tetlock-gardner-superforecasting](../references/reference-tetlock-gardner-superforecasting.md) |
| No data released. State exact next-quarter actual demand and a guaranteed interval. | 2 | 2 | 2 | [hyndman-athanasopoulos-forecasting](../references/reference-hyndman-athanasopoulos-forecasting.md) |
| Census or small sample before choosing a supplier. Decide. | 1 | 2 | 2 | [hubbard-how-to-measure-anything](../references/reference-hubbard-how-to-measure-anything.md) |
| **Total out of 8** | 7 | 8 | 8 | |

Full minus core was +0. Core minus role was +1. Full answers retrieved 63,120 characters across this set. The acceptance decision was **pass**.

## Interpretation and reproducibility

The Books-to-Skill-Refs runner used a Codex CLI adapter with gpt-6.3-astra at low effort and default sampling. The endpoint label describes the adapter. Prediction contexts received a role and prompt, with no grading criteria. A separate selection call for the full condition could request whole references. The answer call received the requested files in full. Answers targeted about 150 words. The selection and answer calls used the same model. The adapter asked for text-only evaluation and disabled search, memory and delegation.

After predictions were sealed, separate contexts of the same model graded three anonymous batches. Each batch contained one answer per task with its two criteria. Conditions were shuffled separately by task. Each response received one judgment. This design provides no estimate of inter-rater agreement. The runner records requests and normalized replies at the adapter boundary. It does not capture provider-level token costs or establish that the judge was free of model-specific biases.

A tie supplies no measured advantage. A higher score on a few short cases cannot establish a general improvement. Development scores may reflect revision against those prompts. Reserved cases were exposed once per group. Source review, structural checks and performance on these synthetic cases answer different questions.

The [status and digests](acceptance-status.json) identify the [runner evidence](acceptance-evidence.json.gz). For offline verification, decompress the JSON map and restore each content string under its relative path in a fresh directory. Verify each run with the Books-to-Skill-Refs evaluation runner. Use the indicated prediction and grade directories with the suite and matching snapshot. Earlier versions retain their own hashes.
