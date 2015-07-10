Objective:

     This app will allow Instagram users to optimize the number of "likes" they receive on a post. Based on a users previous posts, he/she will be shown at what times of the day it is optimal to post, which day of the week, what filters to use, etc in order to receive the largest amount of "likes". 

Audience:

     Any social media (Instagram) user, especially those interested in their own social media platforms. Expected to be used mostly by those in a younger age range. 

Experience:

     If user if using app for the first time, they will be asked to login with their Instagram account. Once user has logged in or if user has already logged in, main menu will be displayed displaying the information about their account (best time of day to post depending on # of likes, best day of week, best filters, etc). Users will also be able to access additional information about their posts (2nd/3rd best time of day to post, etc)

Technical:

     External Services:

          Using Instagram API. Also Realm, Alamofire, and SwiftyJSON.

     Screens:

          Begins with Login (unless user is already logged in). Main Menu with information about Optimization.

     Views/View Controllers/Classes:

          Login (WebView)
          Main Menu 
          User Class (User has ID, AccessToken, Posts, Followers, Followings)
          Post Class (Post has Likes, Comments, Filter, Created Time, etc)
          Like Class (stores userID, username, full name (photo?))

     Data Models:

MVP Milestones:

     Week 3:

          - begin access of basic data and save in variables
               - user's posts (media IDs)
               - information of posts (likers, creation times, filter, etc)
               - Likers (to find out who is most likely to like your post, ranking)
          - begin basic algorithms of statistics (not including Optimization)
               - total likes/comments
               - average # of likes/comments
               - followers not following/followings not followers (allow search)
          - begin layout

     Week 4:

          - finish access of basic data and save in variables
          - begin algorithms with information
          - continue layout

     Week 5:

          - finish basic layout
          - finish algorithms
          - begin displaying information

     Week 6:

          - Realm
          - clean up Login
          - error handling
          - work on graphics (color scheme, icons, etc)

     Week 7:

          - publishing

     Week 8:

          - publishing