1) convert checklists into task lists. Add the ability to assign tasks with start and end dates to people.
- UI components that represent task lists, integration of these components into the existing UI. (does this require a refactoring of the complete UI). Each task now becomes a card by itself within the list. The core functionality relates to the creation of task lists and tasks. Tasks within lists can be assigned to people with dates. People update the status of the tasks they have been assigned to. The components are - task list, an individual task definition, assignment of task to people, updating the status of a task.
- Express APIs for the CRUD methods on task lists and for the CRUD methods on task items within a list
- Socket based communication of task list state and assignment.
- Deployment - this will be part of the integrated build script.

2) Need a "my stories/tasks" view. Shows a user their stories and tasks within them across projects/releases/sprints for a period of time such as a week. This is a story focused interface across all projects organized by things due this week.
- UI: A new view is required. Potentially based on components. Gets a set of stories across projects that are due within the selected time period. Each story is a separate card. We should use something like flex-grid to represent this. The project name and the workflow state become tags on the stories. Click on a story to see it and work on it. The modal popup here is the same as the story popup in limber.
- Express API for getting stories by week across projects is required.
- Socket based mechanism to get updates across projects is required. This will need a design think as the current mechanism is to have project specific rooms. Instead of having multiple sockets being listened to, a multiplexer kind of mechanism is required on the server side. This should be done using redis pub-sub.
- Deployment - this will be part of the integrated build script.

3) convert the "description" of a story into a complete rich text interface like a blog authoring interface complete with embedded multi-media. Need to identify an existing Angular plugin for this.

4) Oauth integration with GitHub. Also Project integration with GITHUB. Link a project in Limber with a corresponding Repo in GitHub. Need a UI for this.

5) Integrate backlog and bugs list with GitIssues using GIT API. This has to be bi-directional. Story status and assignment to be synced with GIT.
- These 2 are to the same team- Need a UI to specify the config for a project. One part of what we configure is the GIT repo for a project. This is a simple modal popup adding the repo and credentials to be used.
- Need a UI to show issues in GIT with their tags and then assign these to stories. This needs to be launchable from the backlog list and the bug-list. There are 2 scenarios here - multiple GIT issues into a single story or a one-one. GIT issues will have tags, these tags become stories for us. The UI basically shows a list of GIT issues that have not yet been assigned as stories.
- UI changes to existing stories so that, if they have come from GIT they will have a GIT icon and show the GIT issue id. Changes to the state of a story are updated into GIT 
- Express backend to manage the sync between GIT issue ids and Limber story ids. Uses Mongo to keep a permanent map of ids.
- Express backend to manage communication with GIT and implement the APIs of getting all issues, getting one issue, setting the status on an issue
- Reuses the existing UI interfaces for projects, releases etc.

6) Need to add communication channels similar to Slack. A channel is identified by a # and a name. Members of a project can be added to a channel. A project can have different channels. Communication in a channel is available as a sequence of messages to all members of the channel. There is no threaded conversation.
- This is a new UI built using Material and Angular components. It floats on the existing page and can be minimized into the top corner. When minimized it shows a count of new messages.
- The main UI for this is a view that shows the conversations in a channel. Each message is like a card. This allows infinite scrolling. The UI is similar to whats app. Is driven by sockets.
- A UI for defining a channel. Give it a name, give it an image and select who are the people from a project who can be part of this channel.
- A UI for configuring system generated updates to be written into the channel. Basically to select from a set of possible events like adding/updating/assigning a story that results in an automated message written to a channel.
- Express API for CRUD on channel.
- API for persisting messages in a channel to Mongo.
- Socket based APIs for exchange of messages within a channel. Each channel is a room. The room is identified by a channel id.
- An API implementing a Redis + Mongo based data structure to serve the "last n" messages for a user who connects after a certain period of time. The Redis structure is a cache over the Mongo data. We have to test this with configurable message sized starting from 0.