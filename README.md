
    Use PostgreSQL for your database from the beginning (not SQLite3), that way your deployment will go much more smoothly.
    Users must sign in to see anything except the sign in page.
    User sign-in should use the Devise gem. Devise gives you all sorts of helpful methods so you no longer have to write your own user passwords, sessions, and #current_user methods. See the Railscast on Devise (which uses Rails 3) for a step-by-step introduction. The docs will be fully current.
    Users can send follow requests to other users.
    Users can create posts (begin with text only).
    Users can like posts.
    Users can comment on posts.
    Posts should always display the post content, author, comments, and likes.
    There should be an index page for posts, which shows all the recent posts from the current user and users they are following.
    Users can create a profile with a profile picture. You may be able to get the profile picture when users sign in using OmniAuth. If this isn’t the case you can use Gravatar to generate the photo.
    A user’s profile page should contain their profile information, profile photo, and posts.
    There should be an index page for users, which shows all users and buttons for sending follow requests to users the user is not already following or have a pending request.
    Set up a mailer to send a welcome email when a new user signs up. Use the Letter Opener gem to test it in development mode.
    Deploy your App to a hosting provider.
    Set up an email provider and start sending real emails.

Extra credit

    Make posts also allow images (either just via a URL or, more complicated, by uploading one).
    Use Active Storage to allow users to upload a photo to their profile.
    Make your post able to be either a text OR a photo by using a polymorphic association (so users can still like or comment on it while being none-the-wiser).
    Style it up nicely! We’ll dive into HTML/CSS in the next course.

Getting started

    Think through the data architecture required to make this work. There are a lot of models and a lot of associations, so take the time to plan out your approach.
    Build the new PostgreSQL Rails app $ rails new odinbook --database=postgresql, initialize the Git repo and update the README to link back to this page.
    Work your way down the list above! Each step will involve a new challenge but you’ve got the tools.
    You can populate data like users and posts using the Faker gem, which is basically just a library of sample names and emails. It may just be easier, though, for you to write your own seeds in the db/seeds.rb file, which gets run if you type $ rake db:seed.

Final step

    Before you move on, we would love it if you could send us your feedback on the Ruby on Rails course. Getting user(you) feedback is important so we can continue to improve the curriculum and get an idea of your experience.

