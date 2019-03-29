In this script, we need action from the app side that determines which case must be used to compute a certain task. We store that in a choice variable. We use a switch case statement to determine which task must be done based on the different types of actions that we can get. We have several cases, namely;

* LOG_IN - this is used to login into the app. We use the member_username variables to store the SRC member username then call the function memberExists(username) to verify if the member username and password match before being logged in.

* UPDATE_PASS - This is used to update the password of an SRC member using the member_username and the verified old password, if this is not the case, it will fail. We use the $stmt as a variable that stores a query which will be executed later on. This also helps us to avoid SQL injection. We also have $args which stores an array of values that will be used in by the query upon execution. 

* POST_ACTIVITY - We use this case to post an activity of a certain SRC member. we use member_username, activity_title (To give the heading of what the posted activity is all about), activity_desc (which is a description or the entire content of the activity), activity_date and activity_time (For the purpose of sorting and knowing activity came first). These are then inserted as a row in the ACTIVITY_TABLE on our database using methods described in previous cases.

* READ_ALL_ACTIVITIES - We want to get all the activities that were ever posted, with the number of likes and dislikes and comments for each individual comment.

*UPDATE_ACTIVITY

*POST_POLL