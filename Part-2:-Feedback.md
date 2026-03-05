# Backlog
### Team members:
- Jiaqi He
- Siqi Wang

### Feedback:

-All the user stories are present and comply with the required elements: description,
acceptance criteria, halfway checkpoint identification, risk level, and story points. Adding a
label for the feature area is a great addition and will be very helpful to divide work when
programming the app.

-It’s good that you use GitHub issues, as this will allow you to easily track each requirement
once you start coding. I can see that you leveraged the functionality of GitHub issues to start
defining assignees for some of the user stories. Having a project board to track the current
state of each issue is also a great way to organize work and at the same time complement
the sprint planning requirement for the next project part.

-You are missing the acceptance criteria. This is especially important to have before starting
project part 3, so that it’s clear when you can consider that a particular user story is finished.
Please add a description of what the acceptance criteria for each user story is. You can use
the current UI design (after incorporating the feedback) that you have to describe this. Please
look again at the provided examples.

-I can see that almost half of the user stories are labelled as both High Risk and 8 user story
points. I think some of these are not well justified. For instance, accepting (US 01.05.02)
and declining (US 01.05.03) invitations are of similar difficulty. However, declining an
invitation has less story points. I would assign both less risk and user story points. Another
example is US 03.08.01, which is a read-only browse screen, so High Risk and 8 user story
points may be an overestimation. The labels will likely change while programming, the app,
as you might realize that some features were easier (or harder) to implement than they
appeared to be.

# User Interface
### Team members:
- Rachel Le
- Pragati Puri

### Feedback:

-I think overall the app’s visual design is very appealing. The interface overall looks
consistent: the fonts, colors, and icons are coherent across different screens. Using SVG
format for the story board is good, as it preserves the image quality and I can distinguish
clearly each element.

-Labeled transitions help to identify what triggers change from one screen to the next.
However, one thing that you are missing is explicitly writing the user stories linked to every
screen, as this is very helpful to identify how you comply with each requirement.

-Some screens are still missing a higher level of detail. Particularly, one of the main functions
of the app is the ability to join an event’s waitlist and it’s not clear to me how this interaction
works. I can see that in the Explore screen events are displayed, but it’s not clear to me where
does the user click to join the waitlist and what happens after this button is clicked. Aside
from adding the event to the “Attending” section, I would expect the “Join waitlist” button to
change its appearance, as the user can no longer join again, but rather decide to leave the
waitlist. It’s important to have all these small decisions in mind, as you’ll eventually have to
implement them in your app and progress will be slower if these details are not clear.

-The requirement US 02.02.02 is missing, as I can’t see any screen with the required map.

-Have in mind that the requirement US 01.07.01 specifies that “I want to be identified by my
device, so that I don't have to use a username and password”. I can see that in multiple
screens you include the password feature, so just make sure to consider that the user can
also be identified just by their device ID.

-It would be good to consider the possibility of a network error. Since we will be writing values
to an online database with Firebase, it’s good to bear in mind what will happen if this
operation fails. A simple message that says this would suffice.

-Once the user scans the QR code, it’s not clear what would happen if the QR code is invalid.
It would be useful to include this, for example showing a text that says “QR code not
recognized, please try again” or something similar

-Be careful with the way you are defining the roles, as admins intrinsically don’t have the
ability to edit events, just to browse them and remove them. If you will define it in a way where
an Admin also has the Organizer role, that’s okay, but bear in mind that decision and its
implications.

# CRC Cards
### Team members:
- Lisa Dsouza
- Don Vu

### Feedback:

-Overall, the CRC cards look good. They display a solid understanding of the system’s
requirements.

-The organization is clear and readable.

-Separating model and views as you did will be very helpful when you start coding your app.

-Using DB Proxy to centralize database access is a great design decision.

-Explicitly naming design patterns as you did is a plus.

-I think the user stories are covered nicely, and this is a good first iteration for the object-
oriented design.

### Some areas of improvement:
• Notifier: This class will collaborate also with UserDB or User to know which entrants to notify
and with the corresponding Android notification service to actually deliver the push
notifications.

• UserDB: I find it a little confusing that one responsibility is “Add events”. I guess it was intended
to be “Add users”.

• User: User collaborating directly with Event for joining/leaving waiting lists bypasses the
DBProxy, which is supposed to be the single gateway to all database operations.

• Organizer: Same feedback as User, this class seems to bypass the DBProxy.

• Admin: Same feedback about the DBProxy. Additionally, since the admin is able to remove
organizers, OrganizerDB must be listed as a collaborator.

• SignInFragment / SignInController: Make sure to decide as a team whether you will include username and password login
or if you’ll only use directly the device ID.

• AdminDashboardController: This class is missing the responsibility to fetch the notification log that will be displayed
in the AdminDashboardFragment. 

I can see that the organizer’s class triggers the lottery draw. However, there’s a class missing
to account for the lottery logic that will assign entrants to events while collaborating with the
corresponding databases.

You have classes that consider when an entrant scans a QR code to sign up for an event.
However, you are not considering how organizers will generate such QR codes (US
02.01.01).

# Tool usage

-Using GitHub Project Board and GitHub Issues for each user story is a great use of GitHub
tools, as I can see that you are leveraging it to also organize your Sprints and track your
progress on each feature.

-All the deliverables are correctly placed in the Wiki section of the repository.

-Since there is no code required for this project part, there are no pull requests, but it’s
important that you use them for future project parts. I’d also expect to see descriptive
commits where each team member actively contributes to the repository.