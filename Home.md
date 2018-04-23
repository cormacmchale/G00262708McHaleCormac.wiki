# Welcome to the G00262708McHaleCormac wiki!
### This is a guide to the basic layout of the project.
### The idea for the app was basically like an info app for gaming, the first page added to the app.module.ts was the home page. It contains buttons and text that allow you to load the different pages that make the app, these are the news page.. which get the latest news stories from the Ign(Gaming Journalistic Website) news API and display the titles and images, a Message Board Page where you can post messages and then through storage and data persistence and binding they remain on the message board as long as you dont press the clear button to clear them, and finally a Youtube player as a native plugin... however I'm having problems getting this to work correctly.

## **Home Page**
![](https://github.com/cormacmchale/G00262708McHaleCormac/blob/master/G00262708/images/homePage.PNG)
### As you can see all of the buttons and images are centered.. the way I achieved this was by setting a Global Variable $position in the theme.scss to center and was able to reference this variable in all the other pages scss and set everything inside of the <ion-content> tags to text-align = $position. I feel its a nicer way to write the code and also gives the app a simplistic Structured view that's nice for user interaction, I've also set the colour of the button for the news page to red as I felt that it would be the main one the user would press upon opening the app everytime.

## **News Page**
