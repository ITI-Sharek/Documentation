# Share-k

Shared domain language for the Share-k contribution workflow.

## Language

**Project**:
An owner-managed collaboration space that groups related Contribution Requests.
_Avoid_: Repository

**Contribution Request**:
An independently assignable unit of work within a Project for which contributors may submit Applications. In the current domain model, it selects at most one contributor.
_Avoid_: Task, job, opportunity

**Application**:
A contributor's submission asking to be selected for a Contribution Request.
_Avoid_: Bid, proposal, candidacy

**Contribution Proposal**:
A contributor-authored suggestion, private between that contributor and the Project owner while pending, for new work within a Project; it remains open until accepted, declined, or withdrawn. Acceptance creates an attributed draft Contribution Request and gives the proposer no assignment or selection priority.
_Avoid_: Application, Contribution Request, offer of assignment

**Proposal Version**:
An immutable contributor-authored statement of the work suggested by a Contribution Proposal. Owner-requested changes take effect only when the contributor submits a new version.
_Avoid_: Editable proposal, shared draft

**Proposal Revision Request**:
An owner's non-terminal response asking the contributor to revise a pending Contribution Proposal. It does not change the proposal until the contributor submits a new Proposal Version.
_Avoid_: Counteroffer, owner edit, acceptance

**Proposal Decline**:
An owner's terminal refusal of a pending Contribution Proposal with a contributor-visible reason, preserving its versions while closing further negotiation. It has no effect on contributor reputation or eligibility; different terms require a new Contribution Proposal.
_Avoid_: Application decline, rejection, counteroffer

**Proposal Withdrawal**:
A contributor's terminal removal of their pending Contribution Proposal from consideration before acceptance.
_Avoid_: Application withdrawal, Proposal Decline

**Proposal Attribution**:
The public credit on a Contribution Request identifying the contributor whose accepted Contribution Proposal originated it. It grants no assignment, ownership, or selection priority.
_Avoid_: Assignment, authorship transfer, ownership claim

**Proposal Misuse Report**:
A contributor's report that an owner used an unaccepted Contribution Proposal without agreement. It initiates evidence-backed moderation but does not itself establish ownership, copying, or legal infringement.
_Avoid_: Theft verdict, ownership claim, automatic plagiarism finding

**Contribution Approach**:
A contributor's request-specific explanation of how they intend to perform the work. It is self-declared context for the owner, not verified evidence for the Advisory Fit Assessment.
_Avoid_: Cover letter, bid

**Requirement**:
An owner-authored statement of the capability or outcome expected from a contributor to a Contribution Request. It is classified as Required when central to completion or Preferred when helpful but nonessential; technology tags may describe it but are not substitutes for it.
_Avoid_: Technology, skill keyword

**Required Skill Level**:
The proficiency — beginner, intermediate, or advanced — that a Contribution Request demands in one named skill. It is inferred from the Request's own content, editable by the owner while the Request is a draft, and frozen at publication so that a later edit cannot change why an earlier contributor was refused. Only levels marked Required constrain submission; Preferred levels are advisory.
_Avoid_: Difficulty, seniority, contributor rating, Advisory Fit band

**Eligibility Evaluation**:
The deterministic backend comparison of a contributor's **approved** skills against a Contribution Request's frozen Required Skill Levels, recorded append-only with its outcome and any blocking skills. It decides only whether the person may submit; it never ranks applicants, scores them, or influences the owner's selection, and it is computed by NestJS rather than returned by a model.
_Avoid_: Advisory Fit Assessment, AI verdict, screening score, rejection

**Project Material**:
An owner-provided document or image attached to a Project as public context or restricted collaboration context. It may inform private AI Draft Suggestions but is not itself generated Project data.
_Avoid_: Request Material, repository evidence, AI output

**Restricted Project Material**:
A Project Material available only to the Project owner and active Project assignees holding an explicit Material Access Grant.
_Avoid_: Public Project Material, owner-only material, trusted-user file

**Material Access Grant**:
An owner's revocable authorization for a specific active Project assignee to access a Restricted Project Material. Revocation prevents future platform access but cannot retract a previously downloaded copy.
_Avoid_: Project role, public link, permanent access

**Request Material**:
An owner-provided document or image attached to a Contribution Request. It is either public with the Request or restricted to the owner and its assigned contributor, and is never itself a criterion or evidence for an Advisory Fit Assessment.
_Avoid_: Project Material, contributor evidence, hidden assessment criterion

**Material Version**:
An immutable revision of a Project Material or Request Material. Analysis, access, and deletion refer to a specific version rather than silently following later replacements.
_Avoid_: Mutable file, latest file

**Assignment Material**:
A Request Material available only to the Project owner before Assignment and to both owner and assigned contributor afterward. It is never evidence for a pre-selection Advisory Fit Assessment.
_Avoid_: Public Request Material, Project Material, assessment evidence

**AI Draft Suggestion**:
A non-authoritative AI-generated candidate for owner-controlled Project fields or draft Contribution Requests. It changes no Project or Contribution Request until the owner explicitly adopts it.
_Avoid_: Generated fact, automatic edit, AI decision

**Analysis Set**:
An owner-authorized, version-fixed selection of Project Materials used as the source for one AI analysis. Materials outside the set and later material revisions do not change that analysis or its AI Draft Suggestions.
_Avoid_: AI zone, upload folder, live Project files

**Analysis Run**:
An owner-initiated attempt to produce AI Draft Suggestions from one Analysis Set. It never changes Project or Contribution Request state by itself.
_Avoid_: Automatic file processing, Project update, publication

**Advisory Fit Assessment**:
An evidence-backed AI analysis of how a contributor's demonstrated capabilities relate to each Requirement, including confidence and uncertainty. It informs human judgment but is not a selection decision.
_Avoid_: Eligibility decision, validation verdict, AI decision

**UNAVAILABLE**:
The Advisory Fit Assessment outcome used when no valid assessment can be produced after bounded processing attempts. It is not a negative fit conclusion.
_Avoid_: Limited fit, rejected, failed Application

**Requirement Finding**:
The Advisory Fit Assessment's evidence-based conclusion for one Requirement: Supported, Partially Supported, Not Evidenced, or Inconclusive. None of these states is an Application decision.
_Avoid_: Pass, fail, eligible, unfit

**Assessment Request**:
An authorized Project Owner's explicit instruction to obtain an Advisory Fit Assessment for one pending Application and its fixed snapshots. One request may produce multiple Assessment Attempts under the bounded retry policy.
_Avoid_: Automatic assessment, eligibility check

**NOT_STARTED_SYSTEM_LIMIT**:
The retriable outcome of an Assessment Request that could not begin because a technical rate or spending safeguard was active. It creates no Assessment Attempt, incurs no provider cost, and says nothing about the contributor or fit.
_Avoid_: Unavailable, quota exhausted, assessment failure

**NOT_STARTED_NO_ASSESSABLE_EVIDENCE**:
The terminal outcome of an Assessment Request when its immutable Evidence Snapshot contains no authorized assessment-eligible evidence. It creates no Assessment Attempt or Fit Band and makes no claim about contributor capability.
_Avoid_: Unknown fit, unavailable, no capability

**CANCELLED_NOT_NEEDED**:
The terminal outcome of an Assessment Request whose Application became terminal before pending provider work needed to start or retry. It does not alter the Application or imply an assessment result.
_Avoid_: Application cancelled, assessment unavailable

**Assessment Attempt**:
An immutable record of one effort to produce an Advisory Fit Assessment from the Application's fixed Requirements and Evidence Snapshot. Later retries or corrections create linked attempts rather than replacing it.
_Avoid_: Mutable assessment, validation attempt

**Assessment Presentation**:
The first recorded occasion on which a completed Advisory Fit Assessment is visibly presented in the authorized Project Owner interface. It does not claim that the owner read or understood the result.
_Avoid_: Assessment read receipt, API fetch

**Fit Band**:
The NestJS-derived summary of validated Required Requirement Findings: Strong, Partial, Limited, or Unknown. Unavailable indicates that no valid complete assessment exists; Preferred Requirements never change the band.
_Avoid_: Eligibility, score, rank, verdict

**Confidence**:
A categorical High, Medium, or Low indication of how strongly the authorized evidence supports a Requirement Finding.
_Avoid_: Percentage, probability, eligibility score

**Uncertainty**:
The explicit reasons that limit or qualify a Requirement Finding, such as missing, stale, conflicting, or audience-restricted evidence.
_Avoid_: Hidden confidence penalty

**Evidence Snapshot**:
The authorized contributor evidence fixed at Application submission and used as the factual basis of an Advisory Fit Assessment. Later profile changes do not alter it.
_Avoid_: Live profile, current evidence

**Owner Decision**:
An owner's explicit human choice to accept or decline an Application. `NOT_SELECTED` is a system-generated outcome after another Application is accepted, not an Owner Decision.
_Avoid_: AI decision, eligibility decision

**NOT_SELECTED**:
The system-generated terminal outcome of a pending Application after another Application is accepted for the same Contribution Request. It is not an owner decline or a negative contributor judgment.
_Avoid_: Declined, rejected, ineligible

**DECLINED_BY_OWNER**:
The terminal outcome of an owner's explicit decision not to select an Application for its Contribution Request. It judges only that Application in context and has no effect on the contributor's profile, platform eligibility, reputation, or other Applications.
_Avoid_: Rejected, ineligible, unfit

**Decision Feedback Report**:
A contributor's report of abusive, discriminatory, or otherwise inappropriate feedback attached to an Owner Decision. It initiates moderation without changing or reopening the Application.
_Avoid_: Appeal, decision reversal

**Assignment**:
The active relationship created when an owner accepts an Application, immutably linking its contributor, Contribution Request, Application, and Owner Decision. Creation does not mean the Contribution has been completed.
_Avoid_: Application, invitation

**Assignment Conversation**:
The single persistent private communication record belonging to one Assignment and shared only by its Project owner and assigned contributor. It is writable while collaboration on the Assignment is active and retained as read-only history after the Assignment is completed or cancelled.
_Avoid_: Project chat, applicant chat, direct-message thread

**Chat Attachment**:
An immutable file sent with a Message in an Assignment Conversation and available only to that conversation's participants after required security scanning succeeds. It remains part of the retained conversation history and never automatically becomes a Project Material, Request Material, contributor evidence, or AI input.
_Avoid_: Project Material, Request Material, evidence upload

**Assignment Call**:
An on-demand private audio or video session between the two participants of one writable Assignment Conversation. It may include screen sharing, but is not a scheduled meeting, group room, or recorded artifact.
_Avoid_: Project meeting, public room, recorded call

**Notification**:
A durable recipient-specific alert about a product event, with read state that follows the user across sessions and devices. Realtime delivery may announce a Notification immediately but never replaces or becomes the authoritative record.
_Avoid_: Socket event, Chat Message, transient toast

**Conversation Activity Notification**:
A grouped Notification representing one continuous burst of unread Messages in an Assignment Conversation. It summarizes the current unread count and latest safe preview without creating one Notification Center entry per Message.
_Avoid_: Message copy, one notification per message

**Communication Report**:
A participant's report targeting a specific Message, Chat Attachment, or Assignment Call event with bounded surrounding context for restricted moderation. Filing it does not by itself remove content, end the Assignment, establish misconduct, or affect reputation.
_Avoid_: Conversation access grant, automatic misconduct finding, Assignment cancellation

**Target Completion Date**:
The non-binding completion estimate published on a Contribution Request.
_Avoid_: Deadline, delivery due date

**Applications Close Time**:
The published cutoff after which a Contribution Request no longer accepts new Applications.
_Avoid_: Completion deadline, delivery due date

**APPLICATIONS_CLOSED**:
The condition of a Contribution Request whose Applications Close Time has passed. Existing Applications remain available for Owner Decisions.
_Avoid_: Cancelled, expired

**Proposed Delivery Duration**:
The number of delivery days a contributor commits to in an Application. Owner acceptance adopts that duration without modification.
_Avoid_: Proposed delivery date, target completion date

**Agreed Delivery Due Date**:
The active Assignment due date derived from its acceptance time and the Application's Proposed Delivery Duration.
_Avoid_: Target completion date

**Extension Request**:
A contributor's proposal to move an Assignment's Agreed Delivery Due Date, including a proposed date and reason.
_Avoid_: Deadline edit

**OVERDUE**:
The condition of an Assignment whose active Agreed Delivery Due Date passed without delivery or an approved extension. It is not an automatic failure or reputation judgment.
_Avoid_: Failed, rejected

**Cancellation**:
An owner-initiated, auditable termination of a Contribution Request. It is distinct from declining an Application and does not erase prior Applications, assessments, or decisions.
_Avoid_: Deletion, decline

**DISCARDED**:
The terminal outcome of an unpublished Contribution Request draft that its owner abandons. It is not physical deletion and has never been publicly actionable.
_Avoid_: Deleted, cancelled

**REQUEST_CANCELLED**:
The outcome of a non-terminal Application when its Contribution Request is cancelled. It describes the work item's termination and carries no negative contributor judgment.
_Avoid_: Declined, withdrawn

**Withdrawal**:
A contributor's terminal decision to remove their Application from consideration before an Owner Decision.
_Avoid_: Decline, cancellation
