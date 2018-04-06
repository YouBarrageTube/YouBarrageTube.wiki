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