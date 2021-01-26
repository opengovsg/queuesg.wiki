**Welcome to Queue! This quick start guide will get you up and running in approximately ten (10) minutes.**

### Requirements

Before we start, you will need to set up an account on these third-party platforms:

1. [GitHub](https://github.com): Source Code Repository. We use this to store the codebase.
2. [Trello](https://trello.com): Backend Queue Management System. We recommend cloning our [template Trello board](https://trello.com)
3. [Netlify](https://netlify.com): Frontend website hosting

Please ensure that you have created an account on at least 1, 2 and 3 before proceeding.

#### OPTIONAL: Required if you need to send SMS reminders
4. [Zapier](https://zapier.com): Integrating your Trello board with Twilio.
5. [Twilio](https://twilio.com): Platform for sending SMS.

For Trello and Netlify, they offer a very generous free tier that should suffice for most small scale use cases e.g. up to 150 daily tickets. In the event that you have a larger use case, you may be charged for Netlify's Serverless Function Invocation as [listed here](https://www.netlify.com/pricing/).

If you require SMS reminders, you will need to pay for [Twilio's SMS](https://www.twilio.com/sms/pricing/sg) and to upgrade [Zapier](https://zapier.com/pricing) based on your usage volume

### Overview of Steps

1.  Configuring of Trello Board as a Queue, with multiple lists for each ticket status.
2.  Configuring of Netlify and deployment of the frontend queue.
3.  Setting up of Twilio as an SMS delivery service. Only required if you need to send SMS reminders.
4.  Triggering of Twilio via Zapier when the ticket status is changed to ALERTED. Only required if you need to send SMS reminders.