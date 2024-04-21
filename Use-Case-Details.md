# Use Case Details

## Title: User Registration
**Actor**: User
### Scenario:

1. Users have to put their personal information like First Name, Last Name, Email, Password & Image (optional).
1. The system will then check if the information is unique and if there’s an existing user with at least the same email address or not.
1. If the user’s information is unique, then the system will provide an access token for the user to log into the system and use the application. 
### Exception:

1. Too many server requests are not controllable for the server.
1. Too many users at the same time can cause server traffic.
1. User Email is not unique.
### Precondition:

1. Users can read and write English.
1. Users have devices that support internet service.
1. Users have an internet connection.
1. Users are familiar with mobile applications or web browsers.
1. Users have the url or mobile application downloaded in their desired system.

### Postcondition:

1. Successful: The user gets redirected to the profile page.
1. Unsuccessful: The user will get an error relevant to the mistakes he/she has made during inputting the information or any server error.
1. Exception: Stay on the same page if possible.

## Title: Posting in the Feed.
**Actor**: User as Author
### Scenario:

1. Users can create posts by clicking on the add post icon.
1. Users will then get a dialogue box for the post to create.
1. Users need to fill out either text image or both.
### Exception:

1. Too many server requests are not controllable for the server.
1. Too many users at the same time can cause server traffic
1. Invalid File Type.
1. Text Size overflow.


### Precondition:

1. Users can read and write English.
1. Users have devices that support internet service.
1. Users have an internet connection.
1. Users are familiar with web browsing and can interact with websites.
1. The user has to be registered on the system.

### Postcondition:

1. Successful: The user successfully created a post.
1. Unsuccessful: Due to a server problem user can’t post. The user can see an error message, and the system is asking to try again.
1. Exception: Stay on the same page if possible.

# Title: Post Reactions & Comments.
**Actor**: User as viewer
### Scenario:

1. Users can react to a post.
1. Users can comment on a post.
1. One user’s reaction will be shown to all of the users to whom the post is visible.
1. Commentators will be able to edit their respective comments.
1. The author of the post will be able to delete a comment if he/she doesn’t want it.

### Precondition:

1. Users have devices that support internet service.
1. Users have an internet connection.
1. Users are familiar with web browsing and can interact with websites.
1. The user has to be registered on the system.

### Postcondition:

1. Successful: The user successfully added a reaction or a comment on the post.
1. Unsuccessful: Due to a server problem user can’t post. The user can see an error message, and the system is asking to try again.
1. Exception: Stay on the same page if possible.


