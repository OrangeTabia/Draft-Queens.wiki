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


## Bets

### Place Bet

* As a logged in user, I want to be able to place a new bet on a game via moneyline, spread, or totals. 
  * When I'm on the `/sports/games` or `/watchlist` page:
    * I can place a new bet by clicking on the "place bet" button next to each game.
      * So that I can successfully submit my bet.

### Viewing Bets

* As a logged in user, I want to be able to view all of my open and settled bets.
  * When I'm on the `/mybets` page:
    * I can view the ten most recently open or settled bets.
      * So that I can view my current and past betting history.

* As a logged in user, I want to be able to view a specific bet with its associated comments and status (lost/won, settled/open).
  * When I'm on the `/mybets/:id` page:
    * I can view the details of a single bet, as well as the associated comments and status (lost/won, settled/open).
      * So I can keep a detailed record of the specified bet. 

### Updating Bet

* As a logged in user, I want to be able to edit my bet by clicking an `edit` button next to each bet. 
  * When I'm on the `/mybets/:id` or `/mybets` pages:
    * I can click "Edit Bet" to make changes to a bet as long as it is before the start of the game.
      * So that I can change the amount I am betting or how I am betting (moneyline, spread, or totals) before the start of the game. 

### Deleting Bet

* As a logged in user, I want to be able to delete a bet by clicking the "delete bet" button next to each bet. 
  * When I'm on the `/mybets/:id` or `/mybets`, or pages:
   * I can click a delete button associated with the bet to permanently delete that bet as long as it before the start of the game.
     * I will receive a confirmation modal asking if I am sure I want to delete the bet.
       * So if I change my mind about the bet, I can easily remove it.


## Comments

### Create a Comment

* As a logged in user associated to bet, I want to be able to add comments to that bet.
  * When I'm on the `/mybets/:id` page:
    * I can add a new comment to the bet.
      * So I can give my thoughts to my friends who can view my bets.

### Viewing Comments

* As a logged in user, I want to be able to view all the comments associated with a bet.
  * When I'm on the `/mybets/:id` page:
    * I can view up to 5 comments at a time.
      * So that I can know the responses of my friends regarding my bet.

### Updating Comments

* As a logged in user, I want to be able to edit my comments by clicking on a pencil icon button associated with the comment.
  * When I'm on the `/mybets/:id` page:
    * I can click the pencil icon button to make permanent changes to any comment I posted.
      * So that I can fix any errors in my comments.

### Deleting Comments

* As a logged in user, I want to be able to delete any comment I created by clicking a X button associated with the comment.
  * When I'm on the `/mybets/:id` page:
   * I can click an X button associated with the comment to permanently delete that comment.
     * I will receive a confirmation modal asking if I am sure I want to delete the comment.
       * So if I shouldn't have publicly said something, I can easily remove it.


## Friends

### Add a Friend

* As a logged in user, I want to be able to add friends(only those who have an account) to my account.
  * When I'm on the `/friends` page:
    * I can click the Invite Friends button.
      * I can add a friend to my friends list by entering their email.
       * So that All my friends and I can split expenses fairly.

### View Friends

* As a logged in user, I want to be able to view all of my friends names in a list.
  * When I'm on the `/friends` page:
    * I can view all my friends names with a scroll bar.
      * So that I can see a list of all my friends.

* As a logged in user, I want to be able to view the bets of each of my friends individually.
  * When I'm on the `/friends/:friendId` page:
    * I can view all their open bets.
      * So I can see what they are betting. 

### Delete Friends

* As a logged in user, I want to be able to delete any friend by clicking into their profile and clicking the delete button. 
  * When I'm on the `/friends/:friendId` pages:
   * I can click an X button associated with my friend to permanently delete that friend.
     * I will receive a confirmation modal asking if I am sure I want to delete my friend.
       * So if I no longer want to be friends with this person, I can delete them. 


## Watch List 

### Add Game to Watch List

* As a logged in user, I want to be able to add a game to my watch list. 
  * When I'm on the `/home`  or `sports/:sportId/games` pages:
    * I can click the "Add to Watch List" button next to a game. 
       * So that I can add the game to my watch list. 

### Viewing Watch List 

* As a logged in user, I want to be able to view my watchlist for games I may intend to place bets on. 
  * When I'm on the `/watchlist page:
    * I can view all games that I have placed on my watchlist.

### Delete Game from Watch List

* As a logged in user, I want to be able to delete a game from my watch list. 
  * When I'm on the `/watchlist page:
    * I can click the "Delete" button next to a game.
       * So if I no longer have interest in placing a bet for that game, I can remove it from my watch list. 


