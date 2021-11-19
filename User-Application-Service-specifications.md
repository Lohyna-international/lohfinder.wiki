## Description

This service is responsible for storing acceptances and rejections of organizers. It will be mainly used as support for other services, so it should satisfy next requirements:

* Be fast to response immediately for other service’s requests

* Be reliable enough, cause main flows of the application won’t work without it

* Support multi-tasking to handle several requests at the same time

* Provide some transaction mechanism not to return outdated response 

## Architecture

![image](https://user-images.githubusercontent.com/37078272/142635377-4a7bee02-138f-4068-85a3-8cc635520d6e.png)

## API

* SetStatus(eventId, userId, Status) returns statusCode

* GetStatus(eventId, userId) returns Status

* GetAllForUser(userId) returns StatusList

* GetAllForEvent(eventId) returns StatusList

## Use cases

### Applying to an event : 

* User selects event he is interested in

* User clicks “Apply” button and fills in form

* Item is been added to local DB with mark “No answer yet”

* Service notifies organizer about new request

* Organizer either approves or rejects it, in both cases we mark our item

* Service let’s volunteer know about organizer’s decision

### Listing all requests : 

* User opens “My requests” page

* User sees all his requests with mark (“No answer”, “Approved”, “Rejected”)


**Created by Nikita Zhavoronkov**

**Last updated: Oct 26, 2021 by Oleg Andrus1 min read**