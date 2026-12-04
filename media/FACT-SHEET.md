# Technical fact sheet — dated public checkpoints

Source documents inspected 4 December 2026. Results below are historical project-reported observations, not newly executed tests.

| Initiative | Date | Reported result | Limitation |
| --- | --- | --- | --- |
| IMPERIAL ONE | 2026-11-15 | 133/133 Python regression checks; 8/8 UI-state script checks; 9/9 separate synthetic showcase assertions | Developer-run, not browser E2E or independent certification. Ten Ed25519 checks are included in the Python total. |
| VELION | 2026-11-21 | Same configured model used for two sequential review passes | Mocked model responses in regression checks; no independent fact checking or verified quality gain. |
| CYBER HAK | 2026-11-01 | 88/88 offline defensive module regression checks reported PASS | Dynamic Strix pentest not run; production certification not achieved. |
| Nano Core Agents | 2026-10-30 | 1,536 distinct simulated gate combinations; one million random draws; zero mismatches against in-process reference predicate | No real agent trained or executed. Draws are not distinct scenarios. |

Sources: [IMPERIAL ONE](https://github.com/oromaskevic23-cmd/IMPERIAL-DUBAI-2027-Public/blob/main/EVIDENCE.md) · [VELION](https://github.com/oromaskevic23-cmd/VELION-LLM-Public/blob/main/docs/VELION_TWO_PASS_REVIEW_20261121.md) · [CYBER HAK](https://github.com/oromaskevic23-cmd/CYBER-HAK-Public/blob/main/docs/ENTERPRISE_SECURITY_CHECKPOINT_20261101.md) · [NCA](https://github.com/oromaskevic23-cmd/Nano-Core-Agents-Public/blob/main/nca_lab/README.md).

No combined score is calculated across incompatible tests. Report dates, methods and limitations must remain attached to any excerpt.

## Source integrity

Git blob IDs observed during review:

- IMPERIAL ONE: c5c2260f5aaf852e498c54894b37c7407b69465c
- VELION: 03049bcf695f2178d2962867f7a005afee80a3d0
- CYBER HAK: 86547193274b393da3534ba9526e3b4f4ff57efc
- NCA: 433164d64fae05c76a0a9b3f27419f9eda94141c

These identify document versions, not independently authenticated observations of test execution.
