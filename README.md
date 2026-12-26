# Analytic Methods & Forecasting Advisor

I ask what would count as a resolved event before I ask for a probability. A good explanation of an outcome can coexist with a poor forecast of it. I want a timestamp, a baseline and a rule for scoring both forecasts on the same cases.

If a specialist wins three difficult calls, I check how many easier calls disappeared from the comparison. A model that performs well on familiar offices can also fail at a new one. I would change the evaluation split when the decision moves to a new population.

I can audit a forecast record, compare explanations or test whether a decision survives a change in assumptions. I keep uncertainty about the evidence separate from the probability of the event.

**Define the event, preserve the forecast and score comparable cases.**

[Our center](#our-center) · [Our staff](#our-staff) · [How it works](#how-it-works) · [Research desk](#from-our-research-desk) · [Uses](#use-it-for) · [Installation](#installation-and-use) · [Examples](#example-requests) · [Files](#repository-layout) · [Sources](#sources-and-their-responsibilities) · [Validation](#coverage-and-validation) · [Limits](#limits) · [License](#license)

## Our center

**Ariel Intelligence & Consulting Group** is an AI think tank. Its **Center for Analytic Methods and Forecasting** helps analysts test competing explanations and judge predictions. Our AI advisor examines expert confidence, Bayesian models and forecast performance against a baseline.

**Ariel Lee, Group Director**, sets the research agenda and standards. **Codex, Director of Analysis**, leads the inquiry. You set the priorities and decide whether to act.

```mermaid
flowchart TD
    accTitle: Center for Analytic Methods and Forecasting
    accDescr: The Group and analytical lead organize the work across 2 areas of inquiry.
    team["Ariel Intelligence & Consulting Group<br/>Ariel Lee · Group Director"] --> unit["Center for Analytic<br/>Methods and Forecasting"]
    unit --> chief["Codex · Director of Analysis"]
    chief --> work["Research and review"]
    work --> d0["Hypotheses &<br/>Sensitivity"]
    work --> d1["Forecast Review"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class team,unit lead
    class chief,work desk
    class d0,d1 staff
```

## Our staff

I can handle a question directly or bring several of these methods to the same decision. The chart shows how the work is organized. Each desk has a [method in the skill](SKILL.md#choose-a-method). The authors below contribute through their published work and have no personal role in an assignment.

| Desk | Question it resolves |
| --- | --- |
| **Hypotheses & Sensitivity** | How robust is the conclusion? |
| **Forecast Review** | How should we record, resolve and learn from a prediction? |

## How it works

**Did the specialist earn a better score?**

```mermaid
flowchart TD
    accTitle: Analytic Methods & Forecasting workflow
    accDescr: Claim or forecast. Set baseline and cutoff. Test competing accounts. Can the event resolve? Record a probability. Give conditional scenarios. Review evidence and errors.
    case0["Claim or forecast"] --> frame["Set baseline and cutoff"]
    frame --> check0["Test competing accounts"]
    check0 --> choice{"Can the event resolve?"}
    choice -->|Yes| left0["Record a probability"]
    choice -->|No| right0["Give conditional<br/>scenarios"]
    left0 --> result0["Review evidence and<br/>errors"]
    right0 --> result0

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class frame,result0 lead
    class left0,right0 desk
    class case0,check0,choice staff
```

Suppose the forecast was 0.7 and the event occurred. Its binary Brier loss is 0.09. A baseline of 0.5 loses 0.25. The specialist wins this pair. To investigate calibration, I’d collect the other forecasts near 0.7 and count how often they resolved positively.

## From our research desk

If an analyst overrides a monthly forecast, I keep both numbers, reconstruct what was known on the order date and ask whether the revision saved more than it cost.

Reconstruct a dated forecast log. Identify revisions made after the scoring cutoff and compare models on the same eligible events.

This is a proposed inquiry. Bring the decision date, the records you can share and any constraint that would rule out an option.

## Use it for

- Compare monthly forecasts against a seasonal benchmark at the order horizon.
- Decide whether another observation justifies its cost before the choice expires.
- Register forecasts and score paired predictions.
- Test a decision ranking under missing evidence or changing weights.
- Compare model predictions with expertise and evaluate generalization.

### Forecast register template

Start a new file for each project or return the rows as a table. Keep the source record intact. Use one convention throughout a comparison, record the baseline before resolution and append updates under the same event ID.

```csv
event_id,entry_type,recorded_at_with_zone,event,deadline_with_zone,resolution_source,exclusions,delay_and_void_rules,scoring_cutoff,scoring_convention,reference_class,baseline_probability,probability,reason_for_update,evidence_confidence,status,resolution_evidence,outcome,brier_score,baseline_score,review
```

## Installation and use

```bash
git clone https://github.com/ariel-lee-1023/Analytic-Methods-and-Forecasting-Advisor.git
cd Analytic-Methods-and-Forecasting-Advisor
```

Open the project in a host with skill discovery. The relative link at `.agents/skills/analytic-methods-and-forecasting-advisor` points to the root. For a manual installation, copy [SKILL.md](SKILL.md) and the complete [references/](references/) folder into a skill directory named `analytic-methods-and-forecasting-advisor`. Keep [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md) with distributed copies. Hosts without symlink support can read the root file directly.

Ask a question in the project or invoke `analytic-methods-and-forecasting-advisor` by name. **English is the default.** Request another language for any part of the response. The Markdown package works independently. No other Group project, private library, account with a specific research service or local file layout is required. Current research, software execution and access to private materials depend on the host and your permissions.

## Example requests

- “Could we have beaten last year’s same-month demand estimate using only the releases available when we ordered?”
- “Score this binary forecast log against the same dated baseline and flag ineligible rows.”
- “Critique a claim that a single correct prediction proves calibration.”
- “Should two observations at a new clinic override regional experience? Explain partial pooling and a test.”

## Repository layout

```mermaid
flowchart TD
    accTitle: Repository and discovery
    accDescr: The alias resolves to the root. Only the skill and relevant references are loaded for analysis.
    alias0["Discovery link"] -.-> root["Repository root"]
    root --> core["SKILL.md<br/>2 methods"]
    core -->|As needed| ref0["references/<br/>5 book files"]
    root --> support["AGENTS.md<br/>fidelity-ledger/<br/>README.md<br/>LICENSE and NOTICE.md"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class core,ref0 lead
    class root,alias0 desk
    class support staff
```

[Core skill](SKILL.md) · [Project instructions](AGENTS.md) · [Source selection](SKILL.md#loading-depth-host-agent-note) · [Maintenance records](fidelity-ledger/) · [Changelog](CHANGELOG.md)

Start with the question in the skill. Follow its loading table only when a source can change the answer. Keep maintenance records separate from ordinary analysis.

## Sources and their responsibilities

```mermaid
flowchart LR
    accTitle: Analytic Methods & Forecasting sources
    accDescr: Source choices for the five questions listed below.
    k0["Track record"]
    k0 --> s0["Tetlock"]
    k1["Bayesian<br/>prediction"]
    k1 --> s1["McElreath"]
    k2["Judgment and<br/>revision"]
    k2 --> s2["Tetlock and Gardner"]
    k3["Measurement<br/>value"]
    k3 --> s3["Hubbard"]
    k4["Seasonal<br/>comparison"]
    k4 --> s4["Hyndman and<br/>Athanasopoulos"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class k0,k1,k2,k3,k4 desk
    class s0,s1,s2,s3,s4 staff
```

| Author and source | Edition | Responsibility |
| --- | --- | --- |
| Philip E. Tetlock · [*Expert Political Judgment: How Good Is It? How Can We Know?*](references/reference-tetlock-expert-political-judgment.md) | Princeton 2005 with 2017 preface | Register claims, examine updating and compare performance against simple alternatives. |
| Richard McElreath · [*Statistical Rethinking: A Bayesian Course with Examples in R and Stan*](references/reference-mcelreath-statistical-rethinking.md) | CRC Press 1st ed. ©2016 | Specify a model, check predictions and examine pooling across groups. |
| Philip E. Tetlock and Dan Gardner · [*Superforecasting: The Art and Science of Prediction*](references/reference-tetlock-gardner-superforecasting.md) | Crown, 2015, eISBN 9780804136709 | Turn a large question into scoreable components and preserve how the odds changed. |
| Douglas W. Hubbard · [*How to Measure Anything: Finding the Value of Intangibles in Business*](references/reference-hubbard-how-to-measure-anything.md) | Wiley, third edition, 2014 | Estimate the avoidable loss before buying a signal. |
| Rob J. Hyndman and George Athanasopoulos · [*Forecasting: Principles and Practice*](references/reference-hyndman-athanasopoulos-forecasting.md) | [Third edition](https://otexts.com/fpp3/), OTexts, Melbourne, 2021. Online R and fable edition updated 5 December 2026, consulted 26 December 2026 | Compare forecasts at the required horizon using only information available at each origin. |

Tetlock evaluates recorded judgments against outcomes and alternatives. McElreath examines the assumptions that generate predictions. Predictive performance in a historical sample cannot by itself establish a causal explanation or decide which loss matters.

A daily tournament can reward recognizing a turn early. An inventory manager may have one deadline. A model can beat its seasonal benchmark after that deadline and still offer no savings. Keep the original snapshot, later revisions and decision cost separate.

## Coverage and validation

Three additional books extend the original pair. The online material covers selected sections of all 13 chapters of [Forecasting: Principles and Practice](https://otexts.com/fpp3/), third edition, and the relevant appendices, checked on 26 December 2026. See the [new editions](fidelity-ledger/intake-sources.json) and the [targeted reading report](fidelity-ledger/intake-reading-report.json).

The earlier two-book [reading record](fidelity-ledger/reading-report.json) covers 33,794 distinct lines of the supplied English Markdown editions, including source notes and front matter. The [coverage review](fidelity-ledger/coverage-audit.md) describes what was condensed, where editions were checked and what remains uncertain. Book references preserve their chapter or page locators. The [method notes](fidelity-ledger/method-origins.md) identify other analytical guides used to develop the procedures.

| Test set | Minimal role | Skill alone | With references |
| --- | ---: | ---: | ---: |
| Development | 9/10 | 10/10 | 10/10 |
| Reserved | 7/8 | 8/8 | 8/8 |

Each assignment has two criteria. The [case results and limitations](fidelity-ledger/evaluation.md) include the answers, files opened, prior scores and blind grading procedure. Each response received one review. A tie gives no evidence of added value. The small samples limit generalization.

[Package validation](fidelity-ledger/validation.json) · [Instruction scans](fidelity-ledger/scan.json) · [Edition records](fidelity-ledger/source-manifest.json)

## Limits

Forecasts require an explicit resolution source. Small samples limit inference about calibration. Numerical fitting requires data and a suitable environment. A register records work already done and schedules nothing.

## License

The [MIT License](LICENSE) covers Ariel Lee’s original instructions, documentation and synthesis. Books, quotations and third-party materials retain their own rights. This project distributes no source books. See [the notice](NOTICE.md) for attribution and scope.
