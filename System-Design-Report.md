# Short System Design Report

https://docs.google.com/a/student.lnu.se/drawings/d/1ia4Hkr5CytfpgMFl9vulkGhsk0tq3OzIQHhlSxIUCXo/edit?usp=sharing

Core functionality: Notifications

On login the interface is render with github info, notifications and chart information. All this is render in server side templates. The essential github info should be owned organisations and repos therein so user can select what to subscribe to, notifications are stored with date as they come in and rendered with new tag depending on last date of user login (logged each time a user is logged in) and chart is rendered server side. Potentially showing difference since last login depending on time budget and formatting of that info from github.

User selects an organization in the interface and clicks subscribe. This info is sent to server via websockets which in turn requests the github api to create a webhook for that organization. The webhook is stored in the db for retrival later on. Once the webhook is triggered the webhook comes into notification route which sends the ntoification to the client via websockets which then updates the DOM in real-time for the user. The DB is also checked for the users subscriptions and if the user is subscribed to web notifications then the notification is sent to google cloud messaging which triggers the service worker installed in the users browser which in turn renders the notification. 


## Cloud Services

### Mlab
Using mlab enables you to have separate databases for production and development without managing two installs and instances of mongodb. This enables me to just switch out the connection string in the .env and gives one system maintenance task less in production.

### GCM
Manages the queue of messages in between my server and the service workers receiving the messages.

### Github
Acts as the sole authentication method as well as provides API with app info

## Server

### Model

* Github API: should provide methods for fetching the users various github information, i.e. repo and organisation information etc. Will use Octonode library.
* DB: is responsible for storing notifications and keeping track of user subscriptions

## Controller

Basically the usage of routes and sockets is divided based on info that is needed before render (routes) and after render (sockets). So all the information about the user, his orgs, repos, notifications, subscriptions is fetched before render and done with server-side rendering (handlebars) via the routes. Once user has that rendering, notifications that come in since after the user is logged in is delivered with sockets and users sub/unsub actions is delivered in realtime with websockets. This gives best of both worlds: Convenience of rendering majority of stuff server side and not having to deal with any SPA/DOM manipulation annoyance and complexity, whilst still giving the user a mostly dynamic and real-time experience for the more important parts: Being able to quickly manage subscription settings and see new info coming in (which the user should be able to see in dashboard in case notifications aren't activated). 

## Client

* Core: is meant to reduce coupling to external dependenices, by providing only certain DOM access to the sandbox and managing the sockets
* Sandbox: A place to collect methods that all clients use, and as a facade to enable giving each module only the functionality it needs (to reduce coupling) 
* Modules
    1. A module that lets users select hens organizations and repos and then select what to subscribe to and unsubscribe to. This module would need socket access to update the server as user changes hens subscriptions.
    2. Notifications: needs to add render new notifications as these come in (sockets)
    3. Chart: draw a chart of commits/pushes or something like that. 
(probably a few more generic modules such as login etc but, in general).
    4. Subscribe: Activate a certain type of notifications, i.e. slack, web or whatever. I have chosen to implement web since i want to learn service workers and this seems to be the most platform universal/notification type most users can recieve but making this a module should enable me to just add another module to enable slack or iOS etc. 


Alternative designs

### Store Github Data
Keep all the data about orgs and repo in my own database so i can control the formatting and easily compare the difference/append new tags. If i store how many and which orgs/repos the user has i can easily compare that. Also on login i cna just render the view with one object from my database rather than making the user wait for the requests to github. 
* I realized this is an extremely clunky way of fulfilling the "whats new since last visit" requirement and involves lots of duplication of data already stored and retrievable on github. Also it would all need to be updated anyway before a user is logged in, removing any speed benefit from this. All github info can therefore stay on github, more or less. 

### SPA
Simply login the user via github then request all data from github in its own function call and have github emit on a socket for each data piece. This would give the user a faster first load. So the only thing rendered server side is username and email when doing auth against github. 
* A fast first render is fairly pointless in this case, it's nice but perhaps not worth the massive amounts of extra effort required to make this is a SPA. To really use the app, all repos and organisations should be available anyway. Rendering things via server-side templates instead of updating the DOM in realtime as objects come in via websockets is way way less efforts and it feels less error prone and isn't so much subject to browser differences or dependencies on client side libraries or large amounts of DOM manipulation code. 

### Auth0
Use auth0 to handle the github authentication to make the implementation easier and less error prone (since presumably since auth0 specialises in this and already support github, their implementation of this will be more robust than what i come up with) since this is central to app functionality. This saves me needing to store user credentials in my own database which eases security concerns (given that this app handles users github accounts..).
* This design idea was based on a lack of understanding of the concepts/differences between authentication and authorization as well as the oauth protocol. Also, auth0's documentation doesn't immediately make it clear that the tokens you get from auth0 can't really be immediately used towards providers API's. I attempted implementation of auth0 which involved client and server side code, got the auth working and had my login against github done, but setting hooks and making api calls with the token all got rejected. There was a whole other custom process required to make that work, which i did. Then came the problem of keeping the user logged in and authorized with web sockets and suddenly it got extremely complicated to involve auth0, because using all these things with an external service did not seem well documented. Asking myself what the point was, i guess the only real reason i had was to "use more cloud services to make the app less monolithic" - but actually, this just adds a cloud service dependency.. why oh why not just use only github and github directly?? Since i'll be using github anyway?

### Server-side rendering
I initially wanted to avoid rendering the UI on the client and preferred the usual approach we've learned of using server side templates and rendering. This is an approach I know well and it feels easier and more predictable to work with than when you're dealing with adding and removing DOM elements with javascript.
However, I realized later on that this would really couple the view to the server and you end up with code that isn't very re-usable. I will now forever need to use this server side rendering and can't just have the backend work with a different view. As a programmer, building the view is likely going to be my biggest weakness, meaning, in any application i build it's likely going to be one of the first things i would want to fix or change. So why design that to be difficult from the beginning? 

Part of the reason for not choosing to use a client side framework was that the requirements of the application itself in this assignment felt daunting. So in this scenario where I am avoiding the upfront time investment required for learning these frameworks, it felt wrong to really tie the front-end into a decision made on that basis.
