# Engineering standard operating procedures

**Draft for review.** These are proposed team practices. Branch protections, automation and deployment environments have yet to be configured. Adopt the relevant checks as code and release targets appear.

## Plan a change

- Open a GitHub issue for a feature or defect. Describe the user outcome, acceptance examples, affected roles, failure cases and exclusions. Keep private reports and real student data out of issues.
- Split large changes into independently reviewable steps. Keep unfinished features disabled by default.
- Record significant decisions with the date, rationale and affected documents. Update the product plan when behavior changes.

## Coding practices

- Prefer clear names, small cohesive functions and explicit dependencies. Keep course rules independent of presentation. Share permission rules across clients.
- Validate input and enforce authorization at the trusted application boundary for every operation. Test allowed and denied access, including expired roles and changed memberships.
- Handle loading, empty, offline and error states deliberately. Make retries safe for messages, reminders and other actions that could be duplicated.
- Keep credentials out of source control. Minimize personal data in logs and test fixtures. Use synthetic students, files and conversations.
- Use automated formatting and static checks. Explain unusual constraints in comments. Add dependencies only for a clear benefit and review maintenance, licensing and risk.
- Test user-visible behavior. Pair bug fixes with regression tests. Check accessibility and measure performance on representative devices and connections before optimizing.

## GitHub branches and review

1. Start from up-to-date `main`. Keep it releasable. Use short-lived branches such as `feat/42-course-calendar`, `fix/73-duplicate-reply`, `docs/pilot-scope` or `chore/checks`.
2. Make focused commits with descriptive messages. Open a draft pull request early for decisions affecting multiple areas.
3. Link the issue and include the behavior change, test evidence, access implications and rollout or recovery steps. Include screenshots for visible changes using fictional data.
4. Protect `main` against direct pushes, force pushes and deletion. Require passing applicable checks, resolved discussions and one independent approval when a reviewer is available. During solo development, document self-review in the pull request. Arrange independent review before releasing sensitive access or privacy changes to real users.
5. Squash merge, delete the merged branch and close the linked issue. Use release tags such as `v0.1.0` to identify shipped versions. Track mobile build numbers separately.

## Continuous integration and delivery

| Trigger | Automated work | Gate |
| --- | --- | --- |
| Documentation pull request | Check Markdown, local links and accidental secrets | Correct failures before merge |
| Code pull request | Run formatting, lint, applicable type checks, unit tests, dependency and secret checks, integration tests and builds for affected clients | Require passing checks including relevant access-denial and regression cases |
| Merge to main | Recheck the merged revision, build versioned artifacts, deploy to staging or internal mobile distribution, run smoke tests using synthetic accounts | Stop promotion on failure and assign an owner |
| Release candidate | Exercise sign-in, course access, chat retry, file access, calendar edits and revoked membership. Check supported older clients and accessibility | Release owner records results, known issues, approval and recovery plan |
| Approved release | Promote the tested artifacts to enabled channels in stages. Record the revision, version and release notes | Review crashes, delivery failures, latency and access errors before expanding rollout |

Keep untrusted pull requests isolated from deployment credentials. Separate staging and production permissions. Limit each job to what it needs. Keep release logs free of message content. Define measurable rollout thresholds and an observation window before the first live release.

## Recovery and urgent fixes

- The release owner pauses rollout when checks regress. For a suspected data exposure, restrict the affected feature, preserve relevant evidence privately and involve the designated incident contact.
- Restore the last compatible service or web release when safe. For mobile, halt further distribution, disable affected functionality where possible and prepare a corrected build. Account for devices already running the faulty version.
- Plan backward-compatible data changes. Verify backups and rehearse recovery before irreversible changes. Rolling back application code alone may leave changed data in place.
- For urgent fixes, branch from the deployed tag if `main` has unrelated changes. Use a `hotfix/` branch, focused tests and expedited review. Release a patch and ensure the fix lands in `main`.
- Verify recovery against the failing journey, record impact and follow-up actions, and add regression coverage.

## Before activating this workflow

Confirm team size, reviewers, supported platforms, distribution channels, required checks and incident ownership. Keep documentation-only work lightweight while the project is in discovery.
