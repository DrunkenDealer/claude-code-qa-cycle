# Bug report checklist

Use this checklist for drafts and reviews. Assess the supplied evidence, not
just the presence of headings. Record unknowns separately from defects in the
report. Team requirements take precedence over the illustrative field list.

1. **Title**: names the location, triggering action or condition, and concrete
   observable failure. Claims about requests or data loss require evidence.
2. **Structure**: the problem and the Preconditions, Steps to reproduce,
   Expected result, and Actual result sections are easy to find.
3. **Reproduction context**: platform, device/OS or browser/version, exact
   app/build, environment, relevant flags/mocks, object state, and test data
   are sufficient for the scenario. Supplied fixtures have a stated purpose.
4. **Steps**: ordered actions form a possible complete route from the entry
   point to the failure. Intermittent reproduction is qualified; each scenario
   has its own conditions, results, and evidence.
5. **Expected result**: supported by a requirement, contract, agreed existing
   behavior, or an explicitly identified expectation needing clarification.
6. **Actual result**: the observed result at the same step and conditions as
   the expectation. Cause is evidence-backed or clearly a hypothesis.
7. **Request/event evidence**: HTTP reports include a reproducible cURL and
   observed response, with secrets redacted. Event/job failures identify their
   actual trigger and observable result; no fictional request is substituted.
8. **Visual evidence**: UI reports include an inspected screenshot of the
   described state. Video/GIF supplements transitions when needed. Attachment
   metadata alone does not count as inspection or upload verification.
9. **Specific references**: deep links, relevant object pages, code, log
   intervals, trace/event IDs, or fixtures state their role in reproduction
   or diagnosis. A generic page is not evidence of the defect.
10. **Redaction**: text and inspectable attachments contain no live secrets or
    sensitive personal data. Uninspectable attachments remain unverified.
11. **Tracker fields and links**: check every supplied field, applicability,
    defaults, exact related keys, and link direction against the current team
    schema. Regression/release labels and incident workflow come from team
    policy. Proposed values are not saved values. Actual persistence and bot
    notification require a separate read-back; do not mark them complete here.

Before returning the result, read it as someone outside the discussion: can
they obtain the stated data, follow the steps, identify the failing state, and
compare the expected and actual outcomes? Preserve substantive details while
keeping the report short. Review this checklist together with SKILL.md when
changing the procedure so the two do not drift.
