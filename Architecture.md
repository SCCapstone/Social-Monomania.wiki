# _**Model**_

##  Login/Admin  
Description: The page the user/admin sees when clicking the login button
  * user name: String
  * user password: String
    *   Admin login will use built-in Django admin page
  * HTML/CSS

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


# _**Views**_

* Home Page HTML Design View (Header/Template View)
* Sentiment Analysis View
* Line Graph View
* Word Cloud View
* FAQ View
* Login Page View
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