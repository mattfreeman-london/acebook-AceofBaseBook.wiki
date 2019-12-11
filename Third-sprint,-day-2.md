The second week of our project started with our coach (aka the client) assigning us a new ticket which was to be worked on and completed urgently, taking priority over all existing tickets. This new ticket required us to implement a user wall feature in our project, to the following specifications:

```
User is redirected to their wall when they log in (/:user_id)
User can go to any /:user_id to see each user’s wall
User can’t see any other user’s wall without logging in
User is redirected to login page
User can see other users’ wall when logged in
User can post on any user’s wall and the post only appears on that user’s wall
User can not update or delete posts or comments apart from their own (on any wall)
```

We started thinking about this on Monday and began to properly tackle it on Tuesday. This was a fairly complicated thing to implement as it would change the way our site worked - currently upon login, the user was taken to a page where all posts from all users were shown.

We made a start in the morning by generating a User controller. Until now we only had a controller for posts, and introducing a User controller should give us a new route - i.e. app/users/1 should be able to show us the details of user 1. However it wasn't quite as easy as that and by lunchtime we were all feeling a bit frustrated and stuck.

We spoke to our coach who suggested spending some time diagramming out the app and what we thought the new route should look like. This turned out to be a great idea - after diagramming and discussing we all found we were thinking along similar lines and were clearer about what steps needed to be taken.

Sadly we lost one of our group members at the start of the week, and this meant we had to decide how we were going to approach working as a 3. We agreed we would prefer to work all together rather than as one pair and one individual. After a day working like this, we noticed a couple of things. In a way it was more challenging to work in a 3. Here is what Matt had to say about this:

```
I’m a kinaesthetic learner, which means I learn by doing much more than I do by watching. This also means that sometimes, when I’m watching a pair partner code, I can start to switch off as my brain doesn’t associate watching with real activity. I’m learning to get better at noticing this and finding ways to avoid letting myself duck out of being part of the group.

This afternoon I noticed it happening when we hadn’t taken a break for a while, and when the chance to do something (in this case play a small browser game about a dinosaur) came up I jumped at it. My energy levels went back up, and I found myself waking up again. It only took a few minutes of playing the game to bring me back on board, and I found I could also still listen to the discussion whilst playing.
I’m aware I’ll need to communicate this with pair partners in the future, and ask for breaks if I need them. It’s good to know how I can break out of that tired-brain pattern and get back to a place where I can contribute again.
```

We remarked that we need to be better at remembering to take breaks as we have been forgetting this over the past week!

It was a more positive afternoon than it was morning. We got our route set up and persevered trying to get the index page of the app pointing at it, and we got there in the end with a bit of help from our coach. We had a retrospective at 4.30pm and that's where most of these points were raised. We discussed the fact that it had been a difficult morning and what we could do to help make things easier in future. We all felt we are still working on improving our attitude when faced with a difficult problem: it's very easy to get annoyed or overwhelmed when something isn't working, but it's much more productive (and harder!) to take a positive attitude and see it as an interesting problem to be solved.