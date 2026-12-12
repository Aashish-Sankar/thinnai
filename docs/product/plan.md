# Thinnai product plan

**First draft · Proposed pilot**

Thinnai is a mobile-first chat app where students can ask classmates and teaching staff for help, find trusted course material and keep track of what is due. The first test is whether a useful answer can reach the next student who has the same question, even days after the conversation ends.

## A week in one course

On Monday a professor posts a lab brief and a Friday deadline. A student opens the brief from their calendar and asks which dataset to use. A classmate replies. A TA confirms the reply and links the correct file. The student marks the question resolved.

On Wednesday another student searches for “dataset” and sees the confirmed answer alongside the brief. The professor notices several related questions and pins a clarification. When the deadline moves, the professor edits the original event. Students see the new date in their calendars and receive one change notice linking back to the event.

This journey is the first demonstration the team should build toward.

## Pilot boundaries

Start with one university, a small set of courses and at least one person who studies in one course and assists in another. Each course space represents a specific term and section. A new term starts with a fresh roster and history.

Prioritize the complete journey on mobile. Test whether instructors need a companion web app for posting materials, managing dates and answering questions from a laptop. Move those tasks into the pilot if mobile-only participation would exclude teaching staff. Aim for common permissions and shared history across devices.

Leave grades, assignment submission, attendance, public campus feeds, unrestricted direct messages, external calendar sync and cross-university chat for later review. Existing academic systems remain the source of official records during the pilot.

## People and authority

A person has one account and may hold multiple verified university memberships. Each course grants its own role. People can see the active university, course and role before posting.

| Role | Can do | Limits |
| --- | --- | --- |
| Student | Join enrolled spaces, chat, share files and links, ask and answer questions, mark own questions resolved, save items and report concerns | Cannot publish official material or confirm an answer on behalf of staff |
| Student serving as a teaching assistant (TA) | Use student features, review unanswered questions, confirm replies and organize discussions in assigned sections | Appointment expires with the assignment. No roster changes or official deadline edits |
| Professor or instructor | Publish announcements, materials and events, correct confirmations, appoint or remove eligible TAs and moderate course content | Authority stays within assigned courses |
| University coordinator | Verify affiliations, manage course rosters and instructor assignments, handle access disputes and route reports | No automatic access to course conversations or another university’s records |

For the pilot, a coordinator checks the roster and approves membership. A course link helps someone find a space and request access. Possession of a link alone grants no access. Instructors appoint verified university students as TAs for specific sections. Students use the same account for their own courses and their TA duties. Assisting with a section is separate from enrolling in it.

## What the pilot includes

| Area | Expected behavior |
| --- | --- |
| Home | Show upcoming dates, unread announcements and replies to the student’s questions across their active courses at the selected university. Link each item to its source. |
| Course chat | Offer general discussion and threaded questions. Support mentions, replies, file and link sharing. Show pending, sent and failed messages. Retrying after a connection drop should produce one message. |
| Questions | Search before posting, link related threads and filter by unanswered or unresolved. The author can resolve or reopen a question. Staff confirmation applies to a specific reply and clears if that reply changes. |
| Teaching queue | Show the oldest unanswered questions first and flag reopened questions. Let a TA claim a question so two staff members can coordinate. A claim leaves the question visible to everyone. |
| Materials | Separate instructor-published resources from peer contributions. Show publisher and revision date. Link discussions to resources and flag superseded versions. |
| Calendar | Combine deadlines, sessions and office hours. Show the course time zone when it differs from the viewer’s. Edits and cancellations update the same event and its reminders. |
| Attention | Default to alerts for announcements, direct replies, mentions and date changes. Let people mute general chat, set quiet hours and review missed updates in-app. Hide message content in lock-screen previews by default. |
| Search and saves | Search accessible discussions, material titles and events. Save personal shortcuts. Recheck access when opening a saved item or notification. |

### Trust and participation

- All course members can read course discussions. Explain the audience before posting. Direct sensitive academic or personal matters to the university’s existing private support channel.
- Allow confidential reports about a message, file or person. Show the reporter who receives it and acknowledge receipt. Route reports involving teaching staff to an independent university contact. Limit reviewers to relevant evidence and record moderation decisions.
- Allow instructors to hide harmful content with a reason and provide a review route. Define escalation contacts, response expectations, retention and appeals with the university before a live pilot.
- Support screen readers, large text and keyboard access where applicable. Convey role, status and urgency with text. Keep core reading and posting usable on slow connections.

## Membership changes and transfers

| Situation | Proposed outcome |
| --- | --- |
| Student drops a course | Remove access to its history, search results, files, saved links and reminders. Keep other courses unchanged. |
| TA appointment ends | Remove TA permissions immediately. The student keeps access to all courses where they are enrolled. |
| Term ends | Make the space read-only for a university-approved period for remaining authorized members. Decide the archive and deletion periods before launch. |
| Student transfers from A to B | Verify B independently under the same account. B starts with its own roster and empty saved list. A controls when its access ends. No messages, files, contacts or roles move automatically. |
| Student attends A and B concurrently | Allow explicit switching. Keep search, calendars, people discovery and notifications scoped and clearly labeled by university. |

A transfer student may lose their old email address. Provide a coordinator-assisted account recovery path with identity verification. Matching names alone cannot merge accounts. Test these scenarios with a fictional second university before expanding. Decide separately how long prior contributions remain visible to classmates and how to handle local copies after access ends.

## Where AI could help

First measure the manual workflow. Try one optional feature at a time after agreeing on data use with participating universities.

1. **Related questions before posting.** Suggest existing threads from the current course with links and staff-confirmation status. Always let the student post. Compare usefulness against ordinary search and track unrelated suggestions.
2. **Catch-up summaries.** Summarize missed discussion with links to each source. Pull deadlines from published events. Flag conflicting replies and let readers report mistakes.
3. **TA assistance.** Group similar open questions and draft a response from instructor materials. A human reviews and publishes it. Only authorized staff can confirm answers.

Require current access to every source. Treat uploaded content as untrusted. Exclude reports and private records. Withhold unsupported answers and avoid automated grading or disciplinary decisions. Review provider data handling, costs, accessibility and academic integrity before any trial.

**Optional Model Context Protocol (MCP) server.** Consider this if people want to use an approved external assistant. Start with read-only access to the user’s selected course calendar and published material titles and links. Require explicit, revocable consent, university approval and the same access checks as the app. Exclude chat export, posting and roster changes. Test revoked access and cross-university isolation before enabling it.

## How to judge the pilot

Gather a baseline from participating classes before launch. Review weekly with staff and interview students who rarely post. Agree on targets with instructors based on their teaching hours.

- Track the share of questions resolved by their authors within two teaching days and time to first reply. Review a sample for usefulness.
- Ask students to locate the latest lab brief, a confirmed answer and a changed deadline without help. Record completion and where they get stuck.
- Compare repeated questions and weekly staff time with the baseline. Ask about notification fatigue and whether students feel comfortable asking publicly.
- Pause expansion for any confirmed unauthorized disclosure. Verify dropped-course, expired-TA and transfer cases before inviting another institution.

## Decisions for the first review

1. Which courses will participate, who verifies the roster and who handles confidential reports?
2. Can students ask comfortably in a named course thread, or is a staff-only question option essential at launch?
3. Who owns deadline accuracy when an existing university system also publishes dates?
4. Do professors and TAs need web access on day one? Which tasks make that necessary?
5. What should remain available after graduation, transfer or course completion, and for how long?
