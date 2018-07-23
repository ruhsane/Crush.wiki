# Crush
Helps users to know if their crush likes them back.

Allows users to enter their crush's number and the app will automatically send an anonymous text to their crush saying someone liked you on this app, if you want to know if she/he is the one you are thinking of right now, download the app and enter her/his number. When their crush's entered number matches the user's number that sent out the text message, they will become a couple on the app. If the numbers do not match, user B would not know who sent the message.

## Audience
Anyone who has a crush and want to know if the other one feels the same way.

## Experience
A user opens the app and enters their crush's number. They will get a notification if their crush entered their number as well, and will become a couple on the app. 

# Technical
## Models
* LOVE firebase model
** sender's number: integer
** receiver's number: integer


## Views
NumberTextField subclass of UITextViewCell to display a box to enter the user's number
NumberTextField subclass of UITextViewCell to display a box to enter the user's crush's number
RusultTableViewController to display the result (whether matched or waiting for the response) ​

 ​
## Controllers
EnterNumberTableViewControllers to display a box enter the user's crush's number 
RusultTableViewControllers to display the result (whether matched or waiting for the response) ​
NotMatchedTableViewControllers to show user B's entered number did not match the sender's number
ProfileViewControllers to login with phone number
CheckedViewControllers to display a screen if a user already entered a number to check who it is that sent the message and did not match. (so the user has to wait a week to enter another number)

​
## Other
twillio API for sending text messages.
​
# Weekly Milestone
## Week 4 - Usable Build
[List of tasks needed to be complete before you can start user testing]
- Set up Storyboard
- implementing twillio API (be able to send the text message to the entered number)
- figure out how to match their accounts
- finish building of the "matched" part

​
## Week 5 - Finish Features
* finish not-matched view controllers
* storyboard for matched couple's page
** matched date
** daily tasks for couple etc
​
## Week 6 - Polish
-Finalize layout and design 
-Push to App store
-App Description