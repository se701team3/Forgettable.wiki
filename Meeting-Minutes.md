# A1 Meeting 1

Date: 1/03/2022<br>
Absent: Louis<br>
Topic: First meeting<br>
Minute taker: Hazel<br>

## Agenda

* Introductions
* Discuss Brief
* House Keeping
  * Decide team name
  * Check everyone joined GitHub org
  * Check if people know about how issues work
* Decide GitHub rules
* Etiquette rules/Team agreement

## GitHub rules

* Don't commit directly to master
* Always squash commits
* Always have peer reviews
  * 1 reviewer for issues
  * 2 reviewers for Pull Requests
* License: MIT license

## Eitquette Rules/Team agreement

* Do PR reviews before coding to avoid blocking people
* Update Wiki
  * LATER: create format standard for Wiki
* PR code changes must be covered by tests
* Document naming conventions
  * Commit messages
  * LATER: Document in wiki
* Squash merge all pull requests

## Team agreement:
1. Treat everyone with respect. Absolutely no harassment, sexism, racism, or hate speech will be tolerated. 
2. Zero tolerance for any bullying and offensive/abusive language, know the difference between banter and toxicity. 
3. No NSFW or obscene content. This includes text, images, or links involving any form of graphically disturbing content.
4. If you want to advertise anything, please ask for permission first.
5. Be considerate when in voice channels and mute your mic when necessary. 
6. If you see something against the rules or something that makes you feel unsafe, let the moderators know. We want this server to be a welcoming space!

## Decisions

* Use React.js, Node.js (possibly Typescript)
* Goal: get basic functioning state MVP
* Split into groups once workload and project has been decided upon
* Agile workflow
* Whole group meetings once a week for sprint planning
  * Tuesday 7pm - may be changed later
* Next meeting to decided on project Saturday 11am

## Action points

* Everyone thinks of one project idea and puts it in the Discord channel
* Make google drive - Syon
* Find missing person
* Decide on name - Try think of one by next meeting - Make Poll

# A1 Meeting 2

Date: 5/03/2022<br>
Absent: Vanshika<br>
Topic: Project Idea, Team Name finalisation, Sorting out Tasks/Teams<br>
Minute taker: Seong<br>

## Note

* When we choose a project, we should take into account a project that everyone could have the ability to work on

## Agenda

* Finalise project idea
    * Go through ideas channel and vote for project ideas:
    * Song Recommendation Service (Syon)
    * Name remembering App (Jiaru)
    * Wordle style App where you do simple daily tasks (Raina)
    * Pokemon Bank Robbery Game (Jimmy/Darpan)
    * Assignment Management App (Samuel)
    * Gym goers meetup app (Adam)
    * Uni student/Flat budget management app (Joel)
* Final Project Idea: Name Remembering App
* Finalise name: Forgettable

## Timeline

* Assignment 1 Due Date: 21 March 12:00AM (17 days)
  * Set up a scope and get a proportion of the project done which will be picked up by the second group in the last half of the sem
  * Get everything done by last Friday (18th March)

## Action points

* Functionality brainstorming
  * What is our MVP and what is our Nice to Haves
  * Categorise “goal functionalities list” into must haves/nice to haves
* Tech Stack
  * MERN stack
* Roles
  * Frontend/Backend Roles
  * People Learning MERN (for first few days)
  * Set up initial project:
    * Create React App
    * Set up the CI/CD
      * Tests
      * ESLint/Prettier
    * API Design
    * DB Design
    * Frontend Architecture
  * Issues and Setup:
    * Frontend, Backend and UI/UX teams get everything set-up and initial tickets written by Monday 7th March

# A1 Backend Meeting 1

Date: 6/03/2022<br>
Topic: Initial DB Design and Setup<br>
Minute taker: Seong<br>

## Agenda

* Initial discussion about backend

## Action points

* DB Design
  * Creating user document
    * Username and ID
    * Array of ObjectIDs (of people encountered)
  * Creating a document of users encountered
    * User details (Company, Location, social media link, etc...)
  * Create Initial Tickets

# A1 Backend Meeting 2

Date: 7/03/2022<br>
Topic: Initial ticket creation + Naming conventions<br>
Minute taker: Syon<br>

## Agenda

* Create tickets to handle:
  * Mongoose Models/Schemas for:
    * Users
    * Persons
    * Encounters
  * API GET endpoints for:
    * /persons
    * /persons/:personID
    * /encounters
    * /encounters/:encounterID
* Discuss naming conventions for the API
* Discuss naming conventions for files
* Discuss which authentication solution to use

## Resolutions

* All required tickets created
* The ‘people’ endpoints were renamed to ‘persons’
* All models should be named singularly, while endpoints are named as plurals
* The models/routes/controllers files will be named as follows
  * example.model.ts
  * example.route.ts
  * example.controller.ts
* We will be using Firebase for authentication

# A1 Frontend Meeting 1

Date: 5/03/2022<br>
Notetaker: Jiaru<br>

## Agenda

* UI Design decisions
  * Homepage version
  * Colour scheme
* CSS
* Architecture
  * Pages
  * Shared components

## Decisions

* Home page version
  * The team decided that we will have separate pages for persons and encounters, + an additional dashboard page which shows the X most recent people and encounters, with a “view all” button to navigate to the other pages with 
* Colour scheme
  * Team voted on colour scheme and decided on Choice 1 (primarily yellow)
* CSS decision
  * Team decided to use normal CSS modules

## Architecture initial breakdown

Assigned person will create issues for the respective component/page

* Pages
  * Sign up (Jiaru)
  * Sign in (Calvin)
  * Dashboard (Cameron)
  * Persons (plural) (Corban)
  * Create/edit person (Darpan)
  * Create encounter (Hazel)
  * Person (Jiayou)
  * Encounters list (Raina)
  * Settings (Jiaru)
* Components
  * Button (Calvin)
    * Conditional icon
    * Dynamic style 
    * Click handler 
  * Navbar (Cameron)
  * PersonCard (Corban)
    * Displayed on the persons page
  * Avatar (Darpan)
    * Dynamic style (size)
    * Default image?
  * Encounter card 
    * Full version (Hazel)
    * Summary version (Jiayou)
  * Modal pop up (Raina)
  * Search bar (Jiaru)
  * Input field (Calvin)
    * Can just wrap library component, but with custom styling
  * This is not a component, but we want a colors.ts file (Cameron)

For each page, the person making the page can create components as they see fit e.g. profile side bar can be a component

## Action points

* Full encounter component now has a delete button instead of an edit button 
  * Communicate this to backend
  * DELETE /encounters/:id kinda thing 
* Everyone make issues for the above pages/components by Tuesday 8th Weekly meeting




