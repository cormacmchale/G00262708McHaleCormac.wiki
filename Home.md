# Welcome to the G00262708McHaleCormac wiki!
### This is a guide to the basic layout of the project.
### The idea for the app was basically like an info app for gaming, the first page added to the app.module.ts was the home page. It contains buttons and text that allow you to load the different pages that make the app, these are the news page.. which get the latest news stories from the Ign(Gaming Journalistic Website) news API and display the titles and images, a Message Board Page where you can post messages and then through storage and data persistence and binding they remain on the message board as long as you dont press the clear button to clear them, and finally a Youtube player as a native plugin... however I'm having problems getting this to work correctly.

***

## **Home Page**
![Home](https://github.com/cormacmchale/G00262708McHaleCormac/blob/master/G00262708/images/homePage.PNG)
### As you can see all of the buttons and images are centered.. the way I achieved this was by setting a Global Variable $position in the theme.scss to center and was able to reference this variable in all the other pages scss and set everything inside of the <ion-content> tags to text-align = $position. I feel its a nicer way to write the code and also gives the app a simplistic Structured view that's nice for user interaction, I've also set the colour of the button for the news page to red as I felt that it would be the main one the user would press upon opening the app everytime.

## **More Changes**
![background change](https://github.com/cormacmchale/G00262708McHaleCormac/blob/master/G00262708/images/backroundChange.PNG)
![more change](https://github.com/cormacmchale/G00262708McHaleCormac/blob/master/G00262708/images/showChange.PNG)
### Added these changes to the global scss to make for a more consistent theme with the app, unfortunately I'm a woeful graphic designer and it just looks slightly bad.. hopefully this at least demonstrates my understanding of these design features at the very least...

## **More improvements to UI, added padding and nicer imagery**
![more improvements](https://github.com/cormacmchale/G00262708McHaleCormac/blob/master/G00262708/images/moreUI.PNG)
***

## **News Page**
![News](https://github.com/cormacmchale/G00262708McHaleCormac/blob/master/G00262708/images/newsPage.PNG)
### This was done the way we were showed in the labs... just gets the json data from the ign news api and displays it in a nice formatted manner.

***

## **Message Board Page**
![Message Board](https://github.com/cormacmchale/G00262708McHaleCormac/blob/master/G00262708/images/messageBoardPage.PNG)
### This was my own idea using the information from the labs on storing data. The idea is that you take whatever the user types into the message box and store that as a string in storage when the add button is clicked. Then the next time the user tries to add a message appends it to the string variable but with a "\n" in between. Then by setting white-Space:preline in the scss everytime the compiler encounters the new line character it prints it as you would expect it to appear after that then I used some simple scss properties for the text to make it look nicer and give it more of a message board feel.

***

## **Youtube Page**
![Youtube Player](https://github.com/cormacmchale/G00262708McHaleCormac/blob/master/G00262708/images/youtubePage.PNG)
### The idea here was that I would include the a Youtube player for gaming videos in keeping with the theme of the app, simple right? few lines of code they said.... be grand they said..., well I haven't been able to get it to work, maybe I'm hopeless at programming? who knows..? I theorize that possible the native plugin is trying to open the video in the actual Youtube app that a browser can't access. I don't actually know though, that's basically guess work. Here's a screen shot of the error... upon inspection you can see that the native plugin has been installed into the app... if you're reading this and you know the answer please contact me on 0876542301 cheers :)
![issues](https://github.com/cormacmchale/G00262708McHaleCormac/blob/master/G00262708/images/issues.PNG)

