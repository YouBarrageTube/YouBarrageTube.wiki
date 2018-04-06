## Our Mission:

Create a platform for users to write bullet comments on YouTube videos, and display these comments on the top of the videos. Users can see their own comments and other users' comments floating on the top to videos. This will allow users to be able to share their opinions on every moment of every video and make watching YouTube videos more fun. A simple example would look like the following:

![](https://github.com/ZhenguoChen/YouBarrageTube/blob/master/docs/img/demo.png)

## Technologies

* frontend
  * Vue.js
  * HTML
  * CSS

* backend
  * Node.js
  * MongoDB
  * AWS


## Deploy

Our project is deployed on AWS. We create a EC2 instance and run our server on it. For more details, go to this [page](https://github.com/ZhenguoChen/YouBarrageTube/wiki/SetUp/_edit).

## Design Decisions

We changed from React to Vue.js, because Vue.js can be integrated better with YouTube API. Also, Vue.js provides a better way for us to manipulate CSS animation.

We choose MongoDB, because the data we want to store are simple and straight and MondoDB is convenient to use.

We transferred from Google App Agent to AWS, because AWS provides a easy way for us to create instance and configure our environment.

## Team Coordination Processes

* Stand up meeting every two or three days.
* A meeting to work on project together and fix some problems.
* Sprint planning meeting at the beginning of every iteration.
* Sprint Retrospective meeting at the end of every iteration.

## Work Distribution

Generally, Zhenguo and Yuhan are working on backend, deployment and documentation, and Liangjun is working on front end.

### Iteration 1

We discussed about the user stories together. Then, Liangjun created a basic form for our web app, Zhenguo deployed the form on the Google App Agent, and Yuhan took care of setting up tracking platform and domain name setup.

### Iteration 2

* During second iteration, Liangjun was working bullet comment effect, Zhenguo transferred our web app from Google App Agent to AWS and deployed MongoDB, and Yuhan worked on the documentation.