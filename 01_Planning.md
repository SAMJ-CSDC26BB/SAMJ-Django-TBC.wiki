# Planning

## What awre we doing for SAMJ?

### Whole System

- system must implement session management (Login, sessionID, JWT, …).
  - ->https://docs.djangoproject.com/en/5.0/topics/http/sessions/
- system consumes 1-3 external REST web service

#### What REST APIs we use

- Google gmail API (need to implement!)
- Google calendar API (nice to have)
- Sms mail reminders?? (nice to have, OPTIONAL)
- [Timezone API](https://timeapi.io/) (nice to have)
- GITHUB API for issue creation (SUPPORT) (nice to have)

### Backend

- HTTP endpoints of the BE component must return the data either as JSON
- HTTP endpoints of the BE component must manage resources using HTTP
  methods GET, POST, PUT and DELETE, each method at least on one HTTP
  endpoint.
- HTTP endpoints of the BE component could return the data as JSON and XML
  What we use: Django, SQLite DB

#### What we use for backend

- Django
- SQLite DB

### Frontend

- HTML5, CSS, JS
- HTTP endpoints of the FE component must consume resources using HTTP
  methods GET, POST, PUT and DELETE from at least one HTTP endpoint.
- The FE component should be designed in a way that it is w3c compliant (https://
  validator.w3.org/).
- The FE component should be responsive in a way that it has a dedicated view for
  mobile and desktop screens.
  What we use: Bootstrap

#### What we use for frontend

- Boostrap
- (and ofc JS, HTML5 and CSS)

### Between BE and FE

- communication between FE and BE components must be implemented using
  HTTP(S).
- The communication between FE and BE components must be implemented
  using asynchronous data transfer (AJAX).
- The system should offer a second individual FE component that communicates
  with at least three HTTP endpoints of the BE component.
- The BE component of the system could provide a PATCH HTTP endpoint, which
  is consumed by the FE component.

## Concepts

![alt text](resources/01_Planning/first_concept.png)
