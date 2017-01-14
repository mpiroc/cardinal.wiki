# Getting started

## Dependencies

 * [node.js](https://nodejs.org/en/). You can download it from nodejs.com, or install it through your favorite package manager (i.e. `apt-get install node`).
 * Once node.js is installed, navigate to the root of this repository and run `npm install` to install all remaining dependencies.

    ```
    cd /my/repos/cardinal
    npm install
    ```

## Running in development mode

    cd /my/repos/cardinal
    npm start

Then navigate to `http://localhost:8080` in your browser.

## Building for production

    cd /my/repos/cardinal
    npm run production 

## Deploying

All of Cardinal's logic is in the client, and it uses Google Firebase for the backend, so all you need is a static web server. Just upload the contents of `/my/repos/cardinal/production` to your favorite static web server (or use the suggestions from the 'Useful links' section below.

# Useful links:

## Public
* Project Management: [Cardinal on Trello](https://trello.com/b/WquWKFsi)
* Continuous Integration/Delivery/Deployment: [Cardinal on Travis CI](https://travis-ci.org/mpiroc/cardinal)
* Chat: [Cardinal on Slack](https://cardinal-srs.slack.com/). DM [@mpiroc](https://twitter.com/mpiroc) on twitter for access.
* Spaced repetition algorithm: [SuperMemo 2 algorithm](https://www.supermemo.com/english/ol/sm2.htm)

## Private

These are the services that I use to host cardinal. If you're interested in hosting your own instance of Cardinal, this is a good place to start.

* Database: [Firebase](https://firebase.google.com/).
  * **Important**: If you create your own firebase database, be sure to set up your rules as described [here](https://github.com/mpiroc/cardinal/blob/master/firebaseRules.json).
* Hosting: [Amazon Web Services](https://aws.amazon.com/). I host cardinal as a static website using:
  * Storage: [S3](https://aws.amazon.com/s3/)
  * CDN: [CloudFront](https://aws.amazon.com/cloudfront/)
  * DNS: [Route 53](https://aws.amazon.com/route53/)