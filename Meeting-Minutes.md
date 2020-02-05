# Wednesday, February 5th, 2020 10:00 AM
MRT 022B

Present: Rachel, Reid, Nick

Absent: None

### GitLab
* Repo inside uOttawa GitLab
* Wiki already moved over, will need to be moved again, no sidebar for meeting minutes
* Still need to transfer CI (Travis to built-in GitLab CI) 
* Will need to give access to prof and TA
* Later on: ask about storing key for API
* Move to GitLab's KanBan boards once we have access (away from Trello) -> add backlog

### Questions for Co-op Student Survey
* Never got a copy of survey from previous team
* Ranking of features in terms of personal importance
* Gather information on program, terms completed
* What notifications would be important to you?
* What currently frustrates you about the user interface of the co-op nav?
* Rachel to create survey and send to Reid and Nick tonight
* Send to co-op and prof tomorrow morning

### Data Modelling
* Until we know structure, put in backlog

### Brand Guidelines
* Primary font is Myriad Pro, digital font is Roboto
* At some point we will need to download Myriad Pro, used in headers on uOttawa site and in uOttawa emails
* Might need to contact uOttawa IT for access to Myriad Pro
* Do everything in Roboto for now
* Note to be aware that a few corporate colours have tints

### Bilingualism
* Where to pull language info from, do we get it from SSO?
* For now use device language, default to French 

### Figma
* Use percentages on the screen, not absolute
* Mockups for iOS only -> Figma design kit
* Push forward on design this sprint
* Reid to send initial mockups to Brand Director for feedback

### Sprint Planning
* Survey draft to co-op and prof
* Mockups finished
* Migration to GitLab
* Continue to learn React Native
 

***

# Friday, January 31st, 2020 7pm - Sprint Planning
via Google Hangout

Present: Rachel, Reid, Nick

Absent: None

### UI Mockups
* No progress on getting code from previous team
* Nick to create project on Figma -> sent link on Slack
* Preliminary mockups for Wednesday
* Take responsibility for different parts
* Get pages worked out and then look at navigation (hamburger menu)
* Reid: Job search and results
* Rachel: Modelling basic data and relationships, interview
* Nick: Home page, profile page, contact page

#### UI Ideas
* Home page similar to video (feed), later priority
* Temporary homepage -> group of buttons linking to pages
* Follow uOttawa brand guidelines from website until we hear back from Marketing Director

### Infrastructure
* Nick to take lead
* Skeleton React project
* Setting up CI
* SSO not a priority for now
* Look into Ionic for React -> Nick
* Look into using something like SCSS
* Lots of commenting!
* Break everything down into components

### Other
* Reid to try to have a basic RN understanding by Wednesday
* Rachel to create separate Wiki page for user stories
* All tasks created and assigned in Trello

***

# Wednesday, January 29th, 2020 10:25 AM
CRX-C542

Present: Nick, Rachel, Reid
Absent: None

### API Information to Request
* https://github.com/nicksalt/COOP-Navigator-Mobile/wiki/CO-OP-Navigator-API

### Next Steps
* Come up with survey questions for Co-op office by end of the week

***

# Thursday, January 23, 2020 10:00 AM
Co-op Office Meeting Room

Present: Nick, Reid, Rachel, Marc-André (Co-op), Martin (uOttawa IT), François (uOttawa IT)

Absent: None

### OneApp
* Given to a broad look at the University's App strategy which is expected to launch in 2 years.
* Our app will likely be one of the first in this suite, Co-op has gotten the go-ahead from IT to do this app now
    * This means that we will need to strictly adhere to the look/feel that is envisioned for the future applications to be developed. Look/feel documentation/info will need to come from Central IT.
* Key success factor of our app will be ability to integrate. It needs to be easy to tie-in once OneApp is ready.

### API-First Approach
* Currently, the Co-op Navigator directly calls a DB. We will be calling APIs for all data access.
* Some (most?) of these APIs don't exist yet, we need to contact IT as soon as possible with a list of data we expect to want through the API.
* The structure of existing APIs is completely user-focused (all calls are based on a student/employee)

### Expected Progress
* Co-op does not seem pressed for us to meet any specific deadlines, trust us to have something to show them at the end of both this and the Fall semester.
* Co-op is happy to receive weekly to bi-weekly email updates.
    * We'll set up a mailing list and delegate making these weekly updates starting next week
* Measure of success by the end of the Fall semester is that the app is available on both App Stores (iOS/Google Play)
    * Eventually we will need uOttawa's App Store credentials for both stores, or hand the app over to them so they can place it on the stores

### Next steps from us:
* Come up with a comprehensive list of data we'd like to access through the APIs so that IT can start setting them up.
    * By next week's Wednesday meeting
* Come up with questions to ask Co-op students for more requirements gathering, use-case building
    * By next week's Wednesday meeting

### Next steps from Co-op/IT:
* Provide us with the look/feel guidelines
* SSO info/documentation

***

# Wednesday, January 22nd, 10am
CRX-C529

Present: Rachel, Nick, Reid

Absent: None

### Meeting with Co-op
* Gather user stories - "What do you want a user to be able to do?"
* Push notifications - automated for interviews, co-op can push too?
* Ranking of features
* Security and technologies
* Expectations of timeline
* Ask about status of new API - single sign on and access to co-op resources
* Ask about getting access to current code if no API
* Expectations of communication and check-ins (mockups, demos etc.)

### Initial User Stories
#### Top Priority
* As a user, I want to be able to login using my uOttawa credentials 
* As a student, I want to be able to view available co-op jobs
* As a student, I want to be able to apply to available co-op jobs
* As a student, I want to be able to filter co-op jobs by the same filters as the web version
* As a student, I want to get interview push notifications for new interviews
* As a student, I want to be able to see my interview schedule
* As a student, I want to be able to confirm an interview
* As a student, I want to be able to see the status of my applications
* As a student, I want to be able to see the feedback on my co-op reports 
* As an administrator, I want to be able to send push notifications to a co-op cohort
* As an administrator, I want to be able to send push notifications for interview schedule changes
* As a user, I want to be able to download the app for the App Store and the Google Play Store
* As a student, I want to be able to view the co-op office's contact information

#### Lower Priority
* As a student, I want to be able to add my interviews to my device's calendar
* As a student, I want to be able to report an interview conflict with an exam or lab
* As a student, I want to be able to view my resume
* As a student, I want to get a push notification when new jobs are posted
* As a student, I want to get a push notification when the status of a job I've applied to changes


Discussing of proposal, see related page

***

# Wednesday, January 15th, 10am
CRX-C529

Present: Nick, Reid, Rachel

Absent: None

### Timing
* Likely to be constrained by the co-op office this semester (branding, API etc.)
* Nick to email co-op office to get UI from previous team
* First meeting with Marc-Andre and Daniel is January, 23rd at 11:30am
* If we are waiting for things to do we could get student's opinion on what they'd like in a co-op app

### Technologies
* React Native project, everyone taking time to learn
* CI: look at options that integrate with GitHub and are IDE independent 
* Front end testing, maybe with Cypress
* GitHub for source control (need to add prof and TA), merging into master only after testing
* GitHub for sprint planning
* Slack for communication 
* Use another tool for issue tracking, something that integrates into our Slack, decision to try Trello, Nick to set up
* Code Editors/IDEs don't need to be the same but Rachel and Nick at least are going to use VSCode
* Need to find an Android device to test on, Nick might have one

### Testing
* Agreement not to do true TDD but write unit tests with every pull request

### CI
* CircleCI is free for the basic plan
* TravisCI comes free with GitHub Student, lightweight, has Slack integration, good docs
* Separate jobs for Android, iOS, and unit test builds
* Decision to give TravisCI a try
* Nick needs to sign up for the free TravisCI as he is owner of repo

### Roles?
* Don't want to assign concrete roles now
* Nick taking the lead on communication with co-op office

### Meeting with Co-op
* At meeting next Wednesday, come up with list of questions for co-op
* Slack channel for updates to send weekly to co-op