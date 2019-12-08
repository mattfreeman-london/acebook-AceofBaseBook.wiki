Blog Post - written by Matt, covering Friday 6 December 2019

It's the end of the first week, and here's our update as to where we are with DashBook. 

Firstly, Faduma and Andy took on the challenge of allowing our users to delete or update their posts after they've been made. Although this hasn't been pushed to the master branch yet, the functionality is there. Our users also get an alert if they try and delete someone else's posts. This was achieved with a lot of trial and error, and a fair amount of Googling. Tests need to be written to show this is working in all cases, and that's an update for next week. 

Amy and myself sorted out allowing our users to insert line breaks in their posts. It turned out to be two simple changes - firstly changing the posts text field to a text area, and then discovering and implementing 'simple format' - many thanks to Emma for helping us work out where to do that!

With help from Andy, Amy then added a navigation bar to all our pages. This currently allows the user to sign up, log in, or sign out from any page. We plan to make this navigation bar responsive to the current state of the user - for example, once you're logged in, only the sign out link will be shown. We also want to add a Home Page link, a Posts link, and an icon. 

I also took some time to work through the Rubocop results and clear up our code. There were over 200 offences detected at the start, and with some careful editing I reduced that to 11. This included altering the parameters that Rubocop worked with - Rails produced a lot of code for us with some long lines, so it didn't seem right for Rubocop to be detecting them. 

We ended the Retro by talking about the best parts of the week:
Andy: Teamwork and collaboration
Faduma: learning Rails (also teamwork!)
Amy: learning Rails, ticking off Bootstrapper, Heroku and Travis (and teamwork!)
Matt: Heroku (and teamwork!)

Overall, the mood was very positive going into the weekend. We're expecting to see some additional challenges on Monday, and we're looking forward to them. 