# Description of architecture:

Overall system picture:
https://docs.google.com/drawings/d/1KkxLZduNFX8cpsLWnsupiWI7yCpUCA-pjl7P0F_3sjw/edit?usp=sharing

The client side will be organized into modules. These gain access to the DOM/Server via the Sandbox that lets me define which parts of DOM or Server each module has access to. The modules communicate via an observer messaging pattern. The client communicates with the server via websockets. 

For the server side it's using an MVC architecture where the controllers are the Routes (For hooks, API callbacks etc) and websockets (for communicating with the client). 

## Seminar tasks and sub components

https://docs.google.com/drawings/d/1eUBoEB8hsUOHA6Z7OMb47CNt0RvBPHe4_8J4QjSfI94/edit

I largely decided on this because I wanted to start organizing all the various front-end components I've designed into modules. I also felt that quite a few of the steps in this project would be stuff that I can re use in other projects. I will implement the full pattern described in: https://addyosmani.com/largescalejavascript/

The observer/messaging pattern described within will definitely be needed to handle incoming github data and user actions like subscribing etc. 

Client-side Frameworks Considered: 

Jquery - Feels like a massive library that I'll mostly end up using for  DOM selection & updating. Easy, but probably overkill.

BackboneJS: http://backbonejs.org/#examples - event focused, provides structure for organizing and updating different event modules, REST support (did REST matter for git API?) - designed to take data from an API. 

https://facebook.github.io/react - seems to be more about manipulating UI rather than handling events. The app is more about the user monitoring updates, i.e. dashboard-style which suggest some natural fit with the project. Having attemtped the initial tutorial and documentation, it seems like learning curve may be a major risk here.

Angular.js - more about tempting and dynamic views for user interaction. 

http://emberjs.com/ - dynamic HBS templates seem handy, easy to fetch JSON with a route and have it automatically update the template. Seems more multi-page oriented than SPA however components might remedy that. The key concept of ember routing doesn't seem highly relevant for this project as it's not likely to have a lot of pages. 

Spine - copfescript, query dependency

Hapi.js - their tutorial contained nothing about events. 

Sails.js - Db agnostic, web socket integration, mvc architecture which all seems quite appealing. The officially recommended course is paid however.. https://courses.platzi.com/courses/develop-apps-sails-js/

https://flightjs.github.io/  - looks complicated but it’s event driven and backed by twitter.. so.

Meteor.js - the full-stack-ness seems overkill. 

http://scaleapp.org/ - latest commit was in June 2015… Can’t be the future if it hasn’t been maintained in 1.5 yrs.

Bootstrap - CSS framework with optional JS for basic UI functions which I'm familiar with previously. 

In the end I decided to do startup tutorials for React, Sails, Flight and Ember based on their descriptions and potential fit with my project, but also since these are big popular names and therefore likely to be up to date. 

I found Ember to be quite easy to use and documentation good. But the concept of Ember makes it less of a natural fit for this project as I envision more of a SPA than a multi multi page site. 

With React I found the basics concepts very difficult to grasp. I had difficulties understanding the get started tutorial even, and I wrote it off based on my time budget with this project.

Looking at Flight I didn't find sufficiently in-depth getting started documentation. 

For UI/CSS I simply chose Bootstrap. I know how to use it, it gives me cross browser and ready to use components. I picked a theme which suited the type of UI i needed. There might be others, but I'm not a designer nor do I want to be. It's (probably) the most well known and popular CSS framework. 
- For charts I'll either use the chart components bundled with the theme or google visualization API. 


Sails
Will need to do the course…
https://courses.platzi.com/courses/develop-apps-sails-js/


Seminar 2:

Task 1
Answer the following questions:
* What does serverless architecture refer to?
* What's the trend over the last years where a web application's code is placed?
* What's a server-side web framework (a.k.a. "web application framework")?
* What can a server-side web framework do for you?
* What's the difference between an ORM and an ODM?
* What factors may affect your selection of a server-side web framework?
* Whats server-side web frameworks are there for programming languages such as Phyton, Java, JavaScript, C#, PHP, Ruby, etc.?
    * Frameworks for persistent data?
* What frameworks are there for Node.js, except for Express.js?
    * Frameworks for persistent data?


> Services that exclusively uses cloud providers to provide their server side. Or, using function as a service/invoke on event. AWS Lambda.
> Moving more toward FaaS
> easier to write, maintain and scale web apps. Common tools and librariy, i.e. routing, db interaction, sessions, auth, formatting output, security. Gives you routing, templating. 
> ORM 
> Opinionated or not, speed, learning curve, purpose of framework, lightweight or lots included, if it has an architecture, performance, caching, scalability, security.
> Python: Django & Flask, Java: Spark, JS: Express & Node, C# .NET, PHP laravel, Ruby on Rails. 
	>
> Socket.io, Meteor, Hapi.js, Sails.js

For persistance I wanted a document DB since I'm going to be working with API JSON responses etc. Not having to fit that into tables etc will save me a lot of time and help me work in a more agile way, so SQL is ruled out.
- I'm not going to allocate time to learning a new DB so mongoDB is really the only real choice here. 
- I could use mongoDB's own cloud or mLab. I chose mLab because I already have accounts and scrips for that I can just drop in. 



Server:
Github API commuication, notification handling, webhooks, send data to client, auth0, persistance 
(persist users selected organizations and notification prefs). 
- can I just persist using localstorage?
- Cloud, compose.com / mongolab ?

I’m ruiling out SQL options because they are less flexible to work with and high load or whatever isn’t a priority right now. 

Difference between function as a service and platform as a service is platform is always up function runs on demand. 

https://webtask.io/

￼
> AWS has their own API gateway. Tooling for API gateways is immature so not “for the faint hearted”
> debugging and monitoring are tricky in serverless



Task 2
Create an artifact describing the architecture of the server-side of the examination application. The following requirements must be met.
* The documentation for your web application must be stored on the GitHub wiki associated with your private examination repository.
* The documentation must contain a picture describing the server-side subsystem.
* Describe (data flow diagram?) how the data is processed.
* If there is a need for persistent data on the server-side it should be described.

Client sends: Preferences from LS, own details. 
Server to client: 
Should i compare the difference between whats in localStorage and on the server? 

Serverless
https://firebase.google.com/
https://parseplatform.github.io/

https://aws.amazon.com/cognito/
https://auth0.com/


Seminar 3

Task 1
Answer the following questions:
Questions below are in the context of a web client.
* What are the pros and cons of using a client-side framework in your course assignment stack?
* What can Service Workers do for your application in the course assignment.
Task 2
Create an artifact describing the architecture of the client-side of the examination application. The following requirements must be met.
* The documentation for your web application must be stored on the GitHub wiki associated with your private examination repository.
* The documentation must contain a picture describing the client-side subsystem.
* Describe (data flow diagram?) how the data is processed.
* If there is a need for persistent data on the client-side it should be described.



Notifiations: App passes a subscription object back to app server. 

Client:
Jquery, ServiceWorker, BootStrap, passport/auth0 lock, vanilla js.

Server: 
WebHook, ServiceWorker, mongoLab, auth0,
Implement a Service Worker. 


	
For front end components I will use this pattern:

https://addyosmani.com/largescalejavascript/assets/img/chart1a.gif

