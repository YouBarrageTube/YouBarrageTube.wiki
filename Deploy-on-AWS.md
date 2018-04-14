## Deploy

1. Setup AWS
* [create AWS instance](https://hackernoon.com/tutorial-creating-and-managing-a-node-js-server-on-aws-part-1-d67367ac5171)
* Login to AWS instance:
  * copy youbarragetube.pem to `.ssh/`
  * run command to login to aws instance: `ssh -i "youbarragetube.pem" ubuntu@ec2-18-220-148-28.us-east-2.compute.amazonaws.com` (Note that the address here may differ, you should check address on EC2)
* [git clone from github repo in AWS](https://help.github.com/articles/connecting-to-github-with-ssh/)
* [install mongodb](https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-ubuntu-16-04)
* run mongodb: `brew services start mongodb`(for test on local machine)
* run commands:
  * npm install
  * node app.js

2. Redirect HTTP request from port 80 to port 3000. `iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080
`

2. [Connect to domain name](https://www.quora.com/How-do-I-route-my-GoDaddy-domain-name-to-my-Amazon-EC2-web-server).