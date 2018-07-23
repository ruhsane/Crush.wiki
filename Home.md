# Crush
Allows users to enter their crush's number and the app will automatically send an anonymous text to their crush saying someone liked you on this app, if you want to know if she/he is the one you are thinking of right now, download the app and enter her/his number. When their crush's entered number matches the user's number that sent out the text message, they will become a couple on the app. If the numbers do not match, user B would not know who sent the message.

## Audience
Anyone who has a crush and want to know if the other one feels the same way.

## Experience
A user opens the app and enters their crush's number. They will get a notification if their crush entered their number as well, and will become a couple on the app. 

# Technical
## 'number' firebase model
'user's number: integer'
'crush's number: integer'

[What data are we dealing with? What classes will we create for that data?]

## Views
EnterTableViewCell subclass of UITableViewCell to display a box to enter the user's crush's number 
RusultTableViewCell subclass of UITableViewCell to display the result (whether matched or waiting for the response) ​


 ​
## Controllers
NumberTextField subclass of UITextViewCell to display a box to enter the user's number
NumberTextField subclass of UITextViewCell to display a box to enter the user's crush's number
RusultTableViewController to display the result (whether matched or waiting for the response) ​
​
## Other
[Any other frameworks / things we will need? Helpers? Services?]
twillio API for sending text messages.
​
# Weekly Milestone
## Week 4 - Usable Build
[List of tasks needed to be complete before you can start user testing]
- Set up Storyboard
- implementing twillio API (be able to send the text message to the entered number)
- figure out how to match their accounts
​
## Week 5 - Finish Features
[List of tasks to complete the implementation of features]
- finish building of the "matched" part
- storyboard for matched couple's page
 -matched date
 -daily tasks for couple etc
​
## Week 6 - Polish
[List of tasks needed to polish and ship to the app store]
-Finalize layout and design 
-Push to App store
-App Description