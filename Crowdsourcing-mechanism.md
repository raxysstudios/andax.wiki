# Crowdsourcing mechanism

The purpose of this document is to describe how crowdsourcing works for the _Andax_ platform.

## Keywords/Features

> As relevant to the crowdsourcing aspect of the system.

- **Story**: The sequence of messages/events shown in a dialogue style, interleaved with user interactions for the user to ensure comprehension. The message can consist of text, images, voice recordings, or a combination thereof. There can also be commentary by the "3rd-person narrator" to explain something without having an actor say it (i.e.: system message). The user interactions can take the form of exercises, such as responding to a multiple choice question, arranging words (or writing using keyboard) to fill in what a character said, or voicing out part of the conversation. In other cases, the user interactions can be used to make the user part of the story and alter the flow of its events (DnD style).
- **Narrative**: The story narration refers to the flow events that take place in the story, otherwise known as "story structure". This is independent from the language of the story, but cannot be created without an initial translation.
- **Translation**: One instance of a story narrative in a particular language.
<!-- - **Forum**: -->


## User roles

Every user is both a learner and a contributor at the same time. 
- **Learner**: Playing stories written by contributors. Even while learning, a user can contribute by reporting mistakes and up/down-voting stories.
- **Contributor**:
  - **Story narrator**: In this mode, a user suggests a new story by building its narrative from scratch. The user should have good storytelling skills.
  - **Translator**: In this mode, the user translates an existing story into the target language, given it does not already exist.
  - **Editor**: Users with keen eyes may notice errors in stories (narration or translation). They can suggest edits to fix the mistake, or react to reports by learners.


### User privileges

The list of actions a user can perform (i.e.: a subset of the app's features) depends on the privileges the user earned, and are as follows:

- **Playing**
  - Play a story
  - Upvote a story
  - Downvote a story
  - Report an error in a story
  <!-- - Participate in story forum/discussion -->
- **Content creation**
  - **Narration**
    - Submit a new story (for approval)
    - Approve a story
	<!-- - Suggest story merging (2 separate stories written in separate language that are structurally the same. can happen when 2 people have the same idea but don't speak common languages). -->
  - **Translation**
    - Request story translation in the chosen language
    - Submit a translation to a story
    - Approve a translation
  - **Editing**
    - Suggest an edit to the story narrative
    - Suggest an edit to a translation
    - Upvote/Downvote an edit to the story narrative
    - Upvote/Downvote an edit to a translation
    - Approve an edit to the story narrative
    - Approve an edit to a translation
- **Languages**
  - Request a new language to be listed in the options
  - Approve a new language request

> _Note: the actions are the innermost list items. The categorization is simply for better organization and navigability._

Gaining a privilege depends on the amount and type of points the user has, as outlined in the next section.


## Point Systems

A system similar to StackOverflow's reputation is used to determine whether the user enjoys a particular privilege, and also the reward obtained from completing an action.

There are multiple but related point systems, each concerned with a different aspect of using the system.
A separate points counter exists for each of the following criteria:

- Learning
- Story narration
- Story translation
- Suggesting improvements


### Systems

The relation between the different points depends on each privilege.
The reason separate systems/counters exist is that each of them focuses on a particular skill the user has that can be more relevant to some privileges/actions than others.

#### Learning

This focuses more on how much the user has learned using the application.
It can be calculated through the number of stories completed, hours spent, score at the end of the story, and so on.

#### Story narration

This metric focuses on the story narration skills on the user.
It uses statistics such as how many stories the user has authored, how many votes they received, how many users played these stories, average/total time spent by the learners on these stories, how many mistakes have been reported, and the average score of the users at the end of the story.

#### Translation

This metric takes into account how many stories the user has translated and the feedback on these translations. Translation affects the user's score in both the source and target languages (even though they are still separate). Upvotes/downvotes on the story in the target language are taken into account.

#### Suggesting edits

Some users may not be great story tellers or translators, but have a sharp eye for spelling and grammatical errors. This metric benefits such people by rewarding them for upvotes and approvals on their suggested edits. It also slightly affects their narration and translation scores when their relevant suggestion is accepted.

### Integration

The point system is used with the privilege system to determine what actions the user can do and what rewards they get for these actions. Each privilege has its own function that determines whether the user earned it by combining a list of parameters in a unique way to ensure that the relevant parameters are used appropriately.

Parameters:
- **S<sub>C</sub>**: How many stories the user has completed in this language
- **S<sub>A</sub>**: How many stories exist in this language
- **S<sub>W</sub>**: How many stories the user wrote in this language
- **V<sub>T</sub>**: The total number of upvotes for the story (in all languages)
- **V<sub>L</sub>**: The number of upvotes for the story in the specific language
- **E<sub>A</sub>**: The number of approved edits by the user
- ...

A story's up/down-votes statistics are local to each language. This way, the user is not confused about structure vs. language, but statistics and comparisons could still be made about the quality of the story narrative and its translation.


> _Note: The idea of "point systems" above might better be merged into these "parameters"._

**Example:**
|     Action           |       Condition       |      Reward      |
|----------------------|-----------------------|------------------|
| Play story           | `true`                | +1 S<sub>C</sub> |
| Suggest              | S<sub>C</sub> &gt; 5  | +1 E<sub>A</sub> |
| Downvote             | ...         | -1 ... |
| | |

<!-- TODO: determine the amount of points needed for each privilege.
TODO: determine how many points are rewarded for each action.
Quality + Quantity based rewards (https://link.springer.com/chapter/10.1007/978-3-319-69131-2_32#Sec3) -->

The condition can be any function that evaluates to a boolean value determining whether the user has earned this privilege.
The reward can be any series of changes to the different points.
Points should be determined based on a combination of the quality and quantity of the contributions (which should be reflected in the appropriate formula).

To kickstart the system, users will start with a set of points that can be customized by the developers.


## Contributing

This section goes over the systems outlined in the previous 2 sections in more details, explaining how many points are required for each action and how many are rewarded, as well as the reasoning behind these formulas.

> _TODO_

<!--
### Adding a new story

### Adding a new translation

### Editing a story narrative

### Editing a story translation
-->

## TBD

Unknowns that are yet to be determined.

### Story publishing

It is not yet clear how the story will be peer-reviewed before publishing.
If it is not made public, who can see it to give their review, and how will they see it? Will there be a special page for it that appears once a user has access to it?

### Story editing by author

Should the author be allowed to edit the story directly without waiting for community feedback?
How about while it is in the review stage?

Is anyone else allowed to suggest edits to a story while it is in review stage?

### Forum

Having a forum for each stories where people can discuss, ask, and share more information.