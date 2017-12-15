# Name: Swipe-N-Dine

![picture](https://upload.wikimedia.org/wikipedia/commons/2/2e/Fast_food_meal.jpg)


## Team Hungry Hungry Programmers:  
**Joakim Johansen, Project Manager** 
* Email: jjohansen@csumb.edu  
* Github: https://github.com/jjohansen123  
* Slack: @jjohansen 

**Coleman Johnston, QA Manager**
* Email: cjohnston@csumb.edu  
* Github: https://github.com/ColemanJohnston  
* Slack: @coleman  

**David Jia, System Engineer**
* Email: djia@csumb.edu  
* Github: https://github.com/David-Jia  
* Slack: @djia   

**Morgan Johnson, Software Architect**
* Email: mojohnson@csumb.edu
* Github: 
* Slack: @mojohnsen

## Deliverables: 
We aim to build an Android application that assists users in finding a restaurant to eat at by providing an interface similar to tinder. The app will show the user pictures of food then supply matches based on the dishes that the user approved of. Essentially we hope to provide a tinder for that matches people with restaurants instead of other people.

## Motivation: 
It can be exceptionally difficult to decide on a place to eat especially if one does not have a specific craving at the time, and Yelp only provides filters so it cannot choose a restaurant for you. 

## Approach and technologies: 
We will be building an Android app with node.js serving data from a Heroku hosted web server, and MongoDB handling the database.  
* Android SDK:<br>
For building the Android application.
* Java:<br>
For use with the Android SDK to program the logic of the on the client.
* Yelp Fusion:<br>
to Help us get restaurant and menu data.
* Firebase Authorization:<br>
For handling OAuth with facebook and database.
* Facebook API:<br>
For login and contacts.
* CircleCI:<br>
We used CircleCI for smoke testing to ensure that the master build was working. You can find our project here: [CircleCI](https://circleci.com/gh/jjohansen123/Swipe-N-Dine)



## Dependencies and Risks: 
We have not used the Yelp Fusion API nor have we used the Zomato API before. There might be trouble in using them for the first time. 

## Problems 
Zomato API - had to have company. 

We also had some problems with unit testing, since we wrote the code before we tested. A lot of our code is built in big chunks instead of small functions and therefore harder to unit test. A lot of our code is using API calls and updating UI, making it more difficult to unit test.
 
We did run into problems regarding Zomato API with signing up. So we decided to only use Yelp Fusion. We also had some problems with CircleCI, where the API-keys that was hidden and couldn't be accessed even when implemented in the Environment. 

We were going to implement a group function where you could go together with your friends and find a restaurant based on what the group chose. Since we lost a group member and didn't get any messages before it was late, we didn't have the time to do it. 

## Milestones

### Milestone 1:   
We should be able to allow users to login to the app through Facebook and most of the UI should be completed.

### Milestone 2:   
The user should be able to swipe left and right on restaurants at this point. The list of restaurant that shows after swiping left on the initial loading icon. Swipe right to save to favorites and left move to next restaurant. The Google Maps Direction API can be used through Yelp's own app. The user should also be able to add friends as well.

### Milestone 3:   
The user and their friends should be able to get a list of restaurants based on all their choices. The user's favorites page should be completed and the user should be able to choose a previously visited restaurant from there.
