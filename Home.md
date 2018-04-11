### Description of architecture: Seminar 1

Overall system picture:
https://docs.google.com/drawings/d/1KkxLZduNFX8cpsLWnsupiWI7yCpUCA-pjl7P0F_3sjw/edit?usp=sharing
![](https://github.com/larswww/1dv612-exam-temp/blob/master/wikiPics/3.png)

The client side will be organized into modules. These gain access to the DOM/Server via the Sandbox that lets me define which parts of DOM or Server each module has access to. The modules communicate via an observer messaging pattern. The client communicates with the server via websockets. 
* an authorized client clicks subscribe and the desired org to subscribe to is sent to the server via websockets which then handles setting up the subscription.
* the service worker module will handle the notifications.
* I'm using an implementation of this pattern: https://addyosmani.com/largescalejavascript/assets/img/chart1a.gif using the guide here: https://code.tutsplus.com/tutorials/writing-modular-javascript--net-14746


For the server side it's using an MVC architecture where the controllers are the Routes (For hooks, API callbacks etc) and websockets (for communicating with the client). 
* Github api will be handled by an NPM package for communicating with the API. It gets the API key from the auth0 callback and then starts feeding data to the client via websockets.
* The routes listens to the webhook URLS and queries the DB for relevant user etc, checks for a subscription and passes the payload onto the notifications handler (web-push node package) to push the subscription.

## Seminar tasks and sub components


### Client-Side: Seminar 2
![](https://github.com/larswww/1dv612-exam-temp/blob/master/wikiPics/4.png)
https://docs.google.com/drawings/d/1eUBoEB8hsUOHA6Z7OMb47CNt0RvBPHe4_8J4QjSfI94/edit

I largely decided on the front-end pattern on the basis that I wanted to start organizing all the various front-end components I've designed into modules. I felt that quite a few of the steps in this project would be stuff that I can re use in other projects. I will implement the full pattern described in: https://addyosmani.com/largescalejavascript/

The observer/messaging pattern described within will definitely be needed to handle incoming github data and user actions like subscribing etc. 

### Client-side Frameworks Considered: 

* Jquery - Feels like a massive library that I'll mostly end up using for  DOM selection & updating. Easy, but probably overkill.

* BackboneJS: http://backbonejs.org/#examples - event focused, provides structure for organizing and updating different event modules, REST support (did REST matter for git API?) - designed to take data from an API. 

* https://facebook.github.io/react - seems to be more about manipulating UI rather than handling events. The app is more about the user monitoring updates, i.e. dashboard-style which suggest some natural fit with the project. Having attemtped the initial tutorial and documentation, it seems like learning curve may be a major risk here.

* Angular.js - more about tempting and dynamic views for user interaction. 

* http://emberjs.com/ - dynamic HBS templates seem handy, easy to fetch JSON with a route and have it automatically update the template. Seems more multi-page oriented than SPA however components might remedy that. The key concept of ember routing doesn't seem highly relevant for this project as it's not likely to have a lot of pages. 

* Spine - copfescript, Jquery dependency

* Hapi.js - their tutorial contained nothing about events. 

* Sails.js - Db agnostic, web socket integration, mvc architecture which all seems quite appealing. The officially recommended course is paid however.. https://courses.platzi.com/courses/develop-apps-sails-js/

* https://flightjs.github.io/  - looks complicated but it’s event driven and backed by twitter.. so.

* Meteor.js - the full-stack-ness seems overkill. 

* http://scaleapp.org/ - latest commit was in June 2015… Can’t be the future if it hasn’t been maintained in 1.5 yrs.

* Bootstrap - CSS framework with optional JS for basic UI functions which I'm familiar with previously. 

In the end I decided to do startup tutorials for React, Sails, Flight and Ember based on their descriptions and potential fit with my project, but also since these are big popular names and therefore likely to be up to date. 

I found Ember to be quite easy to use and documentation good. But the concept of Ember makes it less of a natural fit for this project as I envision more of a SPA than a multi multi page site. 

With React I found the basics concepts very difficult to grasp. I had difficulties understanding the get started tutorial even, and I wrote it off based on my time budget with this project.

Looking at Flight I didn't find sufficiently in-depth getting started documentation. 

For UI/CSS I simply chose Bootstrap. I know how to use it, it gives me cross browser and ready to use components. I picked a theme which suited the type of UI i needed. There might be others, but I'm not a designer nor do I want to be. It's (probably) the most well known and popular CSS framework. 
- For charts I'll either use the chart components bundled with the theme or google visualization API. 



### Server-Side: Seminar 3
![](https://github.com/larswww/1dv612-exam-temp/blob/master/wikiPics/5.png)
https://docs.google.com/drawings/d/1DRjY_Uolx4IQJnvP4KBksLeyQHiyjv3-7jNbPKSCEnM/edit

Whilst there are more programming language choices on the server side, I still elect to stick with JavaScript. The structure of a proper OO language would be nice, however working in C# or PHP does not feel like a viable option: * Majority of tutorials for general web apps are for JS and Node
* The availability of packages for PHP and C# is limited.
* I'm not very familiar with deployment of either.

Learning Python for this assignment feels like too much of a time risk. This quickly narrows my possible choice towards the direction of Node and Express. For deploying node I could go with either AWS or Digitalocean. In my experience with AWS, it's very "enterprise" and extremely powerful. This gives you lots of stuff to consider and work with, even if you're just deploying a simple wordpress app. I ruled it out based on overkill and wanting to avoid configuration. Setting up Node might be as simple as finding a good Node image in AWS market place, but there would be more specifics to learn which each of those installs as compared to a digitalocean droplet. DO also has exceptional tutorials, for many things. The AWS documentation is very extensive, but dense. 

For persistance I wanted a document DB since I'm going to be working with API JSON responses etc. Not having to fit that into tables etc will save me a lot of time and help me work in a more agile way, so SQL is ruled out.
- I'm not going to allocate time to learning a new DB so mongoDB is really the only real choice here. 
- I could use mongoDB's own cloud or mLab. I chose mLab because I already have accounts and scrips for that I can just drop in. 

For authentication and authorization I have chosen auth0 as a cloud provider. Their documentation seem quite good and it's a very popular option. It gives me the connection to github, but also handling of user data, saving me that security risk. I chose auth0 because they support Passport, which is arguably the most popular auth option for node. 

In comparing github API packages i chose octonode as it had the most acitivty in repo, stars and followers. It also had a very clear readme. 
