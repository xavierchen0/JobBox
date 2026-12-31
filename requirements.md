# JobBox Requirements

## 1. Overview

A web application that helps users track their job applications and gather
statistics across multiple searches.

## 2. Functional Requirements

Job Search (Contains all job applications for the current job search) -> Job
Application (An individual job application)

- Job Search
  - Job Search Related Functionality
    - View various job searches
    - Create job search
    - Rename job searches
    - Reorder job searches
    - Delete job search
  - Job Applications
    - Filter job applications
    - Sort job applications
    - Analytics on job applications
- Job Application
  - Create job application
  - Modify job application details
    - Job application status
  - Delete job application

## 3. Business Rules

```text
User
└ Job Search
  └ Application
    ├ Company
    └ Application activity
      └ Application stage
```

### Job Search - Job Application

- A job search can have zero or more job applications (0 - n)
- A job application must participate in exactly one job search (1 - 1). Allow
  users to cross add a job application to a different job search.
- Deleting a job search deletes all job applications.

### Job Search - User

- A job search belongs to exactly one user (1 - 1).
- Users can have one or more job searches (1 - n).
  - Rationale (Why one job search?): There will be a default job search created
    for them already. They aren't allowed to delete the only remaining job
    search because every job application needs to be part of at least one job
    search.

### Job Application - User

- A job application belongs to exactly one user (1 - 1).
- A job application can only belong to a job searches owned by the same user.
- Users can have zero or more job applications (0 - n).

### Company - Job Search

- A company can be part of zero or more job searches (0 - n). We should try our
  best to know about all companies as this company information can be useful for
  users.
- A job search can participate in zero or more company (0 - n). 0 means that
  there are no applications in the job search yet.

### Company - Job Application

- A company can be part of zero or more job applications (0 - n).
- A job application must participate with exactly one company (1 - 1).

### Company - Users

- A user can apply to the same company multiple times via either the same
  position or multiple positions (1 - n).

### Recruitment activity - Job Application

- A recruitment activity belongs to exactly one job application (1 - 1).
- A job application can have multiple recruitment activity (1 - n), starting
  with applied.
- Creating an application automatically records an Applied activity.
- Recruitment activities can occur in any order.
- Recruitment activities can be repeated.
- Each recruitment activity has a standardised type.
- Users can add, edit and delete recruitment activities.
- Modifying recruitment history recalculates the derived recruitment stage.

### Application Stage and Application Activity

- Users don't log application stage but log application activity instead.
  - Rationale (Why not log application stage?): The key reason is that every
    companies' application process is different. It is challenging to
    standardise them into pre-defined application stages. To illustrate, imagine
    I only have four stages: Applied, Assessment, Interview, Offer. Let's say a
    candidate did a personality test and log it under Assessement, and then did
    an interview and log it under Interview. Then the company request the
    candidate to do a take-home assignment. Should the candidate log it as
    Assessement or Interview? Previously, we thought of the recrutiment stages
    as ordinal categories in which they take place one after another. In the
    latter example, the candidate is given a take-home assignment which should
    be under Assessment, but the candidate has already progressed to the
    Interview stage. If we allow the candidate to change to Assessment, then we
    now lose the ordinal nature of the application stages. If we allow the
    candidate to keep it at Interview stage, then what if another candidate did
    2 assessment and then an interview, should that candidate log that he has
    moved onto the Interview stage after the first assessment or after the
    second assessment? This is an ambiguous situation.

    Instead of being concerned about the application stage, a better solution is
    to let the users log the application activity and then let the application
    stage simply be the highest milestone reached. This can aid in data
    consistency and allow the user to only care about logging the application
    activity. Furthermore, we are able to retain more information about the
    company's recruitment process through the activities than if we had just
    categorised them into broad interview stages. This can aid crowdsourced data
    analytics.
- Recruitment stages: Applied, Assessment, Interview, Offer
  - Assessment consists of: Online coding assessment, take-home assignment,
    aptitude test, personality test, etc
  - Interview consists of: Recruiter interview, technical interview, behavioural
    interview, system design interview, hiring manager interview, case
    interview, etc
- Application activity are standardised categories.
- Application activity status: Active, Follow-Up, Dead
- There can only be one Applied application activity and it cannot be deleted.

### Application Outcome and Application Activity Statuses

- Application outcome: Pending, Rejected, Withdrawn, Accepted, Declined.
- Application activity statuses only applicable when application outcome is
  still in Pending Application outcome.
- Follow-Up application activity status is triggered when an application has no
  updates for 14 - 29 days. Updates refer to application activity.
- Dead application activity status is triggered when an application has not
  updates for 30 days or more. It will no longer have the follow-up status.
- The default application outcome is Pending.
- Additional application outcome statuses include Rejected and Withdrawn.
- Only when the user reached the Offer application stage, then they can select
  the additional outcomes of accepted or declined.
