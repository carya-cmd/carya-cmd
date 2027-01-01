# Independent replication

## Apply the Matrix

Choose a public or fictional case in [one of eight fields](https://carya-cmd.github.io/on-human-modeling/matrix/#fields) or start with your own. Keep your original question and first proposed answer.

1. Identify the Matrix entry by code and paper. For [L4.11](https://doi.org/10.5281/zenodo.24204279), distinguish the moment the audience sees the key from the moment Lena finds it.
2. Specify what you will change and what you will hold fixed. In the film, move just one shot. Before showing either cut, write down what would count against your interpretation.
3. Record the new question, the result, a competing explanation and the limits of the comparison. If you already had the same idea, say so.
4. Try a fresh case without the prompts. Describe what you could do independently. An illustration in one field leaves transfer to another an open question.

[First application](https://carya-cmd.github.io/on-human-modeling/matrix/first-application.html) · [Fillable worksheet](https://carya-cmd.github.io/on-human-modeling/matrix/Matrix_of_Relations_A_First_Application.pdf) · [Citation and permissions](https://carya-cmd.github.io/on-human-modeling/matrix/#cite)

## Check the published tools

**Open for independent replication.** Can a model give the same answer twice and be wrong both times? Judgment Guard counts agreement and correctness separately. The other four projects let you check a scoring rule, a disclosure rating, a quotation or a decision under stated conditions.

## Verify a copy

Use a complete copy of the project you want to examine. Record the commit and the version in its `CITATION.cff`. A release tag and the current branch can differ. The commands below target the January 1, 2027 main-branch editions. Run each from **that project's root** with the indicated runtimes installed. The checks need no external API, model weights or account.

Before editing, check the files listed in the project's `SHA256SUMS` with GNU Coreutils.

```sh
sha256sum --check --strict --quiet SHA256SUMS
```

Judgment Guard also has separate lists for its browser pages and evaluation suite.

```sh
(cd docs && sha256sum --check --strict --quiet SHA256SUMS)
(cd evaluation && sha256sum --check --strict --quiet SHA256SUMS)
```

A successful check exits with status 0 and prints nothing. If a file differs, check the revision and line endings before interpreting results. A matching digest establishes agreement with the listed bytes. It cannot establish the accuracy of a claim.

## Reproduce a result

### [Judgment Guard](https://github.com/carya-cmd/judgment-guard) · Python 3.11+

```sh
python3 -B check.py
```

Expect `54 of 54 claims hold`, agreement with the stored results and `Everything holds.` The suite uses a local test server for a simulated request. It grades stored outputs without querying a model. Run `python3 -B check.py --challenge` separately. All 51 record-based checks should detect at least one deliberate change each. Three enumerate all possibilities. These findings concern the recorded cases and models.

### [Interactive Research Lab](https://github.com/carya-cmd/on-human-modeling) · Node.js 18+

```sh
node tests/check.cjs && node tests/cases.cjs && node tests/workbook.cjs && node tests/directory.cjs
```

Expect 43 configurations, six cases, 24 answers and 72 options, followed by workbook and directory checks. The directory contains 19 entries. The checks compare the teaching examples with their answer keys and publication map. The lab pairs fictional decisions with documented events. Its scores describe agreement with the stated rules.

### [Warrant Handoff Benchmark](https://github.com/carya-cmd/warrant-handoff-benchmark) · Python 3.10+

```sh
python3 -B benchmark.py verify && python3 -B benchmark.py baseline
```

Expect 24 prompts in eight matched triples. The constant *Probable* answer falls within all 24 allowed ranges. Confidence rises above both alternatives in zero triples. This synthetic baseline shows how a score can conceal insensitivity to evidence. No model performance is inferred.

### [Decision Authority Index](https://github.com/carya-cmd/decision-authority-index) · Python 3.9+ and Node.js 18+

```sh
python3 -B check.py && node test.js
```

Expect 226 published scores, 904 component ratings, agreement across the CSV, JSON and browser data, and 112 combinations passing across eight fictional scenarios. The ninth exercise follows published corrections. The ratings concern public disclosures. For a specific finding, cite its report, edition and page.

### [Witmark Verifier](https://github.com/carya-cmd/witmark-verifier) · Python 3.11+ and Node.js 22+

```sh
python3 -B conformance/run.py python && python3 -B conformance/run.py javascript
```

Expect `176 cases, 0 failures` from each implementation. These include deliberate failures the verifier should identify. A conforming record can still support a poor inference.

## Check a record in a Python pipeline

From the Witmark root, use the existing [Python interface](https://github.com/carya-cmd/witmark-verifier/blob/main/witmark/__init__.py) to inspect the [altered quotation](https://github.com/carya-cmd/witmark-verifier/blob/main/examples/changed-quote.json).

```python
from witmark import load, validate

report = validate(load("examples/changed-quote.json"))
print(report.ok)
print([error["rule"] for error in report.errors])
```

Expect `False` and a list containing `T8`. The source records a change in review time. The altered quotation claims a change in costs. Preserve the warnings alongside errors when passing a report to a reviewer.

## How to extend this

**Judgment Guard.** In a separate test, follow the `goal()` example in [series.py](https://github.com/carya-cmd/judgment-guard/blob/main/series.py). Choose two visits so the earlier one takes longer to reach. Use `Test.add` to assign four distinct IDs covering both stated goals and both display orders. In `facts`, keep the menu fixed and vary `goal` and `order`. Give each option its meaning in `names` so switching A and B leaves the visit identifiable. Set `decides` to `["goal"]` and `no_say` to `["order"]`. Call `verify(test)` to check the prompt differences. Pass `grade(test, answers)` a dictionary mapping each ID to its chosen letter.

These are metamorphic checks. Change one fact at a time. The correct visit should change with the goal and stay fixed when the order changes. Report answers right out of four, goal changes followed out of two and order changes held steady out of two. A pair counts as followed only when both answers are correct. A model can stay steady by choosing the wrong visit twice.

**Decision Authority Index.** Propose a fictional checkout case in which a hold expires at the exact minute review ends. Specify who gets the item at equality and what happens one minute either side. Keep the price policy fixed. For an authorized implementation, follow scenario 8 in [scenarios.js](https://github.com/carya-cmd/decision-authority-index/blob/main/docs/scenarios.js). Match field names and option order in the page controls. Add independent expected outcomes in [test.js](https://github.com/carya-cmd/decision-authority-index/blob/main/test.js), recalculate the expected combination count and rerun both checks. Keep hypothetical policies separate from provider ratings.

**Report an extension.** Preserve the original records. Give the revision, runtimes, changed condition, expected result, observed result and denominator. Use synthetic or permitted material. A useful counterexample identifies the smallest change that breaks the proposed rule.

## Reuse

The [Matrix of Relations dataset](https://doi.org/10.5281/zenodo.24225361) is licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). **Commercial use of the Matrix dataset requires separate permission from [Alexandra Cary](https://www.alexandracary.com/#contact).** For noncommercial reuse, credit Alexandra Cary, link the license and indicate changes. Cite the entry and its paper. The software licenses below apply to the materials named in each project.

[Judgment Guard](https://github.com/carya-cmd/judgment-guard/blob/main/LICENSE-DATA.md) uses MIT for its Python programs and CC BY-NC 4.0 for original research materials. Witmark uses [Apache 2.0](https://github.com/carya-cmd/witmark-verifier/blob/main/LICENSE) for code and examples and [CC BY 4.0](https://github.com/carya-cmd/witmark-verifier/blob/main/LICENSE-SPEC) for the record specification. The [Lab](https://github.com/carya-cmd/on-human-modeling/blob/main/NOTICE) and [Index](https://github.com/carya-cmd/decision-authority-index/blob/main/README.md#citation-and-related-work) reserve rights in original material except where stated. [Warrant](https://github.com/carya-cmd/warrant-handoff-benchmark/blob/main/NOTICE.md) carries no general open license. Third-party terms remain in effect. This guide grants no additional permissions.
