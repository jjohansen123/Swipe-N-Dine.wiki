# Name: Swipe-N-Dine

![picture](https://upload.wikimedia.org/wikipedia/commons/2/2e/Fast_food_meal.jpg)

## Team:  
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

**Morgan Johnsen, Software Architect**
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
* Zomato API:<br>
Also helping us get restaurant and menu data.
* Firebase Authorization:<br>
For handling OAuth with facebook and google.
* Google API:<br>
For login and contacts.
* Facebook API:<br>
For login and contacts.
* Heroku:<br>
Used for hosting the backend of the app.
* Circleci:<br>
Used for continuous integration and testing.
* MongoDB:<br>
Database used to store data on the server side.
  

![system_overview](http://i1067.photobucket.com/albums/u437/Cryce/System_Overview_zpsslhs4bnd.jpg)


## Dependencies and Risks: 
We have not used the Yelp Fusion API nor have we used the Zomato API before. There might be trouble in using them for the first time. Our app also relies on Heroku so we have to make sure that there's no problems there.

## Milestones

### Milestone 1:   
We should be able to allow users to login to the app through Facebook and they should be able to receive initial images of food.

### Milestone 2:   
The user should be able to swipe left and right on restaurants at this point. The list of restaurant that shows after selecting an initial image should appear based on their distance and image choice. The Google Maps Direction API should be done as well. The user should be able to filter their results and create a group of friends too.

### Milestone 3:   
The user and their friends should be able to get a list of restaurants based on all their choices. The user history should be completed and the user should be able to choose a previously visited restaurant from there.
