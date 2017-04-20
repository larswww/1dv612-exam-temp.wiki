1dv612 - Seminar  Tasks

Seminar 1

For API: LoopBack, Feathers.js, Sails.js API, 

Task 1
Answer the following questions:
* What is a web application?
    * Networked applications that are platform independent 
* What does web application architecture mean?
    * What does a web application architecture include?

Software architecture designed for use with websites and web applications. Includes what other software architectures does but with addition of interoperability between apps over the internet. (HTTP, WS etc)
￼

globally linked, decentralized, and uniform intermediary processing of application state via self-describing messages.

* How have architectures for web applications developed over time?

Previously it was difficult to do event driven WOA as it would’ve required long polling or similar, but with Ajax and WebSockets that’s a change. 


* What architectural (anti) design patterns are there for web applications?

Big Ball of Mud, Throwaway code, piecemeal growth, keep it working, shearing layers, sweeping it under the rug, reconstruction

    * Which is considered the most common architectural design pattern?
        * The layered architecture pattern. (Often presentation, business, persistence and database) (So persistence is fx SQL/noSQL and db = MySql or Mongo etc?)
    * What does big ball of mud (BBoM) mean?
        * When you just start coding without and architecture in mind, perhaps simply separating your code into modules, but no thought in terms of how they connect, their roles or responsibilities between them. You write “temporary” code to test out concepts, that you fully intend to rewrite cleanly later, which often ends up persisting and sometimes make it out to relelase. 
Task 2
Create an artifact describing the architecture of the examination application. The following requirements must be met.
* The documentation for your web application must be stored on the GitHub wiki associated with your private examination repository.
* The documentation must contain a picture describing the overall system.
* The type of communication between subsystems must be documented.
* The behavior, interaction between subsystems and users must be documented.


https://addyosmani.com/largescalejavascript/

￼

https://docs.google.com/drawings/d/1eUBoEB8hsUOHA6Z7OMb47CNt0RvBPHe4_8J4QjSfI94/edit

Three Layer Architecture
- Presentation layer
- Application or business layer
- Data access layer

> Separation of concerns. Maintainability. Testability with unit tests. I guess because it’s easier to see which part of the system is failing? And you can isolate them? Break the program into sections.


Creational patterns = object creation. Encapsulating related concepts into objects. Abstract factory, builder, factory, prototype, singleton. 
Structural patterns = ease the design by identifying a simple way to realize relationships between entities. 
Behavioral pattern = Observer, communication between objects.

PAC Presentation Abstract Control, like MVC but combines view and control into Presentation.

http://tcorral.github.io/Design-Patterns-in-Javascript/

http://loredanacirstea.github.io/es6-design-patterns/


Layered Architecture
- Good starting point when you’re not sure.
- Data simply passing through the layers without any processing. Architecture sinkhole pattern.80/20 - 20 can pass through
- 


Client: 
Jquery - too much DOM selection, updating etc.
http://backbonejs.org/#examples - event focused, provides structure for organizing and updating different event modules, REST support (did REST matter for git API?) - designed to take data from an API. 
https://facebook.github.io/react - seems to be more about manipulating UI rather than handling events. The app is more about the user monitoring updates, i.e. dashboard-style. 
Angular.js - more about tempting and dynamic views for user interaction. 
http://emberjs.com/ - dynamic HBS templates seem handy, easy to fetch JSON with a route and have it automatically update the template. Seems more multi-page oriented than SPA however components might remedy that. 
Spine - copfescript, query dependency
Hapi.js - their tutorial contained nothing about events. 
Sails.js - Db agnostic, web socket integration, mvc architecture and 
https://flightjs.github.io/  - looks complicated but it’s event driven and backed by twitter.. so.
Meteor.js - the full-stack-ness seems overkill. 
http://scaleapp.org/ - latest commit was in June 2015… Can’t be the future if it hasn’t been maintained in 1.5 yrs.


Google Visualization API for charts, everhthing on remote hosts?


Persistance:
MongoDB
Redis

SQL
Postgre
SQLite
- MySQL feels overkill. I don’t want to involve the PHP my admin mess


Ember
+Good structure and easy to use the models, can easily imagine how one route would be the database, one the github api. 
+ “In many applications, models are loaded via an HTTP JSON API, although Ember is agnostic to the backend that you choose.”
 - URL focus, i envision this as more of a SPA, are URLs really necessary? 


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

By the way, here’s your case # : 1375566631. That serves as a proof that we spoke today regarding this concern.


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


	

