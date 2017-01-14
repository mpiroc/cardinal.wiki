# Useful links:

## Public
* Project Management: [Cardinal on Trello](https://trello.com/b/WquWKFsi)
* Continuous Integration and Continuous Delivery: [Cardinal on Travis CI](https://travis-ci.org/mpiroc/cardinal)
* Chat: [Cardinal on Slack](https://cardinal-srs.slack.com/)
* Spaced repetition algorithm: [SuperMemo 2 algorithm](https://www.supermemo.com/english/ol/sm2.htm)

## Private

These are the services that I use to host cardinal. If you're interested in hosting your own instance of Cardinal, this is a good place to start.

* Database: [Firebase](https://firebase.google.com/).
  * Important: If you create your own firebase, be sure to set up your rules as described [here](https://github.com/mpiroc/cardinal/blob/master/firebaseRules.json).
* Hosting: [Amazon Web Services](https://aws.amazon.com/). I host cardinal as a static website using:
  * Storage: [S3](https://aws.amazon.com/s3/)
  * CDN: [CloudFront](https://aws.amazon.com/cloudfront/)
  * DNS: [Route 53](https://aws.amazon.com/route53/)