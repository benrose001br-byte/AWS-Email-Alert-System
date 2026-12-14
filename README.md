# AWS Email Alert System

An AWS project that sends automatic email alerts using Amazon SNS and EventBridge Scheduler, with no servers and no code.

## How it works
1. An SNS topic is created and my email is subscribed and confirmed.
2. An EventBridge schedule publishes a message to the topic on a repeating rate.
3. SNS delivers the message to my inbox.

## Services used
- Amazon SNS
- Amazon EventBridge Scheduler
- AWS IAM (execution role)

## Screenshots
See the PNG files in this repository.
