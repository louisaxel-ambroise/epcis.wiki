# Introduction

The EPCIS standard allows the user to create **subscriptions** or **standing queries** on the repository. These subscriptions usually specify the parameters to filter the events they need to receive as well as an HTTP URL to send the results to.

EPCIS 2.0 introduced the use of WebSockets for the subscriptions.

**FasT&T EPCIS repository** supports both kind of subscriptions.

## Data model

The subscriptions are stored in the database in the `subscriptions` schema. The schedule and parameters are both stored in the database, so any restart of the repository will keep them and start sending the events where it stopped.

## How it works

Each time a new request is stored in the repository, a trigger registers it for each active subscription. This way, the repository ensures that no request is omitted for any subscription, independently of the schedule or the concurrent processing of the capture requests.

A background worker process periodically checks if any subscription trigger is due and, if so, filters the pending requests and tries to sends the results to the callback URLs.

### Websocket subscriptions

The websockets subscriptions are stored the same way as the other types of subscriptions. They are deleted from the database as soon as the connection is closed, or automatically deleted after a restart (in case of a crash recovery for example), as the connection was obviously closed at that point.

### Triggered subscriptions

The EPCIS specification allows the subscription to contain a `trigger` field instead of a schedule.

The FasT&T repository contains a trigger endpoint to run these subscriptions and send the results. The endpoint is:

`GET {baseUrl}/v1_2/Trigger?triggers=value1;value2`

**Note:** the trigger name `stream` allows to receive the events as soon as they are stored in the repository. It does not need to be triggered using the endpoint mentioned above.

# Production environment

This background worker process might not be suitable for a production environment where multiple instances of the repository are working in parallel.

If that's your case and you externalize the processing of the subscriptions, you'll need to implement and register your own version of the `FasTnT.Application.Services.Subscriptions.ISubscriptionListener` interface.
