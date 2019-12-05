Following a successful first two-day sprint where we managed to reach our MVP (Minimum Viable Product), we discussed in the morning's stand-up which tickets we would choose to prioritise for our second two-day sprint.

Our MVP already fulfilled the following tickets:

- Add test coverage, code quality and code style checks (Simplecov, Rubocop and Code Climate)
- Add continuous integration (Travis CI)
- User can sign up
- User can log in
- All posts appear on a single webpage
- User can create a new post

We decided to assign the following tickets for the next sprint:

- Deploy app onto Heroku
- Posts show the date they were posted
- Posts appear with newest post first
- Users can update and delete their own posts
- Posts can have line breaks in them

As with the first sprint, we played "Story Poker" where each member of the group estimated how long they thought each ticket would take to complete. We also switched up the pairs and randomly assigned pairs and tickets. For this sprint, Amy & Matt would take care of deploying the app to Heroku, and Faduma & Andy would be dealing with the more Rails-oriented tasks - starting with putting dates on the posts and changing the order the posts show in.

Faduma & Andy managed to tick these first two tickets off fairly quickly. They found that Rails already has a created_by/updated_at feature on the database, so they just needed to add this to our views to highlight the time a post was made at. In order to get the posts showing in reverse chronological order, they implemented a reverse.each.do method. Nice work!

The next ticket they moved on to proved more complicated: Users can update and delete their own posts. The first step was to generate a migration to associate posts with users in the database, using the following command:

```
rails g migration AddUserRefToPosts user:references
```

What they are still working on now is how to show in the post itself that it is associated to a particular user. This will be continued tomorrow...

Amy & Matt had a successful afternoon getting the app deployed onto Heroku - it was a fairly straightforward exercise. We first had to create a new account on Heroku and download the Heroku CLI. From there it was a case of following the steps advised on the Heroku site for deploying a Rails app with a database. We used the command ```heroku create``` to get the app created and then ```git push heroku master``` to get it pushed to Heroku. This gave us a unique URL for our site! We then had to run the command ```heroku run rake db:migrate``` to migrate our app's databases. There were a few more things to do - we had to create a Procfile in order to tell Heroku how to run our app, and make a couple of changes in the Gemfile in order to make sure the server was correctly set up. Then we pushed again - and our app is now online! Hooray! You can visit it at:

https://blooming-harbor-19656.herokuapp.com/

Once this was done, we used the remaining time before our afternoon retro to run Rubocop again and try to fix at least a few of the (approx) 230 "code offences" it had found - Rubocop is very fussy! Many of the offences were because we had not specified ```frozen string literal: true``` on some of our files. This is something which is not obligatory but Rubocop likes it to be done. By setting this to true, app performance is slightly improved by not allocating new space for the same string, therefore saving memory space and time. When you freeze a string object, you are telling Ruby not to let any of your programs modify it. By adding this magic comment in a selection of our files, and updating some other things such as changing double quotes to single, we were able to get down to under 200 offences(!!)