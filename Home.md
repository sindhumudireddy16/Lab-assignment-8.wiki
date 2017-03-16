**Objective**

The main aim of this tutorial is to develop a ionic application using Firebase. Firebase helps to develop high-quality apps, grow user base. Each feature works independently, and they work even better together. YSlow Analyzer is used to analyze web pages and to improve performance based on a set of rules.


**Softwares/Tools Used**

Brackets,Ionic,Angular JS,YSLOW,Firebase

Plugins Used - GeoLocation ($cordovaGeolocation), InAppBrowser ($cordovaInAppBrowser), Facebook ($cordovaFacebook)

**About the Application**

This is food app where the login and registration of user is handled using Firebase and all the validations are also handled. Once the user logs in, in the home page the food items list is displayed and the items can be selected. The selected items are added into cart from where the user can checkout the items. The purchase can be done using Netbanking/Credit/Debit. Also in settings page the user can change mobile number, password, email, address etc. The updated details are stored in Firebase, so once again if the user logs in the updated details will be reflected. If the user selects address Geolocation plugin is used to show the exact location on Google maps.

The below is the login page, where email id and password is mandatory. If both the details are entered then the details are checked in Firebase and allows the users to login.

![](https://github.com/sindhumudireddy16/Lab-assignment-8/blob/master/Documentation/lab%208/1.PNG)

The below is the registration page from where new users are logged in with Name,Email,Password and Mobile. The newly registered details are stored in **Firebase** if all the mandatory details are entered.


![](https://github.com/sindhumudireddy16/Lab-assignment-8/blob/master/Documentation/lab%208/2.PNG)


![](https://github.com/sindhumudireddy16/Lab-assignment-8/blob/master/Documentation/lab%208/firebase.PNG)


Once the user successfully logs in, the below menu page will be displayed on home page. All the food items and its respective prices are stored in **Firebase**. When ever items manipulation is done in Firebase and when user logs in the updated prices and items will be displayed in menu. In the menu initially the cart will be '0' when user selects items the the count will be increased. In the below image the items selected is **'3'**. 


![](https://github.com/sindhumudireddy16/Lab-assignment-8/blob/master/Documentation/lab%208/Menu.png)
![](https://github.com/sindhumudireddy16/Lab-assignment-8/blob/master/Documentation/lab%208/addtoCart.png)


![](https://github.com/sindhumudireddy16/Lab-assignment-8/blob/master/Documentation/lab%208/myCartTotal.png)

![](https://github.com/sindhumudireddy16/Lab-assignment-8/blob/master/Documentation/lab%208/lab%208%205.PNG)

In the settings page once the user selects address and clicks on 'Get your exact Location', then in Google maps the exact Location of the entered address will be displayed as shown below (coradova-plugin-googlemaps). The user can also delete the Address that is selected in Settings page.

![](https://github.com/sindhumudireddy16/Lab-assignment-8/blob/master/Documentation/lab%208/lab8%203.PNG)

![](https://github.com/sindhumudireddy16/Lab-assignment-8/blob/master/Documentation/lab%208/Geolocation.png)



**Testing and Performance Check**

The webpages are tested in YSLOW. YSlow analyzes web pages and why they're slow based on Yahoo!'s rules for high performance web sites. The grades for individual rules are computed differently depending on the rule.

The below are the screen shots for the application.

![](https://github.com/sindhumudireddy16/Lab-assignment-8/blob/master/Documentation/lab%208/yslow%20(2).PNG)





