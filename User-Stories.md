# Users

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
    * I would like the website to log me in upon successful completion of the login form.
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
    * I can log out of my account and be redirected to the landing page.
      * So that I can easily log out to keep my information secure.


## Teams

### Add Team

* As a logged in user, I want to be able to add a new team. 
  * When I'm on the `/teams` page:
    * I can add a new time by clicking on the "add new team" button.
      * So that I can successfully add a team.

### Viewing Teams

* As a logged in user, I want to be able to view all the teams I created.
  * When I'm on the `/teams` page:
    * I can view the ten most recently created teams.
      * So that I can view all my teams.

* As a logged in user, I want to be able to view a specific team and the associated information such as sport type, location, logo image.
  * When I'm on the `/teams/:teamId` page:
    * I can view the details of a single team, as well as the associated information.

### Updating Teams

* As a logged in user, I want to be able to edit a team by clicking `edit` button next to each team. 
  * When I'm on the `/teams/:teamId` page:
    * I can click "Edit Team" to make changes to a team. 
      * So that I can change the information such as sport type, location, or logo image.

### Deleting Teams

* As a logged in user, I want to be able to delete a game by clicking the "delete team" button next to each team. 
  * When I'm on the `/teams/:teamId` page:
   * I can click a delete button associated with the team to permanently delete that team.
     * I will receive a confirmation modal asking if I am sure I want to delete the team.
       * So if I change my mind about the team, I can easily remove it.


## Games

### Create a Game

* As a logged in user I can create a game between two teams.
  * When I'm on the `/games` page:
    * I can add a new game.
      * So I can display the game information.

### Viewing Games

* As a logged in user, I want to be able to view all the games I have created.
  * When I'm on the `/games/:gameId` page:
    * I can view up to 10 games at a time.
      * So that I can keep track of all my games whether they are open or closed.

### Updating Games

* As a logged in user, I want to be able to edit my games (before the start time only) by clicking on a pencil icon button associated with the game.
  * When I'm on the `/games/:gameId` page:
    * I can click the pencil icon button to make permanent changes to any game I created as long as it is before the start time.
      * So that I can fix any errors in the game.

### Deleting Games

* As a logged in user, I want to be able to delete any game (before the start time only) I created by clicking a "delete" button associated with the game.
  * When I'm on the `/games/:gameId` page:
   * I can click a "delete" button associated with the game to permanently delete that game.
     * I will receive a confirmation modal asking if I am sure I want to delete the game.
       * So if the game is cancelled or I do not have the proper information to display, I can easily remove it.


## Odds (Moneyline, Spread, Totals)

### Add an Odds to a Game

* As a logged in user, I want to be able to add an odd to a game.
  * When I'm on the `/games` or `/games/:gameId` pages:
    * I can click the "add odds" button next to a game.
      * I can add an odds to the game with the specified team or teams.
       * So that the game will have the proper betting information.

### View All Odds on Games

* As a logged in user, I want to be able to view all odds associated with a game.
  * When I'm on the `/games` or `/games/:gameId` page:
    * I can view all the odds I created with an associated game.
      * So that I can see a list of all my games with odds.

### Updating an Odds on a Game

* As a logged in user, I want to be able to edit the odds on a game (before the start time only) by clicking on a pencil icon button associated with the game.
  * When I'm on the `games` or `/games/:gameId` pages:
    * I can click the pencil icon button to make changes to an odds on a game I created as long as it is before the start time.
      * So that I can fix any errors in the odds.

### Delete an Odds from a Game

* As a logged in user, I want to be able to delete any odds associated with a game by clicking a "delete odds" button next to a game. 
  * When I'm on the `/games` or `/games/:gameId` pages:
   * I can click the "delete odds" button associated with a game to permanently delete that odds.
     * I will receive a confirmation modal asking if I am sure I want to delete the odds.
       * So if I no longer want to be have that odds, I can delete them. 


## Game Results

### Add a Game Result

* As a logged in user, I want to be able to add a result to any game I have created. 
  * When I'm on the `/games` or `/games/:gameId` or `/game-results` pages:
    * I can add the final result of a game.
       * So that the game will have the proper information. 

### Viewing Game Results

* As a logged in user, I want to be able to view all the games that have ended - game results. 
  * When I'm on the `/game-results` page:
    * I can view all games that are finished.
