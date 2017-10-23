# _**Model**_

##  Login/Admin  
Description: The page the user/admin sees when clicking the login button
  * user name: String
  * user password: String
    *   Admin login will use built-in Django admin page
  * HTML/CSS
Since Django comes with a built-in resource for Web applications, and we will use Django to build the login page.
  1. Login page
  2. Logout page
  3. Sign up Page
  4. Password reset page : the template will set a password reset email to the user, provided with the text of HTML of the resetting link.

After we installed and configured all the built in default resources in Django, and configured the URL routes. Then create a sample login template; I am gonna use Python for the topic. Furthermore, We can discuss to customizing the login page with our client. Therefore, Login page is gonna be done with Django in Python, with some HTML template associate.     
 

## Search Bar 
Description: The main focus and central functionality of the web app
  * input data: String
     * input data uses Google Standard
  * Advanced search features: radio boxes from expandable menu
     * Radio boxes to include:
       * Geolocation
       * Date/time filtering
       * Source filtering
   * Pulls from social media APIs
   * Links to the user currently logged in, and Graph and Sentiment Analysis model
   * Javascript

## Line Graph
Description: A line graph depicting the sentiment analysis of the search results
  * Body
    * Utilization of jCanvas on the page to graph datasets retrieved from the APIs
    * Links to user logged in, Search bar results
  * Json Django widget

## Word Cloud
Description: A cloud of words displaying usage of specific words based on their relative size
  * results: String
  * Links to Sentiment Analysis
  * Json/Django widget available?

## Sentiment Analysis
Description: Analysis of the results pulled from the various social media APIs and run through Google Analytics

  * Display
  * Pulls from Google analytics
  * Links to Search Bar and User

Google Cloud Nature Language API has sentiment analysis, entity recognition, entity sentiment analysis and text annotations. We are gonna use the google technology for sentiment analysis.   

A sentiment analysis is used to analyze a text string and classify it with the provide input string. Such as, you could analyze a input string post to determine whether it is positive or negative or sad, mad. Google has a Natural Language API application using Python code. In order to create a sentiment analysis, we need to complete blow requests:

 1. Collect Data  : which is tweet entries
 2. Classify Data : labeling the data, assign labels to example tweet,such as, "sad","mad","excited","Boring",etc...
 3. Re-organize Data : we can able to use the Google Prediction API takes Classified data and format them as comma
separated CVS files. 
 4. Upload Data to  google cloud Storage : update our organized CVS file to google cloud Storage
 5. Use google prediction API to make analysis of that data. 


# _**Views**_

* Home Page HTML Design View (Header/Template View)
* Sentiment Analysis View
* Line Graph View
* Word Cloud View
* FAQ View
* Login Page View
* Reset Password View
* Search Bar View
  * Advanced Search Menu View
* Contact Us View
* About Us View


# _**URL Space**_

* .../welcomepage
* .../FAQ
* .../login
* .../admin
* .../aboutus
* .../contactus
* .../:username/home
* .../:username/results
* .../:username/FAQ
* .../:username/aboutus
* .../:username/contactus