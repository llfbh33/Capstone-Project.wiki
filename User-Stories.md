## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the PenCrafted via a sign-up form.
  * When I'm on the `/` page and click on the sign up button:
    * I would like to be able to enter my name, username and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/` page and click the Login button:
    * I would like to be able to enter my username and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the login form.
      * So that I can seamlessly access the site's functionality.
  * When I'm on the `/` page:
    * I would like to be able to enter my username on a clearly laid out form.
    * If my username is valid, I would like to be able to enter my password in a clearly laid out form.
    * I would like the website to log me in upon successful completion of the login form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the `/` page, sign up modal, and log in modal to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/` page, sign up modal or login modal:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in authorized user, I want to log out via an easy to find log out button at the bottom of the left side navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the landing page.
      * So that I can easily log out to keep my information secure.


## Notebooks

### Create Notebook

* As a logged in authorized user, I want to be able to create a Notebook.
  * When I'm on the `/home` page:
    * I can add a new notebook to my collection of notebooks with a unique name and ability to provide a description of what types of writing the 
           notebook will contain.
       * So I can have a specific location to store all my writing which is centered around the topic I describe.
  * When I create a notebook 
     *I will be directed to the `/notebook/:notebookId` page.
       * So that I am able to start writing entries in my notebook right away.

### Viewing Notebooks

* As a logged in authorized user, I want to be able to view all of the notebooks I have created.
  * When I'm on the `/home` page:
    * I can view all the notebooks I have previously created.
      * So I can easily organize any new writing ideas I may have.

### Updating a Notebook

* As a logged in authorized user, I want to be able to edit my notebooks by clicking an Edit button associated with the notebook.
  * When I'm on the `/home` or `/home/notebook/:notebookId` pages:
    * I can edit the name and description of a notebook.
      * So that I can adjust the notebooks purpose as my writing evolves and my style changes.

### Deleting Notebook

* As a logged in authorized user, I want to be able to delete any notebook I have created.
  * When I'm on the `/home` or `/home/notebook/:notebookId` pages:
   * I can permanently delete any notebook which I have created.
     * I will receive a confirmation modal to make sure I am not deleting the notebook by mistake.
       * So if I decide I no longer enjoy the subject of the specific notebook or what I have written, I can leave it behind and start fresh.


## Entries

### Create an Entry

* As a logged in authorized user, I want to be able to add entries to a specific notebook.
  * When I'm on the `/home/notebook/:notebookId` page:
    * I can add a new entry to the notebook I am currently viewing.
      * So I can separate out my ideas within a notebook into subcategories, keeping my mind clear to boost my creativity.

### Viewing Entries

* As a logged in authorized user, I want to be able to view all the entries I have which are associated with a specific notebook.
  * When I'm on the `/home/notebook/:notebookId` page:
    * I can view all my entries and rearrange them in which ever order I would like.
    * I can click on the entry I would like to see and it lets me view the entire contents of my entry.
      * So that I can keep my writing and thoughts more organized to help in my writing endeavors.

* As a logged in authorized user, I want to be able to view a specific entry.
  * When I'm on the `/home/notebook/:notebookId/entry/:entryId` page:
    * I can view the entirety of an entries contents.
      * So that I can review and interact with what I have previously written.

### Updating Entries

* As a logged in authorized user, I want to be able to edit the contents of any of my entry.
  * When I'm on the `/home/notebook/:notebookId/entry/:entryId` page:
    * I can edit the contents of my entries.
      * So that I can write what ever I would like to and work on improving my skills over time.

### Deleting Entries

* As a logged in authorized user, I want to be able to delete any entry I created.
  * When I'm on the `/home/notebook/:notebookId` page:
    * I can delete any entry I would like to by clicking on a delete icon.
       * I will receive a confirmation modal to make sure I am not deleting an entry by mistake.
  * When I'm on the `/home/notebook/:notebookId/entry/:entryId` page:
    * I can delete the entry I currently have open and it will then divert me to the notebooks page from which the entry used to belong.
      * I will receive a confirmation modal to make sure I am not deleting an entry by mistake.
        * So if I decide that I do not like any of my writing in that entry I can start over fresh.


## Posts (Posting Notebooks or Entries)

### Create a post

* As a logged in authorized user, I want to be able to post any entry I feel ready to share with the community for constructive criticism.
  * When I'm on the `/home/notebook/:notebookId` or `/home/notebook/:notebookId/entry/entryId` page:
    * I can click on a button associate with an entry to set it to public which will add it to the public stream.
    * I can create a small blurb about my entry to let the community know my directive and inspiration for my writing piece
      * So that I can receive acclaim, criticisms, and/or critiques for my work from the community.

### Viewing Posts

* As a logged in authorized user, I want to be able to view all posts made to the public feed.
  * When I'm on the `/public` page:
    * I can view cards of the most recent posts with a small sample of the entry they posted.
    * I can click on the card to see the contents of the entire entry.
       * So that I can read and enjoy both my and others writing to gain inspiration and experience a good piece of artwork.

### Updating Posts

* As a logged in authorized user, I want to be able to update the message included in my post and have updates to my public entries reflected in my 
           posts.
  * When I am on the `/home` or `/public/:publicId` pages:
    * I can update message included with my post.
      * So that if I find a better way to explain the inspiration for my writing I can change what I previously wrote.
    * I can continue to add to my entries and they will be reflected in the public post.
      * So that I am able change what writing I share with the community depending on how confident I am feeling.

### Deleting Posts

* As a logged in authorized user, I want to be able to delete any post I have created.
  * When I'm on the `/home` or `/public/:publicId` pages:
    * I can remove any post of an entry which I have created from the public view.
      * I will receive a confirmation modal to make sure I am not removing an entry from the public view by mistake.
        * So if I decide that I am not quite ready to share what I have created I can take a step back for the time being.


## Comments

### Add a comment

* As a logged in user, I want to be able to comment on any public post of an entry.
  * When I'm on the `/public/:publicId` page:
    * I can click into a post and leave a comment about the users writing.
      * So that I can help build up others in the community, providing tips and critique on their efforts.

### View a comment

* As a logged in user, I want to be able to see all comments for a specific post when I am viewing that post.
  * When I'm on the `/public/:publicId` page:
    * I can view all posts for the specific entry.
      * So that I can see what other users thought about a specific piece.
* As a logged in user, I want to see all comments on my personal entries within my profile.
  * When I'm on the `/home`  page:
    * I can view all comments under the comments tab via the left side navigation bar.
      * So that I can see any ideas or constructive criticism provided to me while I continue improving my writing
* As a logged in user, I want to see all comments on my personal entries with the specified entry.
  * When I'm on the `/home/notebook/:notebookId/entry/:entryId`  page:
    * I can view all comments for the specific entry below where I edit my entry.
      * So that I can see any ideas or constructive criticism provided to me while I continue improving my writing

### Delete a comment

* As a logged in user, I want to be able to delete any comment I have made on any post or others have made on my posts.
  * When I'm on the `/public/:publicId`, `/home`, or `/home/notebook/:notebookId/entry/:entryId` pages:
   * I can click a delete button provided with any comment I have created or others have made on my posts.
     * I will receive a confirmation modal asking if I am sure I am not deleting the comment by mistake.
       * So if i am not feeling comfortable with what I have said to someone publicly about their work or I do not appreciate what someone has said to 
            me, I can remove it from site and mind.