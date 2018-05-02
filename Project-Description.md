## Our Mission:

Barrage means the commentary subtitles floating on and fly past on the video, it origins from a Japanese video website [Niconico](http://www.nicovideo.jp/). It's now very popular but unfortunately YouTube doesn't have such feature yet. So we are aiming to create a platform for users to write comments on YouTube videos, and display these comments on the top of the videos. Users can see their own comments and other users' comments floating on the top to videos. This will allow users to be able to share their opinions on every moment of every video and make watching YouTube videos more fun. Users also don't need to slide down the page to see the comments of the video. A simple example would look like the following:

![](https://github.com/ZhenguoChen/YouBarrageTube/blob/master/docs/img/demo.png)

## What We've Achieved

### Updated on Iteration 4
Basically, we've accomplished all the planned user stories. The website is running pretty well and our team loved it! But considering some users may not choose to turn to use our website just because we offer the commentary subtitles feature, so we decided to develop a chrome extension on this iteration. We've made it, the extension is now available at the [Google Chrome Extension Store](https://chrome.google.com/webstore/detail/youbarragetube/nfolmkdajkapgfohdagpadfcdfhijhne?hl=en). Now enjoy a whole new experience just on YouTube.

### Updated on Iteration 3:
We made great progress on this iteration! The skeleton of the website has been created, all of the core functions are usable. Basically, you can click any videos on the home page or search the videos by keywords, watching the selected YouTube video while adding and viewing the commentary subtitles.

You can try watching [Avengers Infinity War Trailer](http://youbarragetube.com/#/videos/A0D1h30kXlI), which is currently the video with most comments on our website, for a complete barrage experience.

## Technologies

* Frontend
  * Vue.js
  * React

* Backend
  * Node.js
  * Express
  * MongoDB
  * YouTube APIs
  * AWS


## Deploy

Our project is deployed on AWS. We create a EC2 instance and run our server on it. For more details, go to this [page](https://github.com/ZhenguoChen/YouBarrageTube/wiki/SetUp/_edit). We also set up auto deployment on this repo, normally the server will always run on the latest master branch.

## Design Decisions

* We switched from React to Vue.js, because Vue.js can be integrated better with YouTube API. Also, Vue.js provides a better way for us to manipulate CSS animation.

* We choose MongoDB, because we don't have a high performance requirement so we just pick a easy use one.

* We transferred from Google App Agent to AWS, because AWS provides a easy way for us to create instance and configure our environment.