# Background and Overview

Allora is a collaborative and interactive application that allows logged in and linked users (friends) to create a trip by searching for a destination (by city), invite friends on their trip and create activities for the trip such as places to eat, things to do, places to stay, etc. and post them to the itinerary. Friends who are part of the trip can comment and upvote/downvote activities for the mutual itinerary so that everyone can work together to create the perfect itinerary. Logged in members of the trip can also add photos to a memory board to collect memories from their trip. 

Please check out Allora here! (https://git.heroku.com/allora-mern.git)

# Our Team

* La Vinia Parker - Team Lead, Backend 
* Ian Verger - Frontend
* Heather Park - Flex 

## Technologies, Libraries, APIs

- Ruby on rails, MongoDB, Express, Node.JS, JavaScript, Google Maps API, AWS Cloud Storage

## Functionality 

### User Auth 

ew users are able to input their email, username and password to sign-up for an account via a sign-up modal. 
Users who have already registered are able to login using their email and password via a login modal. 
The appropriate error(s) are rendered for any sign-up or login errors. 

### Trips 

A logged in user can create a trip and invite friends (who are also registered) to join the trip. The trip creator will provide details like trip title, trip description, trip destination(city) and trip dates. Upon creation of the trip, Google Maps will render the city. So that users can view the area an see what is in the area. 

### Activities

A logged in user who is a member of a trip can create and delete activities. 
Upon creation of the activity, the user can drag and drop the activity into the itinerary for other members of the trip to see. 

### Comments (Future feature)

Logged in members of the trip will be able to create, edit, and delete comments on the itinerary.  

### Votes (Future feature)

Logged in members of the trip will be able to upvote or downvote activities in order to help the group make decisions on their itinerary. 

### Friends (Future feature)

Logged in users can send friend requests. Logged in users can also accept and/or reject friend requests. Friends can also add each other to trips that they are members of. 

### Memory Board (future feature)

Once the trip has been created, friends will be able upload photos to a memory board to create a collage of photos (memories) with their friends. 


