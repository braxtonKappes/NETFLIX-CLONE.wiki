# User Stories

## Users

### Sign Up

- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the `/` page:
    - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form.
        - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form 
      with my valid entries (except my password).
        - So that I can try again without needing to refill forms I entered valid data into.

### Log in

- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  - When I'm on the `/` page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the lob-up form.
        - So that I can seamlessly access the site's functionality.
  - When I enter invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with 
      my valid entries (except my password).
        - So that I can try again without needing to refill forms I entered valid data into.

### Demo User

- As an unregistered and unauthorized user, I would like an easy to find and clear button to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on the signup or login page `/login` `/signup`:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
        - So that I can test the site's features and functionality without needing to stop and enter 
          credentials.

### Log Out

- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  - While on any page of the site:
    - I can log out of my account and be redirected to the home page displaying recently reviewed albums.
        - So that I can easily log out to keep my information secure.

## My Channels

### Create Channels

- As a logged in user, I want to be able to create channels with a quick and easy button.
  - While on `/channels`:
    - I can create a channel.

### Viewing Channels

- As a logged in user, I want to be able to view channels.
  - While on `/channels`:
    - I can see all the channels available for booking.

### Deleting and Editing channels

- As a logged in user, I want to be able to delete and edit my channels.
  - While on `/channels/:channelId`:
    - I can edit/delete a channel.

## Profiles

### Create Profiles

- As a logged in user, I want to be able to create profiles with a quick and easy button.
  - While on `/profiles`:
    - I can create a profile.

### Viewing Profiles

- As a logged in user, I want to be able to view profiles.
  - While on `/profiles`:
    - I can see all the profiles available for booking.

### Deleting and Editing Profiles

- As a logged in user, I want to be able to delete and edit my profiles.
  - While on `/profiles/:profileId`:
    - I can edit/delete a profile.

## Movies

### Add Movies to a Channel

- As a logged in user, I want to be able to add movies to a channel with a quick and easy button.
  - While on `/`:
    - I can add a movie to a channel.

### Viewing Movies

- As a logged in user, I want to be able to see my movies via a channel.
  - While on `/mychannels/:channelId`:
    - I can see all the movies I have added to a channel.

### Removing a Movie from a Channel

- As a logged in user, I want to be able to remove movies from any one of my channels.
  - While on `/mychannels/:channelId`:
    - I can remove a movie from a channel.


