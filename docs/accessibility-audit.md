# Accessibility audit and evidence register

Baseline inventory: 2026-11-29; source ref ae64c0d1566f958e2554e04119efb138c46757e8.

- Scope: Educational SDD materials, Remotion/video content and generated media.
- Verified inventory: repository source inspected; no standalone web page selected.
- Initial conformance: **unknown**. No manual assistive-technology tests or browser results recorded as of proposal.
- Priority assessment: Captions, transcript, descriptive narration, contrast, motion and accessible alternatives to diagrams and video. Rendered video and audio require manual review; no browser scan selected.

## Acceptance matrix

| Check | Method | Initial status |
| --- | --- | --- |
| Policy, reporting and ownership | CI structure check | Pending CI |
| Semantic labels, contrast and HTML rules | Project-specific evaluation | Pending |
| Keyboard / focus and no trap | Manual keyboard test, where applicable | Pending |
| Screen reader and text scaling | NVDA/VoiceOver or platform equivalent | Pending |
| Motion, non-color cues, alternatives | Manual evaluation including reduced motion | Pending |
| Critical user journeys or content | Manual task-based review using synthetic data | Pending |

## CI and release gate
The separate accessibility baseline workflow enforces existence of the policy sections. It does not test the rendered application, media or CLI behavior. Existing workflows are unchanged. Review actual artifacts and classify findings before introducing a regression threshold; do not mark a release accessible solely from a green workflow. Keep reports free of secrets and private data.

For every subsequent evaluation record date, commit, test environment, exact scope, findings, manual result, issue links and remediation verification. Escalate critical issues and document exceptions with owner and review date.
