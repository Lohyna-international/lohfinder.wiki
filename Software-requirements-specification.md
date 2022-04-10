# Purpose

## Intended Audience

The document is a public SRS for the Lohfinder app. Everybody can access and read the document. The development team is the target audience for the document. 

## Intended use

The development team use the document to create design, develop, and test the Lohfinder application.

## Scope

Business goals for the app are:
* Successfully complete a class on "Modern software development technologies"
* Develop PoC of a service to connect people who want to be volunteers with organizations that look for volunteers.


# Description

## User needs

The service users can be split into two groups: possible volunteers and organizers.

### Volunteer needs

Volunteers need to access a list of events of interest. Also, they want to get event details. Volunteers need to apply to the event and check whether the application is approved.

### Organizer needs

Organizers want to

* create events
* manage application forms for the event
* get a list of accepted volunteers.

## Assumptions & dependencies

The team develops a web application that consists of a client web app built with Flutter/Dart technology and a back-end service build with Python programming language. FastAPI will be used as a back-end framework. Also, we use a bunch of external service dependencies:

* Firebase for different client needs.
* A major PaaS cloud service provider to host our applications (GCP/Azure/AWS).
* Github as a git server and documents storage.
* Atlassian Jira as a kanban board.

# System features

## Functional Requirements

