**Logging in and Accessing Timeline:**

As a user, I would be able to log in to my account.

Steps:
> 1) Input username.
> 2) Input email.
> 2) Input password.
> 2) Input password confirmation.
> 3) Login.
> 4) View account information.

Risk:
> Low Security

Priority:
> High

Task breakdown:
> Make login page

> Create submission forms

> Add error messages

Acceptance Testing: 

> Test 100% login completion rate

> Test for comprehensive error messages

***

**Composing, Editing, and Posting Statuses to Timeline:**

As a user, I would be able to create new posts, edit my posts, and post my status to my timeline.

Steps:
> 1) Create/Edit post link.
> 2) Write message.
> 3) Optionally add image.
> 4) Post message.

Priority:
> High

Task breakdown:
> Create timeline and status pages

> Create models for timeline and statuses

> Create buttons and input boxes for writing and posting messages

Acceptance Testing: 

>  Test 100% edit/post/creation completion

>  Test for comprehensive error messages upon incorrect data or required fields being empty

***

**Sending and Accepting Friend Requests:**

As a user, I would be able to send friend requests to people and accept friend requests that are sent to me.
Steps:
> 1) Search friend's name.
> 2) Push "Send Friend Request"\"Accept Friend Request".

Risk:
> The people sending friend requests may not be who they say they are.

Priority:
> High

Task breakdown:
> Create friends list page

> Create system for sending and accepting friend requests

> Authenticate friends against user database

Acceptance Testing: 

>  Test 100% code coverage on sending/accepting friend requests

>  Ensure 100% database display rate for a logged-in user's friends

***

**Interacting with Friend's Posts:**

As a user, I would be able to interact with my friend's posts such as viewing and scrolling through friend's timelines.

Steps:
> 1) Be logged into your account.
> 2) Press the "like" or "comment" button.
> 3) Continue scrolling through timeline.

Risk:
> The people commenting may not be who the profile says.

Priority:
> Medium

Task breakdown:
> Add viewing pages for timelines

> Link viewing pages to user's friendslist

> Create interactive buttons to perform actions to a user's friend's posts

Acceptance Testing: 

>  Test 100% code coverage on creating a comment

>  Test 100% code coverage on liking posts along with no duplicates

***

**Liking, Sharing, and Commenting on Friend's Posts**

As a user, I would be able to like, comment, and share my friend's posts on their status or timeline.

Steps:
> 1) Be logged into your account.
> 2) Press "like", "comment".
> 3) If "comment" or "like" is chosen complete the post action.

Risk:
> People may not be who they say they are online.

Priority:
> Medium

Task breakdown:
> Add comment model to posts and timeline

> Add sections in database for storing comments

> Add display pages for individual posts' comments

Acceptance Testing: 

>  Test 100% code coverage on creating a comment

>  Test 100% code coverage on liking posts along with no duplicates

***

**Checking, Updating, and Accessing user inbox:**

As a user, I would like to check messages from other users that I have sent or received from other accounts. 

Steps:
> 1) Sign into your user account.
> 2) Enter your inbox in the navigation bar at the bottom of the screen.
> 3) Click any of the cards in the bottom half of the page to view old chats of sent or received messages.

Risk:
> Scams or malicious messages can be sent through messages to users. Compromising accounts and passwords

Priority:
> Medium

Task Breakdown:
> Add message model for user message information.
> Create new views for listing threads in inbox, creating threads, and viewing threads in inbox.
> Create templates for the inbox and old messages.

Acceptance Testing: 

> Test 100% of viewing user messages.

> Test 100% on checking if users are established friends.

***

**Sending Messages Directly to Users:**

As a user, I would like to send private messages directly to and from other users on the rally app.

Steps:
> 1) Sign into your user account.
> 2) Enter your inbox in the navigation bar at the bottom of the screen. 
> 3) Either access old messages or click start a direct message.
> 4) Enter your friends username and proceed to message them in the middle box.

Risk:
> Unregulated messages to and from others on the app

Priority:
> Medium

Task Breakdown:
> Add body text field to message model.
> Create views for sending messages and checking for user friends.
> Check whether or not a user is the sender or receiver within the views.
> Create form for sending messages.

Acceptance Testing: 

> Test 100% of sending user messages.

> Test 100% of message length and receiving messages.



