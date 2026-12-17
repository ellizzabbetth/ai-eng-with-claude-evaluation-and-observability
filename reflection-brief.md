# Reflection Brief

## What I ran

| System | Tests | mypy | ruff | Evidence |
| --- | --- | --- | --- | --- |
| 1. Policy extraction and routing | 48 passed | clean | clean | `evidence/system1/` |
| 2. Mortgage extraction | 25 passed | clean | clean | `evidence/system2/` |
| 3. Supply chain synthesis | 34 passed | clean | clean | `evidence/system3/` |

The configured reviewer model, `claude-sonnet-4-5-20250929`, was not available on the course endpoint. I replaced it with `claude-sonnet-4-6` in the code and tests.

## System 1: validated, routed pipeline

The live run (`--seed 42`) produced 9 routing decisions, all `human_review` (`system1/routing_decisions.json`). For POL-2025-002, no field was below the confidence threshold, but the independent reviewer disagreed on coverage limit and deductible. Routing on confidence alone would have auto-approved it. Coverage limit was disputed on 5 of the 9 policies.

Nothing was auto-approved, so the spot-check sampler had nothing to sample and the run saved no review decisions. I would check the disputed values against the source documents to learn whether the extractor is wrong or the reviewer is too strict.

**Perturbation:** the retry test for a missing required field passed. It expects escalation after exactly one API call, because retrying cannot recover information the document does not contain.

## System 2: schema-enforced extraction

The validator compares the sum of monthly income components with the total stated on the document. A difference above $1.00 is reported with both values, and neither is silently corrected. If no component or no stated total exists, it does not compare them, so missing data is not treated as a mismatch. This check covers monthly income only.

**Perturbation:** `income_sum_mismatch.txt` was flagged (calculated 9642.17, stated 10892.17, delta -1250.00). `appraisal_informal_sqft.txt` came back clean, which says nothing about its non-income figures.

In the replay runs, `appraisal_informal_sqft.txt` returned living area as the number 2400, `income_missing_bonus.txt` returned the bonus as null rather than zero, and `income_sum_mismatch.txt` was flagged with a delta of -1250.00. The missing-bonus document reports `consistent: true` although it has no stated total, so no comparison was made. A separate "not checked" status would make that clearer.

## System 3: multi-source synthesis

With all sources available, on-time delivery was Contested (95% in the supplier audit, 78% in logistics) and escalated.

**Perturbation:** with `--simulate-timeout`, the run still completed, named logistics as unavailable and listed late shipment count as Incomplete. However, on-time delivery moved to Well-Established at 95%, single source, with no escalation. Average lead time also dropped to a single source.

Losing a source made a disputed, high-impact metric look settled, and left only the more favorable figure. I would change the rule so that a high-impact metric is escalated when a source that normally reports it is unavailable, and is not labeled Well-Established on one source.

## What I learned

Each system needs a way to show doubt: a reviewer disagreement, an arithmetic mismatch or a missing source. System 3 shows that reporting a failure in a banner is not enough if the affected finding still reads as settled.

## Artifacts cited
- System 1: `system1/routing_decisions.json`, `system1/pipeline.txt`, `system1/perturb.txt`
- System 2: `system2/income_sum_mismatch.txt`, `system2/income_missing_bonus.txt`, `system2/appraisal_informal_sqft.txt`, `system2/perturb_own.txt`
- System 3: `system3/briefing.txt`, `system3/briefing_timeout.txt`

## Calibration
`system1/calibration.txt` uses synthetic labels, so it shows how the report works, not how accurate the model is. In that sample, auto premium amount had 0.90 mean confidence but 0.67 accuracy, which is the kind of overconfidence the report is meant to reveal.
