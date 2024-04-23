# User Stories

## Users

#### Sign Up

- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the /signup page:
    - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form. 
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.

#### Log in

- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  - When I'm on the /login page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the lob-up form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.

#### Demo User

- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the /signup or /login pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
      - So that I can test the site's features and functionality without needing to stop and enter credentials.

#### Log Out

- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  - While on any page of the site:
    - I can log out of my account and be redirected to a page displaying recent FauxTweets.
      - So that I can easily log out to keep my information secure.

## 1. Channels

#### Create Channels

- As a logged in user, I want to be able to create new channels.
  - When I click the '+' button by the 'Channels' heading:
    - I can name, describe, and create a new channel.
      - So that I can have a context for messages between my teammates and I.

#### Viewing Channels

- As a logged in user, I want to view all the channels I am in.

  - When I scroll through the sidebar to the left:
    - I can view all the channels in the workspace that I have joined.
      - So that I can click to open the channel I want to view or post a message to.

- As a logged in user, I want to be able to view a specific channel and all its messages.

  - When I click on the channel:
    - I can view the messages of the channel, as well as the pinned messages, and the number of users.
      - So that I can read and write messages in the channel, find important messages, and see how many people can read my message.

#### Updating Channels

- As a logged in user, I want to be able to edit the channels I created by clicking an edit option in the channel menu.
  - When I click on the dropdown next to the channel in the menu, and select 'Edit':
    - An edit channel modal appears where I can edit the description or name of the channel, and submit my changes
      - So that I can update my channels to reflect changes in topic or context.

#### Deleting Channels

- As a logged in user, I want to be able to delete channels I created by clicking a Delete option in the channel menu dropdown.
  - When I click the dropdown next to the channel in the menu, and select 'Delete':
    - I can click "Confirm Delete" in the modal that appears to permanently delete a channel I have created, or "Cancel" to return in case I don't want to delete the channel.
      - So that when a channel becomes old and vacant, or otherwise needs removed, I can do so.

## 2. Messages

#### Create Messages

- As a logged in user, I want to be able to post new messages.
  - When I have opened a channel:
    - I should be able to write in the dialogue box that always exists at the bottom of the right panel.
    - I can write and submit a new message in a channel.
      - So that I can communicate to my teammates in the channel about the channel's context.

#### Viewing Messages

- As a logged in or logged out user, I want to be able to view a selection of the most recent messages in a channel.
  - When I have selected a channel from the channel menu:
    - I can view the most recent messages, and less recent messages if I scroll upward.
      - So that I can read and react to the messages from my teammates.

#### Updating Messages

- As a logged in user, I want to be able to edit my messages by clicking an Edit button on my message.
  - When I have selected the channel my message is in, and scroll to my message:
    - I can click "Edit" to make permanent changes to messages that I have posted.
      - So that I can fix any errors I make in my messages.

#### Deleting Messages

- As a logged in user, I want to be able to delete my messages by clicking a Delete button on the message.
  - When I have selected the channel my message is in, and scroll to my message:
    - I can click "Delete" on the message and "Confirm Delete" in the modal to permanently delete a message I have posted.
      - So that when I realize I said something useless or out-of-turn, I can easily remove it.