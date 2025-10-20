Welcome to the ParsleyChat wiki!

[Todo](todo)

## Some things to look into

***
From what i can tell, it seems like a good approach would be to treat all 'chats' as 'rooms' whether the room is only 2 users or a group of 3 or more users because then we don't have to create a separate service for direct messages and group chats. Also, when it comes to implementing the ai agent (after the mvp phase) are we going to treat it as an individual agent for the room, or will the agent be interacting with users individually in the room; by this I mean, will multiple people be able to send messages to the agent and the agent have the context of all messages being sent to it via the room id, or will the context of the agent be limited to the interactions with a specific user id? is there benefits and drawbacks of each? 

***
### Tech Stack
* Spring Boot (Back-end) - everyone is okay with this I imagine.
* React (Front-end) - again I imagine everyone is fine with this based on our conversation.
* JS/TS - Is everyone okay with using Typescript? We never really discussed it properly...
* Tailwind - Same as above... is everyone okay with Tailwind? is there big benefits over using standard CSS? will it mean that we don't have to use CSS modules?


***

### Database Options
* PostgreSQL - seems like the best solution to get started with because until you have loads of concurrent users the drawbacks of NOSQL outway the benefits.
* Apache Cassandra - this is what Discord and Instagram chat uses, but from what I can tell from some quick research is probably not the best option to begin with because SQL will be simpler.

***

### Database Migration Options
* Flyway - Karla already did research on this so it probably makes more sense to use because she can set it up and give us a quick rundown of how it works.
* Liquibase - don't really know much about it but it is an alternative option.

***
### Pipeline
I think it makes the most sense to use GitHub actions seeing as it's integrated and simple to use. But I think it makes sense to try to figure out the deployment strategy fairly early on in development, because we won't be able to fully test the messaging service until at least a test version of the app is deployed.

***
We don't need to think about it to begin with, but a message queue will allow for scalability so we can look into what options we want to go with a bit further into the project.


