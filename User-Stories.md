# Account Management

## Sign Up

- **As a new visitor**, I want to sign up for an account so I can interact with posts and other users.
  - **Acceptance Criteria**:
    - Can enter a unique username and email.
    - Receives feedback on successful account creation or errors.
    - Opens modal from button on navbar

## Log In

- **As a returning user**, I want to log into my account to manage my activities and contributions on the site.
  - **Acceptance Criteria**:
    - Can enter my registered email and password.
    - Receives feedback on successful login or errors.
    - Opens modal from button on navbar

## Log Out

- **As a logged-in user**, I want to securely log out to protect my account when I'm done using the site.
  - **Acceptance Criteria**:
    - Can click a log out button.
    - Receives confirmation of successful logout.
    - Button on sidebar under Account heading

## Demo User Access

- **As a prospective user**, I want to explore the site with a demo account before deciding to sign up.
  - **Acceptance Criteria**:
    - Can access the site's features using a demo account.
    - Button on login modal.

## Blog Page

- **As any user**, I want to be able to see a blog page for existing users. 
- **As a logged in user**, I want to be able to view my own blog page.
  - **Acceptance Criteria**:
    - Can click on a blog name and see a list of posts they either created or reblogged, with the most recent at the top.
    - Can switch to see the user's liked posts in a list, with the most recent at the top.
    - Can switch to see a list of other users that this blog user is following.
    - Found at /blogs/:blogname

# Posts

## Viewing Posts

- **As any user**, I want to be able to see a feed of posts I may like. 
  - **Acceptance Criteria**:
    - Can view randomized posts in a feed to see new users and content they may not have interacted with before.
    - Can view posts to see if Thermos is a site they would like to use before signing up.
    - Found at home for non-logged in or at Explore link in sidebar for logged in user.

- **As a logged in user**, I want to be able to see a feed of posts only from blogs I follow.
  - **Acceptance Criteria**:
    - Posts organized by most recent at the top 
    - Found at home for logged in user

## Reblogging Posts

- **As a logged in user**, I want to be able to share posts that I want on my page and show to my followers.
  - **Acceptance Criteria**: 
    - Can click a button at the bottom of the post to open a modal that allows user to reblog post.
    - Can delete posts from their page that they have reblogged using button at the bottom of post.

## Creating Posts 

- **As a logged in user**, I want to be able to create my own posts to show on my page and to my followers.
  - **Acceptance Criteria**:
    - Can click on any of a range of post types to create, including Text, Photo, Video, or Audio found using buttons at the top of main page.
    - Opens a modal to input post information.
    - Can update any posts that they created using button at the bottom of the post.
    - Can delete any posts that they created using button at the bottom of the post.

# Comments

## Viewing Comments 

- **As any user**, I want to view the comments on an existing post.
  - **Acceptance Criteria**:
    - All comments list after the original post, ordered by oldest at the top and newest at the bottom.

## Adding, Updating, Deleting Comments

- **As a logged in user**, I want to be able to add, update, and delete comments on posts.
  - **Acceptance Criteria**: 
    - Can click to reblog a post and add comments, which may be text, photo, video, or audio.
    - Can update comments they created on a post using button at the bottom of the post.
    - Can delete their reblog of a post, thereby deleting the comment with it using button at the bottom of the post.

# Likes

## Viewing Likes on a Post

- **As any user**, I want to be able to see likes. 
  - **Acceptance Criteria**:
    - View number of likes at the bottom of each post

## Viewing List of Likes

- **As any user**, I want to be able to see a list of posts that a blog I am looking at likes.
  - **Acceptance Criteria**: 
    - Can click on likes on user page to see list of liked posts.
    - Takes user to  /blogs/:blogname/likes

- **As a logged in user**, I want to be able to see a list of posts I like.
  - **Acceptance Criteria**:
    - Can click on likes on the menu to the side of the main feed.
    - Takes user to /likes

## Adding and Removing Likes

- **As a logged in user**, I want to be able to add or remove likes.
  - **Acceptance Criteria**:
    - Can click like button to add a like to that post.
    - Can click like button again to remove their like from that post.
    - Found at the bottom of the post.

# Followers/Following

## View Followers

- **As a logged in user**, I want to be able to see who is my follower, another user following my blog.
  - **Acceptance Criteria**:
    - Can view a list of users that follow their blog on a link on the side of the main feed.
    - Takes user to /followers

## View Following 

- **As any user**, I want to view a list of users that are following the blog I am looking at.
  - **Acceptance Criteria**:
    - Can click on followers on any user page and see the users who follow this blog.
    - Takes user to /blogs/:blogname/following

- **As a logged in user**, I want to view a list of users that are following my blog.
  - **Acceptance Criteria**:
    - Can click on link on the side of the main feed to see a list of users following their blog.
    - Takes user to /following

## Follow and Unfollow Blogs

- **As a logged in user**, I want to be able to follow blogs whose content I enjoy, or unfollow them if I change my mind. 
  - **Acceptance Criteria**:
    - Can go to a user's page and click to follow using button at the top of the page.
    - Can go to a user's page that they follow and click to unfollow using button at the top of the page.

# Bonus

# Tags 

## Reading tags

- **As any user**, I want to be able to read tags on a post.
  - **Acceptance Criteria**:
    - Can view tags listed at the bottom of any post made by the user whose page they are on or, if on feed, the user they follow that shared the post.

- **As a logged in user**, I want to be able to add tags to posts that I reblog or create. I also want to be able to remove tags I don't want.
  - **Acceptance Criteria**:
    - Can add tags to the bottom of a post as they are reblogging or creating it in the modal popup.
    - Can delete tags from a post they created as they are reblogging or creating it, or by updating the post in the modal popup.

# Search

## Searching tags

- **As any user**, I want to be able to search the site for posts that fit my interests.
  - **Acceptance Criteria**:
    - Can put text into the search bar that matches with tags on any posts

# Settings

## Updating settings

- **As a logged in user**, I want to be able to update my blog name and password.  
  - **Acceptance Criteria**:
    - Can click to update blog name or password from /settings page.
    - Opens a modal to update the information listed.


## Delete user account
- **As a logged in user**, I want to be able to delete my account permanently.
  - **Acceptance Criteria**:
    - Can click button to delete blog from /settings page
    - Opens a modal confirming delete and reminding user that this is a permanent action.





