Welcome to the ParsleyChat wiki!

[Todo](todo)

## Lucid App
https://lucid.app/lucidchart/2d9b35ad-b21b-415d-996f-27a8d639f9b6/edit?invitationId=inv_6ba8c79d-e163-44ce-8dff-5eb2f1b30f18

## Some things to look into

### Architecture Decisions
From what i can tell, it seems like a good approach would be to treat all 'chats' as 'rooms' whether the room is only 2 users or a group of 3 or more users because then we don't have to create a separate service for direct messages and group chats. Also, when it comes to implementing the ai agent (after the mvp phase) are we going to treat it as an individual agent for the room, or will the agent be interacting with users individually in the room; by this I mean, will multiple people be able to send messages to the agent and the agent have the context of all messages being sent to it via the room id, or will the context of the agent be limited to the interactions with a specific user id? is there benefits and drawbacks of each?

#### Some articles I found on system design choices for chat applications:
* [System Design: Chat Application](https://medium.com/@m.romaniiuk/system-design-chat-application-1d6fbf21b372)
* [Design a Chat System](https://bytebytego.com/courses/system-design-interview/design-a-chat-system)
* [Designing a Real Time Chat App](https://codefarm0.medium.com/designing-a-real-time-chat-app-whatsapp-slack-bf17912356d7)
* [How Discord Handles Millions of Messages in Real Time](https://medium.com/@pikachuzombie2/how-discord-handles-millions-of-messages-in-real-time-and-doesnt-crash-2-2579820959e0)

#### Video Content
* [Spring boot & WebSockets: Build a Real-Time Chat App From Scratch](https://www.youtube.com/watch?v=TywlS9iAZCM)
* [WebSocket Tutorial with Spring Boot | Build One On One Chat Application](https://www.youtube.com/watch?v=7T-HnTE6v64)

#### Articles on using WebSockets:
* [A Complete Guide to Using StompJS and SockJS in React](https://medium.com/front-end-world/a-complete-guide-to-using-stomp-js-and-sockjs-in-react-react-native-typescript-0d8bade60b48)
* [Building a Real-time Messaging App with Spring Boot & WebSockets part 1](https://medium.com/@samuelgbenga972/building-a-real-time-messaging-app-with-spring-boot-websocket-stompjs-and-react-part-i-7f91813073e3)
* [Building a Real-time Messaging App with Spring Boot & WebSockets part 2](https://medium.com/@samuelgbenga972/building-a-real-time-messaging-app-with-spring-boot-websocket-stompjs-and-react-part-ii-67ac5979c252)

#### Spring documentation
* Really recomand read through this - [Spring WVC WebSockets](https://docs.spring.io/spring-framework/reference/web/websocket.html)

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


