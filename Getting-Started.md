**Welcome to Queue! This quick start guide will get you up and running in approximately ten (10) minutes.**

### Requirements

Before we start, you will need to set up an account on these third-party platforms:

1. [Trello](https://trello.com): Backend Queue Management System. We recommend cloning our [template Trello board](https://trello.com)
2. [Netlify](https://netlify.com): Frontend website hosting
3. [Zapier](https://zapier.com) (optional): Only required if you need to send SMS reminders. Integrating your Trello board with Twilio.
4. [Twilio](https://twilio.com) (optional): Only required if you need to send SMS reminders. Platform for sending SMS.

Please ensure that you have created an account on at least 1. and 2. before proceeding.

For Trello and Netlify, they offer a very generous free tier that should suffice for most small scale use cases e.g. up to 150 daily tickets. In the event that you have a larger use case, you may be charged for Netlify's Serverless Function Invocation as [listed here](https://www.netlify.com/pricing/).

If you require SMS reminders, you will need to pay for [Twilio's SMS](https://www.twilio.com/sms/pricing/sg) and to upgrade [Zapier](https://zapier.com/pricing) based on your usage volume

### Overview of Steps

1. Configuring of Trello Board as a Queue, with multiple lists for each ticket status.
2. Configuring of Netlify and deployment of the frontend queue.
3. Setting up of Twilio as an SMS delivery service. Only required if you need to send SMS reminders.
4. Triggering of Twilio via Zapier when the ticket status is changed to ALERTED. Only required if you need to send SMS reminders.