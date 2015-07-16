Objective:

     This app will allow Instagram users to optimize the number of "likes" they receive on a post. Based on a users previous posts, he/she will be shown at what times of the day it is optimal to post, which day of the week, which month, etc in order to receive the largest amount of "likes". 

Audience:

     Any social media (Instagram) user, especially those interested in their own social media platforms. Expected to be used mostly by those in a younger age range. 

Experience:

     If user if using app for the first time, they will be asked to login with their Instagram account. Once user has logged in or if user has already logged in, main menu will be displayed displaying the information about their account (best time of day to post depending on # of likes, best day of week, best month, etc). Users will also be able to access additional information about their posts (2nd/3rd best time of day to post, etc)

Technical:

     External Services:

          Using Instagram API. Also Realm, Alamofire, and SwiftyJSON.

     Screens:

          Begins with Login (unless user is already logged in). Main Menu with three tabs for best time, best day, and best month.

     Views/View Controllers/Classes:

          Login (WebView)
          Main Menu 
          Time of Day Tab
          Day of Week Tab
          Month Tab
          User Class (User has ID, AccessToken, Posts)
          Post Class (Post has ID, number of Likes, Created Time, etc)
          Time/Day/Month Class (holds label and average # of likes)

     Data Models:

MVP Milestones:

     Week 3:

          - begin access of basic data and save in variables
               - user's posts (media IDs)
               - information of posts (creation times, likes, etc)
          - begin layout

     Week 4:

          - Realm (Login/Logout)
          - finish access of basic data and save in variables
          - finish basic algorithm
          - continue layout/displaying information

     Week 5:

          - make algorithm more advanced
          - continue layout/displaying information
          - begin settings page

     Week 6:

          - error handling (notify if # of posts is low)
          - finish layout/displaying information
          - work on graphics (color scheme, icons, etc)

     Week 7:

          - publishing

     Week 8:

          - publishing