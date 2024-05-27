## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, name, and preferred password on a clearly laid out form.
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


## Notebooks

### Create Notebook

* As a logged in user, I want to be able to create a Notebook.
  * When I'm on the `/profile` page:
    * I can add a new notebook to my list of notebooks.
      * So I can have a location to store all writing centered around a specific topic

### Viewing Notebooks

* As a logged in user, I want to be able to view all of the notebooks I have created.
  * When I'm on the `/profile` page:
    * I can view all the notebooks I have previously created.
      * So I can see if any new entries need a new notebook or will fit within a previously created category

### Updating a Notebook

* As a logged in user, I want to be able to edit my notebooks by clicking an Edit button associated with the notebook.
  * When I'm on the `/profile` or `/profile/notebook/:notebookId` pages:
    * I can edit the name and theme of a notebook
      * So that I can fix any errors or change the name or theme as my understanding of each work evolves.

### Deleting Notebook

* As a logged in user, I want to be able to delete any notebook I have created.
  * When I'm on the `/profile` or `/profile/notebook/:notebookId` pages:
   * I can permanently delete any notebook which I have created.
     * I will receive a confirmation modal to make sure I am not deleting the notebook by mistake.
       * So if I decide I no longer enjoy the subject of the specific notebook I can leave it behind and start fresh.


## Entries

### Create an Entry

* As a logged in user I want to be able to add entries to a specific notebook on `/profile/notebook/:notebookId`
  * When I'm on the `/profile/notebook/:notebookId` page:
    * I can add a new entry to the notebook I am currently viewing.
      * So I can separate out my ideas for the specified notebook into separate files.

### Viewing Entries

* As a logged in user, I want to be able to view all the entries I have which are associated with a specific notebook.
  * When I'm on the `/profile/notebook/:notebookId` page:
    * I can view all my entries and rearrange them in which ever order I would like.
    * I can click on the entry I would like to see and it lets me view the entire contents of my entry.
      * So that I can keep my writing and thoughts more organized to help in my writing endeavors.

### Updating Entries

* As a logged in user, I want to be able to edit the contents of my entrie.
  * When I'm on the `/profile/notebook/:notebookId` page:
    * I can edit the order of my entries as well as the names of my entries.
      * So that I can rearrange my thoughts and update when needed.
  * When I'm on the `/profile/notebook/:notebookId/entry/:entryId` page:
    * I can edit the contents of my entries
      * So that I can write what ever I would like to and work on improving my skills over time

### Deleting Entries

* As a logged in user, I want to be able to delete any entry I created.
  * When I'm on the `/profile/notebook/:notebookId` page:
    * I can delete any entry I would like to by clicking on it.
  * When I'm on the `/profile/notebook/:notebookId/entry/:entryId` page:
    * I can delete the entry I currently have open and it will then divert me to the specified notebooks page.
      * I will receive a confirmation modal to make sure I am not deleting an entry by mistake.
        * So if I decide that I do not like any of my writing in that entry I can start over fresh.


## Posting Notebooks or Entries

### Create a post

* As a logged in user, I want to be able to post any notebook or sections of a notebook I feel ready to share with the community for critique.
  * When I'm on the `/profile` or `/profile/notebook/:notebookId` page:
    * I can click on a button associate with a notebook to set it to public which will add it to the public stream.
      * So that I can receive acclaim, criticisms, and/or critiques for my work from the community.
* As a logged in user, I want to be able to post any entries I feel ready to share with the community for critique.
  * When I'm on the `/profile/notebook/:notebookId` or `/profile/notebook/:notebookId/entry/entryId` page:
    * I can click on a button associate with a notebook to set it to public which will add it to the public stream.
      * So that I can receive acclaim, criticisms, and/or critiques for my work from the community.

### Viewing Posts

* As a logged in user, I want to be able to view all posts made to the public stream
  * When I'm on the `/public` page:
    * I can view cards of the most recent posts with a small sample of the entry or notebook.
    * I can click on the card to see the contents of the notebook or an entire entry.
       * So that I can read and enjoy both my and others writing to gain inspiration and experience a good piece of artwork.

### Updating Posts

* As a logged in user, I want to be able to change what entries within a notebook are available for the public to view and for any updates to my public notebooks or entries to be reflected in my post. 
  * When I am on the `/profile` or `/public/:publicId` pages:
    * I can update the information which is output within my posts via the left side information nav bar

## Friends

### Add a Friend

* As a logged in user, I want to be able to add friends to my account.
  * When I'm on the `/:userId/all`, `/:userId/dashboard`, or `/:userId/friends/:friendId` (opens a modal) page:
    * I can click the Invite Friends button, or add button on the Friends headliner.
      * I can add a friend to my friends list by entering their email.
       * So that All my friends and I can split expenses fairly.

### View Friends

* As a logged in user, I want to be able to view all of my friends names in a list.
  * When I'm on the `/:userId/all`, `/:userId/dashboard`, or `/:userId/friends/:friendId` page:
    * I can view all my friends names with a scroll bar.
      * So that I can see a list of all my friends.

* As a logged in user, I want to be able to view the details of expenses between each of my friends individually.
  * When I'm on the `/:userId/friends/:friendId` page:
    * I can view all expenses between me and my selected friend.
      * So I can see if either of us owe each other any money.

### Delete Friends

* As a logged in user, I want to be able to delete any any friend by clicking a X button next to their name.
  * When I'm on the `/:userId/all`, `/:userId/dashboard`, or `/:userId/friends/:friendId` (opens a model) pages:
   * I can click an X button associated with my friend to permanently delete that friend.
     * I will receive a confirmation modal asking if I am sure I want to delete my friend.
       * So if my friend never paid me, I no longer have to talk to them.