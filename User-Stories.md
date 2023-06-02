# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Projects

### Create Projects

* As a logged in user, I want to be able to post a new project associated with my user profile - which could be personal or represent my business.
  * When I'm on the `/new-project` page:
    * I can fill out a form to submit a new project that includes project name, project description, project image(s), funding goal, and an optional reward.
      * That way I can create more of a social media presence and gain some funding from other users.

### Viewing Projects

* As a logged in _or_ logged out user, I want to be able to discover new projects that need funding.
  * When I'm on the (landing? discover? both?) **______** page:
    * I can view projects grouped with the following filters:
      * Recommended
      * Popular
      * Ending Soon

* As a logged in _or_ logged out user, I want to be able to view a specific Project and its associated Comments and General Information.
  * When I'm on the `/projects/:project_id` page:
    * I can view the content of the Project, as well as the associated Comments and General Information.
      * That way I could determine if a project is interesting enough for me to fund it or keep up to date with it, and if I decide to back the project I can comment on it.

### Updating Projects

* As a logged in user, I want to be able to edit my projects by clicking an Edit button associated with the Project from my 'Manage Projects' page that is accessible from the navbar upon login.
  * When I'm on the `/projects/current` page:
    * I can click "Edit" to make permanent changes to projects I have posted.
      * So that I can fix any errors I make in my projects or update funding goal information, project photo, description, etc.

### Deleting Projects

* As a logged in user, I want to be able to delete my FauxTweets by clicking a Delete button associated with the Project from my 'Manage Projects' page that is accessible from the navbar upon login.
  * When I'm on the `/projects/current` page:
    * I can click "Delete" to permanently delete a project I have posted with a modal that checks if I really want to delete it.
      * So that when I realize I want to abandon a project, I can easily remove it.

## Project Comments

### Create Comment

* As a logged in user, I want to be able to post new comments on a project IF I have backed the project.
  * When I'm on the `/new-comment` page:
    * I can write and submit a new comment if I have backed that project.
      * So that I can share my thoughts with other users and the owner of the project.

### Viewing Comments

* As a logged in _or_ logged out user, I want to be able to view a project's existing comments.
  * When I'm on the `/project/:projectId` page:
    * I can view the five(?) most recent comments.
      * So that I can read the thoughts of other users.


### Updating Comments

* As a logged in user, I want to be able to edit my own comments by clicking an Edit button associated with the comment in the comments section of the project page.
  * When I'm on the `/project/:projectId` page (how did we do the url for reviews on Airbnb?):
    * I can click "Edit" to make permanent changes to comments I have posted.
      * So that I can fix any errors I make in my comments.

### Deleting Comments

* As a logged in user, I want to be able to delete my comment(s) by clicking a Delete button associated with the comment in the comments section of the project page.
  * When I'm on the `/project/:projectId` page:
    * I can click "Delete" to permanently delete a comment I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.

## Project Backing and Rewards

### Add funding to a project

* As a logged in user, I want to be able to fund a project with a custom amount or by selecting the project's reward if I find it interesting.
  * When I'm on the `/project/:projectId` page:
    * I can select the project reward to fund the project or can enter a specific amount of funding that I feel is appropriate for the project.
      * So that I can support projects that I am interested in.

### Viewing Rewards/Funding on a Project I have not funded yet

* As a logged in _or_ logged out user, I want to be able to view a project's existing funding goal, funding progress, reward option, and a timeline of how long I have to back the project if I want to.
  * When I'm on the `/project/:projectId` page:
    * I can view the funding goal, how much funding the project has already received, the deadline to fund, and what the reward option will provide me if I fund via the reward.
    * I can click a Back this Project button that will lead to a form at `/project/:project_id/funding` with options to pledge with or without a reward.
      * So that I can support projects that I am interested in.


### Viewing Rewards/Funding on a Project I have funded

* As a logged in user, I want to be able to see a list of the projects I have funded, from a Backed Projects button in the navbar.
  * When I'm on the `/funding/current` page (not sure about this):
    * I can see a list of projects I have funded, which can be clicked to see the information about that specific project
      * So that I can keep track of funding transactions I have made and track the projects I have funded.

## Search Feature

### Use the search bar to make an inital site-wide search for projects

* As a logged in _or_ logged out user, I want to be able to search the Kickstarter site for projects with keywords like a category or name
  * When I'm on the (landing? discover? both?) **______** page:
    * I can type my search term into the search bar in the nav bar, which will redirect to the get all projects url with query filters.
      * So that I can navigate through the website to find projects that are particularly interesting to me.

### Use the discover button to search with prebuilt options

* As a logged in _or_ logged out user, I want to be able to search the Kickstarter site for projects by category
  * When I'm on the home(?) page:
    * I can see a Discover button in the navbar that opens a dropdown menu with the list of project categories, will redirect to the get all projects url with query filters.
      * So that I can navigate through the website to find projects that are particularly interesting to me without needing to come up with the search query on my own.
