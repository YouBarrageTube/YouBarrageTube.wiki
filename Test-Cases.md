# Test Cases
## Overview
We used [mocha](https://www.npmjs.com/package/mocha) and [chai](https://www.npmjs.com/package/chai) as our testing frameworks, and [mochawesome](http://adamgruber.github.io/mochawesome/) as our test report generator. We created 21 test cases totally, 6 for the comment APIs testing and the rest 15 for the video APIs testing. Basically these test cases will comprehensively test the APIs' responses in different condition.

## Usage
In the project directory, type following commands to invoke the unit tests:
```bash
npm install mocha mochawesome chai chai-http --global
cd server
node app.js &
cd test
mocha comment.test.js video.test.js --reporter mochawesome
```

## Result
**21/21** test cases passing. 
Test report can be view at `server/test/mochawesome-report/mochawesome.html`(or [click here](http://youbarragetube.com/mochawesome-report/mochawesome.html))
### Comment APIs Group
**6/6** test cases passing.

Tests on APIs for inserting and fetching comments of the video.

Test result output in terminal:
```zsh
  Comment APIs
    ✓ should return 200 status code if with VideoID
    ✓ should return 400 status code if without VideoId
    ✓ should return 200 status code if with complete parameters
    ✓ should return 400 status code if videoId missing
    ✓ should return 400 status code if comment missing
    ✓ should return 400 status code if videoTime missing
```
Test report:

![](https://github.com/ZhenguoChen/YouBarrageTube/blob/related_video/docs/img/testreport1.jpeg)

### Video APIs Group
**15/15** test cases passing.

Tests on APIs for getting popular videos, searching videos by keyword and getting videos with most comments.
Test result output in terminal:
```zsh
Video APIs
    ✓ should return 200 status code and 10 video results if without resultNum (142ms)
    ✓ should return 200 status code and 20 video results if resultNum is 20 (281ms)
    ✓ should return 400 status code if resultNum is smaller than 1(popular)
    ✓ should return 400 status code if resultNum is larger than 50(popular)
    ✓ should return 200 status code and 10 video results if with keyword and without resultNum (292ms)
    ✓ should return 200 status code and 20 video results if with keyword and resultNum is 20 (313ms)
    ✓ should return 400 status code if without keyword
    ✓ should return 400 status code if resultNum is smaller than 1(search)
    ✓ should return 400 status code if resultNum is larger than 50(search)
    ✓ should return 200 status code and 10 video results if with videoId and without resultNum (287ms)
    ✓ should return 200 status code and 20 video results if with videoId and resultNum is 20 (318ms)
    ✓ should return 400 status code if without videoId
    ✓ should return 400 status code if resultNum is smaller than 1(related video)
    ✓ should return 400 status code if resultNum is larger than 50(related video)
    ✓ should return 200 status code and get no more than 10 results
```
Test report:

![](https://github.com/ZhenguoChen/YouBarrageTube/blob/related_video/docs/img/testreport2.jpeg)






