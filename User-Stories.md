# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/register` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email or username and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/register` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the `/login` page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the landing page.
      * So that I can easily log out to keep my information secure.

## Servers

### Create Servers

* As a logged in user, I want to be able to create a new server.
  * When I click on the 'Add a server' button on the left server panel:
    * I can enter a server name and image and become the owner of the server.
      * So that I can create a space of my interests with friends.

### Join Servers

* As a logged in user, I want to be able to join servers.
  * When I click on the 'Explore' button on the left server panel:
    * I am directed to a page of public joinable servers.
      * So that I can join a space of my interests.

### Viewing Servers

* As a logged in user, I want to be able to view servers I'm apart of.
  * When I'm on the `/channels/@me` page:
    * I can view a sidebar with servers I am apart of.
      * So that I can see all my joined/created servers and their icons.

### Updating Servers

* As a logged in user and an owner of the server, I want to be able to edit my server.
  * When I click on the server dropdown menu:
    * I can click "Server Settings" to open a form and make changes to the current server.
      * So that I can fix any errors or update information for my server.

### Deleting Servers

* As a logged in user and an owner of the server, I want to be able to delete my server.
  * When I click on the server dropdown menu:
    * I can click "Delete Server" to open a confirm delete modal, then permanently delete my server.
      * So that I can remove any unwanted servers.

## Channels

### Create Channels

* As a logged in user and owner of the server, I want to be able to create channels within my server.
  * When I click on the '+' button on channels section on my server:
    * I can enter a channel name and type then create that channel.
      * So that I can create new spaces within the server for different topics.

### Viewing Channels

* As a logged in user and member or owner of the server, I want to be able to view channels within the server.
  * When I'm on the server's icon:
    * I can view a channel section with all of the channels available.
      * So that I can view and navigate to each channel.

### Updating Channels

* As a logged in user and an owner of the server, I want to be able to edit the channels within my server.
  * When I click on the 'Edit' button next to the channel name:
    * I can view a form and edit the channel name and/or type.
      * So that I can fix any errors or update information for my channel.

### Deleting Channels

* As a logged in user and an owner of the server, I want to be able to delete any channels within my server.
  * When I click on the 'Delete' button next to the channel name:
    * I can confirm through a delete modal, then permanently delete that channel.
      * So that I can remove any unwanted channels.

## Channel Messages

### Sending Channel Messages

* As a logged in user and member of the server, I want to be able to send messages in the server's channels.
  * When I click on channel page:
    * I can type text in the message input.
      * So that I can communicate in the channel.

### Viewing Channel Messages

* As a logged in user and member of the server, I want to be able to view messages in the server's channels.
  * When I click on channel page:
    * I can view a list of messages, the user icon that sent the message, and the timestamps for each message.
      * So that I can view communications in the channel.

### Updating Channel Messages

* As a logged in user and member of the server, I want to be able to edit the messages I have sent in the channel.
  * When I click on my sent message:
    * I can press an edit button to update the text in my message.
      * So that I can fix any errors or update the information of my message.

### Deleting Channel Messages

* As a logged in user and member of the server, I want to be able to delete any message I have sent in the channel.
  * When I click on my sent message:
    * I can press a delete button to delete my message.
      * So that I can remove any of my unwanted messages.

## Direct Messages

### Sending Direct Messages

* As a logged in user, I want to be able to send messages to other users.
  * When I click on another user's profile:
    * I can hit a send message button and open a direct message chat to type in the message input.
      * So that I can communicate with other users.

### Viewing Direct Messages

* As a logged in user, I want to be able to my view messages with other users.
  * When I click on a direct message chat or open a new chat with another user:
    * I can view a list of messages, the user icon that sent the message, and the timestamps for each message.
      * So that I can view communications with other users.

### Updating Direct Messages

* As a logged in user, I want to be able to edit the messages I have sent to another user.
  * When I click on my sent message:
    * I can press an edit button to update the text in my message.
      * So that I can fix any errors or update the information of my message.

### Deleting Direct Messages

* As a logged in user, I want to be able to delete any message I have sent to another user.
  * When I click on my sent message:
    * I can press a delete button to delete my message.
      * So that I can remove any of my unwanted messages.