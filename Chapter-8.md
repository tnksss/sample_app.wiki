# Chapter 8 - Basic Login
## Section 8.1.1 - Sessions controller
1 - What is the difference between GET login_path and POST login_path?  
>  Get: Requires the page to create a new session  
Post: Send data for session validation and creation.  

2 - By piping the results of rails routes to grep, list all the routes associated with the Users resource. Do the same for Sessions. How many routes does each resource have?
> Users: 10    Sessions: 3

## Section 8.1.2 - Login form
1 - Submissions from the form defined in Listing 8.4 will be routed to the Session controller’s create action. How does Rails know to do this?
> Due the method and action defined on the form tag, rails know how to deal with the routes.

## Section 8.1.3 - Finding and authenticating a user  
1 - Using the Rails console, confirm each of the values in Table 8.2. Start with user = nil, and then use user = User.first. Hint: To coerce the result to a boolean value, use the bang-bang trick from Section 4.2.3, as in !!(user && user.authenticate(’foobar’)).  
> `>> user = nil`  
`=> nil`  
`>> !!(user)`  
`=> false`  
`>> user = User.first`  
  `User Load (0.2ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]`  
`=> #<User id: 1, name: "Rails Tutorial", email: "example@railstutorial.org", created_at: "2017-09-24 23:29:37", updated_at: "2017-09-24 23:29:37", password_digest: "a0/Ufg3UYvD/u19UVlfYqR.pNjrP5UvUYOWpxrrV7er2...">`  
`>> !!(user && user.authenticate('foobar'))`  
`=> false`  
`>> !!(user && user.authenticate('abc123'))`  
`=> true`  

## Section 8.1.5 A flash test
1 - Verify in your browser that the sequence from Section 8.1.4 works correctly, i.e., that the flash message disappears when you click on a second page. 
> It works, the flash message disappears when home link is clicked!

## Section 8.2.1 - The log_in method
1 - Log in with a valid user and inspect your browser’s cookies. What is the value of the session content? Hint: If you don’t know how to view your browser’s cookies, Google for it (Box 1.1). 
> `Zy9qODR2ZzkydTFtREZ6VCtrU1FkRGo5QkxnOWFtV1NSeEloMW51NHhIWEVpVHVVYS9IRDJ4VU5YNUUwOFkyK2dkU2N5bkhDMlhlQ0x2ckQ0S3lZMytyWlZZeGhobTcybjhnRFFpbDZ3Q0c4dm5BRWUxNWhQQlJpb2xQOUpnTzJFbitiUUZxWUlJU2hvR3lja0RVM2pvWnkrS0JaZ0NkcEppdWhvT3doNWFVPS0tc283eCtheFdBaTg4Mngvbm9zQ1oxZz09--92557580fc98de8ba8037d6657fa476522583bff`

2 - What is the value of the Expires attribute from the previous exercise? 
> Only for session.

## Section 8.2.2 - Current user
1 - Confirm at the console that User.find_by(id: ...) returns nil when the corresponding user doesn’t exist. 
> `>> User.find_by(id: 7)`  
  `User Load (0.3ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 7], ["LIMIT", 1]]`  
`=> nil`  

2 - In a Rails console, create a session hash with key :user_id. By following the steps in Listing 8.17, confirm that the ||= operator works as required. 
> `>> @current_user ||= User.find_by(id: session[:user_id])`  
  `User Load (0.6ms)  SELECT  "users".* FROM "users" WHERE "users"."id" IS NULL LIMIT ?  [["LIMIT", 1]]`  
`=> nil`  
`>> session[:user_id] = User.first.id`  
  `User Load (0.2ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]`  
`=> 1`  
`>> @current_user ||= User.find_by(id: session[:user_id])`  
  `User Load (0.2ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]`  
`=> #<User id: 1, name: "Rails Tutorial", email: "example@railstutorial.org", created_at: "2017-09-24 23:29:37", updated_at: "2017-09-24 23:29:37", password_digest: "a0/Ufg3UYvD/u19UVlfYqR.pNjrP5UvUYOWpxrrV7er2...">`  

## Section 8.2.3 - Changing the layout links
1 - Using the cookie inspector in your browser (Section 8.2.1.1), remove the session cookie and confirm that the layout links revert to the non-logged-in state. 
> After the cookie was removed, the user was no longer logged in.

2 - Log in again, confirming that the layout links change correctly. Then quit your browser and start it again to confirm that the layout links revert to the non-logged-in state. (If your browser has a “remember where I left off” feature that automatically restores the session, be sure to disable it in this step (Box 1.1).) 
> I logged in normally, then closed the browser and when I rebooted I was no longer logged in.

## Section 8.2.4 - Testing layout changes
1 - Delete the bang ! in the Session helper’s logged_in? method and confirm that the test in Listing 8.23 is red.
> Bang deleted  
`rails test`
`Finished in 0.654865s, 32.0677 runs/s, 65.6624 assertions/s.`  
`21 runs, 43 assertions, 1 failures, 0 errors, 0 skips`

2 - Restore the ! to get back to green. 
> Code restored, tests are GREEN.  
`rails test`
`Finished in 0.664934s, 31.5821 runs/s, 72.1876 assertions/s.`  
`21 runs, 48 assertions, 0 failures, 0 errors, 0 skips`

# Section 8.2.5 - Login upon signup
1 - Is the test suite red or green if you comment out the log_in line in Listing 8.25?
> RED  
`rails test`  
`Finished in 0.678955s, 30.9299 runs/s, 70.6969 assertions/s.`  
`21 runs, 48 assertions, 1 failures, 0 errors, 0 skips`  

2 - By using your text editor’s ability to comment out code, toggle back and forth between commenting out code in Listing 8.25 and confirm that the test suite toggles between red and green. (You will need to save the file between toggles.) 
> GREEN  
`rails test`  
`Finished in 0.704779s, 29.7966 runs/s, 69.5254 assertions/s.`  
`21 runs, 49 assertions, 0 failures, 0 errors, 0 skips`


## Section 8.3 Logging out
1 - Confirm in a browser that the “Log out” link causes the correct changes in the site layout. What is the correspondence between these changes and the final three steps in Listing 8.31?
> When I clicked logout, there is redirection to the root_url, without links for profile and logout.

2 - By checking the site cookies, confirm that the session is correctly removed after logging out. 
> After inspection, there is no more session.



