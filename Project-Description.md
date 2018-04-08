## Our Mission:

Barrage means the comments floating on and fly past on the video, it origins from a Japanese video website [Niconico](http://www.nicovideo.jp/). It's now very popular but unfortunately YouTube doesn't have such feature yet. So we are aiming to create a platform for users to write comments on YouTube videos, and display these comments on the top of the videos. Users can see their own comments and other users' comments floating on the top to videos. This will allow users to be able to share their opinions on every moment of every video and make watching YouTube videos more fun. Users also don't need to slide down the page to see the comments of the video. A simple example would look like the following:

![](https://github.com/ZhenguoChen/YouBarrageTube/blob/master/docs/img/demo.png)

## Technologies

* Frontend
  * Vue.js
  * React

* Backend
  * Node.js
  * Express
  * MongoDB
  * AWS


## Deploy

Our project is deployed on AWS. We create a EC2 instance and run our server on it. For more details, go to this [page](https://github.com/ZhenguoChen/YouBarrageTube/wiki/SetUp/_edit).

## Design Decisions

* We switched from React to Vue.js, because Vue.js can be integrated better with YouTube API. Also, Vue.js provides a better way for us to manipulate CSS animation.

* We choose MongoDB, because we don't have a high performance requirement so we just pick a easy use one.

* We transferred from Google App Agent to AWS, because AWS provides a easy way for us to create instance and configure our environment.

## Team Coordination Processes

* Stand up meeting every two or three days.
* Work on project together after stand up meetings.
* Sprint planning meeting at the beginning of every iteration.
* Sprint Retrospective meeting at the end of every iteration.

## Work Distribution

Generally, Zhenguo and Yuhan work on backend, deployment and documentation, and Liangjun works on front end.

### Iteration 1

* We discussed about the project idea and user stories together. Everyone is involved in coming up with the user stories.
* Liangjun created a basic form for our web app.
* Zhenguo deployed the form on the Google App Agent.
* Yuhan took care of setting up tracking platform, inputting user stories and domain name setup.

### Iteration 2

* We worked on the documentation of HW5 together.
* Liangjun worked on basic skeleton of the page and the barrage effect.
* Zhenguo transferred our web app from Google App Agent to AWS and deployed MongoDB.
* Yuhan worked on endpoints of inserting comments into database and fetching comments from database.