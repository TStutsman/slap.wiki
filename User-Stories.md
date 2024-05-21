# User Stories

## Users

### Sign Up

- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the /signup page:
    - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form. 
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.

### Log in

- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  - When I'm on the /login page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the lob-up form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.

### Demo User

- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the /signup or /login pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
      - So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  - While on any page of the site:
    - I can log out of my account and be redirected to a page displaying recent FauxTweets.
      - So that I can easily log out to keep my information secure.

## 1. Channels

### Create Channels

- As a logged in user, I want to be able to create new channels.
  - When I click the '+' button by the 'Channels' heading:
    - I can name, describe, and create a new channel.
      - So that I can have a context for messages between my teammates and I.

### Viewing Channels

- As a logged in user, I want to view all the channels I am in.

  - When I scroll through the sidebar to the left:
    - I can view all the channels in the workspace that I have joined.
      - So that I can click to open the channel I want to view or post a message to.

- As a logged in user, I want to be able to view a specific channel and all its messages.

  - When I click on the channel:
    - I can view the messages of the channel, as well as the pinned messages, and the number of users.
      - So that I can read and write messages in the channel, find important messages, and see how many people can read my message.

### Updating Channels

- As a logged in user, I want to be able to edit the channels I created by clicking an edit option in the channel menu.
  - When I click on the dropdown next to the channel in the menu, and select 'Edit':
    - An edit channel modal appears where I can edit the description or name of the channel, and submit my changes
      - So that I can update my channels to reflect changes in topic or context.

### Deleting Channels

- As a logged in user, I want to be able to delete channels I created by clicking a Delete option in the channel menu dropdown.
  - When I click the dropdown next to the channel in the menu, and select 'Delete':
    - I can click "Confirm Delete" in the modal that appears to permanently delete a channel I have created, or "Cancel" to return in case I don't want to delete the channel.
      - So that when a channel becomes old and vacant, or otherwise needs removed, I can do so.

## 2. Messages

### Create Messages

- As a logged in user, I want to be able to post new messages.
  - When I have opened a channel:
    - I should be able to write in the dialogue box that always exists at the bottom of the right panel.
    - I can write and submit a new message in a channel.
      - So that I can communicate to my teammates in the channel about the channel's context.

### Viewing Messages

- As a logged in or logged out user, I want to be able to view a selection of the most recent messages in a channel.
  - When I have selected a channel from the channel menu:
    - I can view the most recent messages, and less recent messages if I scroll upward.
      - So that I can read and react to the messages from my teammates.

### Updating Messages

- As a logged in user, I want to be able to edit my messages by clicking an Edit button on my message.
  - When I have selected the channel my message is in, and scroll to my message:
    - I can click "Edit" to make permanent changes to messages that I have posted.
      - So that I can fix any errors I make in my messages.

### Deleting Messages

- As a logged in user, I want to be able to delete my messages by clicking a Delete button on the message.
  - When I have selected the channel my message is in, and scroll to my message:
    - I can click "Delete" on the message and "Confirm Delete" in the modal to permanently delete a message I have posted.
      - So that when I realize I said something useless or out-of-turn, I can easily remove it.

## 3. Reactions

### Create Reactions

- As a logged in user, I want to be able to react to messages.
  - When I have opened a channel:
    - I should be able to see a smiley face button on each message I hover over.
    - I can click the smiley to reveal a list of emojis I can use to react to a message.
      - So that I can communicate to my teammates how I feel about their messages.

### Viewing Reactions

- As a logged in user, I want to be able to view all the reactions on each message in a channel.
  - When I scroll through the messages in a channel:
    - I can view the reactions of myself and my teammates on each message.
      - So that I can know how my teammates feel about each message.

### Removing Reactions

- As a logged in user, I want to be able to remove reactions I don't want by clicking the emoji button I want to remove
  - When I have scrolled to the message with the reaction I want to delete:
    - I can click the button with the emoji that I want to remove to delete that emoji reaction.
      - So that when I accidentally react with the wrong emoji, or change my mind, I can take my reaction back.

## 4. Workspace

### Create Workspace

- As a logged in user, I want to be able to create new workspaces for new groups.
  - When I click on the '+' button on the far left nav bar:
    - I should be prompted with a modal to create a new workspace.
    - I can enter in the name of my workspace, and a photo to use as the workspace icon.
      - So that I can create my new group of channels to separate different atmospheres and parties.

### Viewing Workspaces

- As a logged in user, I want to be able to view all the workspaces I have joined.
  - When I look on the left-most nav bar, I should be able to see all the workspaces I am currently a part of:
    - I can click any workspace to enter that workspace and choose from it's channels.
      - So that I can quickly switch workspaces and channels to get my messages to the right context.

### Editing Workspaces

- As a logged in user, I want to be able to edit workspaces that need a new name or icon
  - When I right-click on the workspace that I want to change, and select the 'Edit Workspace' option:
    - I can add my new workspace name and icon into the modal prompt that appears.
      - So that when the icon or group name changes, I can quickly adjust the workspace without re-creating all my channels

### Deleting Workspaces

- As a logged in user, I want to be able to remove workspaces that I don't need any more
  - When I right-click on the workspace I would like to delete, and select the 'Delete' option:
    - I am prompted by a confirmation modal with the option to 'Delete' or 'Cancel'.
      - So that when a workspace has run its course, and is no longer necessary, I can conveniently remove it from my navbar.