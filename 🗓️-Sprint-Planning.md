# Sprint 1 (16.11.2025 - 28.11.2025)
## Goal
The team aims to complete task creation, task filtering, and the login system by the end of the sprint

## System Requirements
* The system shall display a landing page to users when they open the web application for the
* first time.
* The system shall allow a user to create a new account with an email address and password.
* The system shall allow a user to sign in with their credentials.
* The system shall allow a user to log out of their account.
* The system shall display a list of all quests created by the signed-in user.
* The system shall allow the user to create quests in the Quest Log section.
* The system shall allow filtering quests by category and priority.
* The system shall allow users to view the details of a created quest.
* The system shall store profile information about the user (display name, avatar).
* The system shall provide build-failure notifications whenever an issue occurs.
* The system shall include at least three functional unit tests for the backend.
* The system shall implement an automated CI/CD pipeline for the frontend repository.
* The system shall implement an automated CI/CD pipeline for the backend repository.
* The system shall support at least two microservices and a gateway.
* The system shall support a branching model that allows multiple developers to collaborate
* efficiently.

## User stories 
* As a user, when I open the web
application for the first time, I want to
see a landing page explaining the
main features of the app, so I know
how it can help me.
* As a user, I want to create a new
account with an email address and
password, so I can use the
application
* As a returning user, I want to sign in to
my account so that I can access my
personal data and continue using the
application.
* As a user, I want to log out of the
application.
* As a user, I want to see a list of all
quests I have created, so that I can
keep track of what I need to do. 
* As a user, I want to create quests in
the Quest Log section, so that I can
organize and manage my to do items.
* As a user, I want to see the details of
a quest I have created when I click on
it, so I know what the steps are.
* As a user, I want to be able to filter my
quests by category and by priority.
* As a team member, I want a working
pipeline in the frontend repository so
that our development process is
automated and consistent.
* As a team member, I want a working
pipeline in the backend repository so
that our development process is
automated and consistent.
* As a team member, I want to create
at least 3 working unit tests in the
backend repository, so we can cover
a part of the CIN rubric.
* As a team member, I want build-
failure notifications so that the team stays aware of issues and can
respond immediately.
* As a developer, I want a branching
model that supports collaboration so
that multiple team members can
work together without conflicts.
* As a developer, I want the repository
to be refactored into separate
microservices so that each service
can be developed, deployed, and
maintained independently.

## Demo – 01.12.2025
### START
- Start thinking how to incorporate it into daily routines
- Connecting tasks to external calendars (Google Calendar)
- Putting predefined tasks to save time (some that are repeating, weekly,
daily, monthly)
- Developing a feature where the app proposes a day to do the task (first
available day for example)
- Putting a timeline view of the tasks, based on day, week, month or effort
- Developing a pop up if you make a new top streak
- Helping people more, do not have the user choose date himself, just the
predefined time slots with free time / time for task of each priority
- Developing an option it for adding someone’ s agenda directly to the app
- Thinking of ways of easier task addition
- Implementing some WOW factor, since for now the app looks like every
other TO DO app
- Implementing a subtasks feature
- Getting logical diagnostics from the app itself - we are adding this on to
the profile page - get notified when spending too much time on some
group/ category of task
- Collecting new images (or talk to the artist of existing ones)
- Making changes for the filter, so it is way more native on mobile
- Implementing better UX messages
- Basing the whole app on mobile if we need to choose due to lack of time
- Adding streaks system for a bigger reward (Duolingo style, notify the user
when inactive)
### KEEP 
- Building with mobile/phone usage in mind
- The good-looking visual design
### STOP
- Using CRUD that much

# Sprint 2 (01.12.2025 - 14.12.2025)
## Goal
The team aims to create the achievements and progress pages, implement the character and room customization, and add a calendar view.
## System Requirements
* The system shall display a home page containing the user’s virtual home.
* The system shall display a dedicated achievements page where users can view their
* accomplishments.
* The system shall allow users to use a focus timer (Pomodoro) to track their working time.
* The system shall display a countdown animation on the timer page to allow users to visually
* track time.
* The system shall continue running the timer even when the user switches tabs, ensuring the
* session is not interrupted.
* The system shall allow the user pause and resume the timer.
* The system shall allow users to enable or disable the alarm that plays when the timer ends,
* providing control over sound alerts.
* The system shall track a streak of user activity and display the current streak value.
* The system shall provide a shop where users can purchase items using coins.
* The system shall display item categories in the shop to help users easily find desired items.
* The system shall allow the users to customize their virtual room using the items purchased
* from the shop.
* The system shall allow users to customize their avatar using the items purchased from the
* shop.
* The system shall allow the user to divide quests into multiple steps and show the progress of
* the whole quest.
* The system shall allow the user to edit or delete existing quests.
* The system shall provide a set of pre-defined sample quests that users can select from.
* The system shall display the daily or weekly report based on the status of quests.
* The system shall allow filtering quests by category and priority.
* The system shall provide a calendar view that displays all quests.
* The system shall allow the user to mark quests as completed in the Quest Log section.
* The system shall allow achievements which are unlocked when certain conditions are met.

## User stories 
* As a student, I want a home page
with my virtual home so that I have
a central place to start interacting
with the app.
* As a student, I want a dedicated
achievements page so that I can
view my accomplishments and feel
motivated.
* As a student, I want to be able to
mark quests as completed in the
Quest Log section.
* As a student, I want a progress page
with multiple graphs about my
quests, so that I can view my
statistics and see how well I am
doing.
* As a student, I want a calendar view
that shows all my quests, so that I
can easily see upcoming quests
and choose appropriate deadlines
for my new quests.
* As a student, I want my streak to be
displayed so that I can feel
rewarded for consistent
engagement.
* As a student, I want to be able to
choose a quest to focus on, so that I
can start my timer.
* As a student, I want to use a focus
timer so that I can concentrate on
quests without distractions.
* As a student, I want to see a
countdown animation on the timer
page, so that I can visually track the
remaining time.
* As a student, I want to pause and
resume the timer, so that I can
handle interruptions without losing
progress.
* As a student, I want to divide quests
into multiple steps, so that I can
manage complex quests more
easily.
* As a team member, I want to
refactor the filter function in the
Quest Log page.
* As a student, I want to edit or delete
existing quests, so that I can keep
my quest log accurate and up to
date.
* As a new user, I want the system to
automatically create sample
quests, so that I can quickly learn
how the interface works.
* As a student, I want to access a
shop where I can purchase
character skins using coins, so that
I can customize my character.
* As a student, I want to customize
my virtual room using items I’ve
purchased, so that my virtual space
reflects my style.
* As a student, I want to customize
my avatar using the characters I’ve
purchased, so that my avatar
reflects my style.
* As a team member, I want to have a
finished Sprint 2 report, so that it
can be sent.

## Demo – 15.12.2025
### START
- Making the layout consistent and responsive
- Adding a guide on how to use the application
- Adding modals instead of alerts
### KEEP 
- Showing non-functional yet features
- Presenting without a scenario in mind
### STOP
- Building with mobile/phone usage in mind

# Sprint 3 (15.12.2025 - 12.01.2026)
## Goal
The team aims to finalize and integrate all core features (timer, progress, achievements) and redesign
certain pages to ensure consistency (achievements, wardrobe and shop pages).
## System Requirements
* The system shall display the completion rate, average quests per day, and weekly insights.
* The system shall reward the user with coins and XP (points) after completing a quest.
* The system shall allow users to use a focus timer (Pomodoro) to track their working time.
* The system shall track a streak of user activity and display the current streak value.
* The system shall track the user’s level based on the collected points.
* The system shall allow the user to edit or delete existing quests.
* The system shall provide a set of pre-defined sample quests that users can select from.
* The system shall allow the user to divide quests into multiple steps and show the progress of the whole quest.
* The system shall continue running the timer even when the user switches tabs, ensuring the session is not interrupted.
* The system shall allow users to enable or disable the alarm that plays when the timer ends, providing control over sound alerts.
* The system shall display a countdown animation on the timer page to allow users to visually track time.
* The system shall allow the user to pause and resume the timer.
* The system shall allow filtering quests by category and priority.
* The system shall display a dedicated achievements page where users can view their accomplishments.
* The system shall include an in-app guider that helps new users understand the main features of the application.
* The system shall provide a shop where users can purchase items using coins.
* The system shall display the current status (pending, in progress, or completed) of each quest.
* The system shall be responsive to display on mobile and PC.

## User Stories
* As a student, I want to edit or delete existing tasks, so that I can keep my task list accurate and up to date.
* As a new user, I want the system to automatically create sample tasks, so that I can quickly learn how the interface works.
* As a student, I want to divide tasks into multiple steps, so that I can manage complex tasks more easily.
* As a student, I want my streak to be displayed so that I can feel rewarded for consistent engagement.
* As a student, I want to view and change the current status of my quests.
* As a student, I want to use a focus timer so that I can concentrate on tasks without distractions.
* As a student, I want an in-app guider that helps me understand the main features of the application.
* As a student, I want to see a countdown animation on the timer page, so that I can visually track the remaining time.
* As a student, I want to pause and resume the timer, so that I can handle interruptions without losing progress.
* As a team member, I want to refactor the filter function in the Quest Log page.
* As a team member, I want to update the design of the achievements page, so that it is consistent with the design of the other pages and is responsive across different devices.
* As a team member, I want to update the design of the shop page, so that it is consistent with the design of the other pages and is responsive across different devices.
* As a student, I want to be able to see my completion rate, average quests per day, and weekly insights.
* As a student, I want to enable or disable the alarm that plays when the timer ends, so that I can control sound alerts.
* As a student, I want to be rewarded with coins and XP after completing a task and increase my level, so that I feel motivated to continue.

# Schedule of Releases
This section outlines the planned releases for the project. It shows which features are expected to be delivered at each release.

| Release | Planned Date | Features / Stories Included |
|---------|--------------|-----------------------------|
| Version 0.1 Release | 28.11.2025 | Login system, task creation, task filtering, landing page, user registration, sign-in/sign-out functionality, basic Quest Log features. |
| Version 0.2 Release | 14.12.2025 | Achievements page, progress page with graphs, character and room customization, calendar view. |
| Version 1.0 / Final Release | 12.01.2026 | Full integration of all core features: streak system, rewards implemented (coins & XP), completed quest tracking, in-app guider, responsive design, shop page updates, achievements & progress pages finalized, fully functional work and break timers. |
