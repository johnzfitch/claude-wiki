---
title: "Enrollments (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/academy/enrollments
description: "List Academy Enrollments"
---

# Enrollments (Beta)

## List Academy Enrollments

**GET** `/v1/organizations/academy/enrollments`

List the Academy Enrollments of the organization's members. Each one shows a member's progress in one Claude Academy course.

The list includes only current members' enrollments that count toward the organization. An enrollment usually counts toward the organization that the member was signed in to when they enrolled. An enrollment can leave the list without notice, such as when a member leaves the organization or deletes their Claude Academy data.

**Accepted credentials:** an Admin API key with the `read:academy` scope.

This endpoint is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](enrollments/list.md)

## Domain types

### Beta Academy Enrollment

- `BetaAcademyEnrollment object`

  One member's record in one Claude Academy course.

  - `type: "academy_enrollment"`

    default: academy_enrollment

  - `id: string`

    Tagged ID of the enrollment (`acen_` prefix).

  - `actor: BetaAcademyEnrollmentActor`

    The member whose enrollment this is. Check `type` before reading the other fields, because other types can be added.

    - `BetaAcademyEnrollmentUserActor object`

      The member whose enrollment this is.

      - `type: "user_actor"`

        default: user_actor

      - `email_address: string or null`

        The member's email address; null if they have no verified one.

      - `user_id: string`

        Tagged ID of the user (`user_` prefix).

  - `badge_issued_at: string or null`

    RFC 3339 timestamp of when the member's badge for the course was issued; null while the member has no badge.

    format: date-time

  - `course_id: string`

    ID of the course (`acco_` prefix).

  - `course_title: string or null`

    The course's current title, in English; null when the course is no longer offered to the organization.

  - `created_at: string`

    RFC 3339 timestamp of when the member first enrolled.

    format: date-time

  - `status: BetaAcademyEnrollmentStatus`

    How far the member got. Treat a `type` that you do not recognize as not completed.

    - `BetaAcademyEnrollmentEnrolledStatus object`

      The member has enrolled.

      - `type: "enrolled"`

        default: enrolled

    - `BetaAcademyEnrollmentInProgressStatus object`

      The member has started a lesson.

      - `type: "in_progress"`

        default: in_progress

    - `BetaAcademyEnrollmentCompletedStatus object`

      The member has completed the course.

      - `type: "completed"`

        default: completed

      - `completed_at: string or null`

        RFC 3339 timestamp of when the member completed the course; null when the date is not known.

        format: date-time

    - `BetaAcademyEnrollmentWithdrawnStatus object`

      The member has withdrawn from the course.

      - `type: "withdrawn"`

        default: withdrawn

  - `updated_at: string`

    RFC 3339 timestamp of the latest of: when Claude Academy recorded the enrollment, the last change to `status` or `badge_issued_at`, and when the member moved the enrollment to this organization.

    format: date-time

### Beta Academy Enrollment Actor

- `BetaAcademyEnrollmentActor = BetaAcademyEnrollmentUserActor`
  - `BetaAcademyEnrollmentUserActor object`, described above

### Beta Academy Enrollment Completed Status

- `BetaAcademyEnrollmentCompletedStatus object`, described above

### Beta Academy Enrollment Enrolled Status

- `BetaAcademyEnrollmentEnrolledStatus object`

  The member has enrolled.

  - `type: "enrolled"`

    default: enrolled

### Beta Academy Enrollment In Progress Status

- `BetaAcademyEnrollmentInProgressStatus object`

  The member has started a lesson.

  - `type: "in_progress"`

    default: in_progress

### Beta Academy Enrollment Status

- `BetaAcademyEnrollmentStatus = BetaAcademyEnrollmentEnrolledStatus or BetaAcademyEnrollmentInProgressStatus or BetaAcademyEnrollmentCompletedStatus or BetaAcademyEnrollmentWithdrawnStatus`
  - `BetaAcademyEnrollmentEnrolledStatus object`

    The member has enrolled.

    - `type: "enrolled"`

      default: enrolled

  - `BetaAcademyEnrollmentInProgressStatus object`

    The member has started a lesson.

    - `type: "in_progress"`

      default: in_progress

  - `BetaAcademyEnrollmentCompletedStatus object`, described above
  - `BetaAcademyEnrollmentWithdrawnStatus object`

    The member has withdrawn from the course.

    - `type: "withdrawn"`

      default: withdrawn

### Beta Academy Enrollment User Actor

- `BetaAcademyEnrollmentUserActor object`, described above

### Beta Academy Enrollment Withdrawn Status

- `BetaAcademyEnrollmentWithdrawnStatus object`

  The member has withdrawn from the course.

  - `type: "withdrawn"`

    default: withdrawn
