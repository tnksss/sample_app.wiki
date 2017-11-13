# Chapter 14 - Following users
## Section 14.1.1 - A problem with the data model (and a solution)
1 - For the user with id equal to 1 from Figure 14.7, what would the value of user.following.map(&:id) be? (Recall the map(&:method_name) pattern from Section 4.3.2; user.following.map(&:id) just returns the array of ids.)
> [2,7,10,8]

2 - By referring again to Figure 14.7, determine the ids of user.following for the user with id equal to 2. What would the value of user.following.map(&:id) be for this user? 
> [1]

## Section 14.1.2 - User/relationship associations
1 - Using the create method from Table 14.1 in the console, create an active relationship for the first user in the database where the followed id is the second user.
> `>> user.active_relationships.create(followed_id: 2)`  
   `(0.1ms)  begin transaction`  
  `User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]`  
  `User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 2], ["LIMIT", 1]]`  
  `SQL (0.3ms)  INSERT INTO "relationships" ("follower_id", "followed_id", "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["follower_id", 1], ["followed_id", 2], ["created_at", "2017-11-12 22:00:05.367013"], ["updated_at", "2017-11-12 22:00:05.367013"]]`  
   `(217.1ms)  commit transaction`  
`=> #<Relationship id: 1, follower_id: 1, followed_id: 2, created_at: "2017-11-12 22:00:05", updated_at: "2017-11-12 22:00:05">`  

2 - Confirm that the values for active_relationship.followed and active_relationship.follower are correct. 
> The validates a

## Section 14.1.3 - Relationship validations
1 - Verify by commenting out the validations in Listing 14.5 that the tests still pass. (This is a change as of Rails 5, and in previous versions of Rails the validations are required. We’ll plan to leave them in for completeness, but it’s worth bearing in mind that you may see these validations omitted in other people’s code.) 
>

## Section 14.1.4 - Followed users
1 - At the console, replicate the steps shown in Listing 14.9.
>

2 - What is the SQL for each of the commands in the previous exercise? 
>

## Section 14.1.5 - Followers
1 - At the console, create several followers for the first user in the database (which you should call user). What is the value of user.followers.map(&:id)?
>

2 - Confirm that user.followers.count matches the number of followers you created in the previous exercise.
>

3 - What is the SQL used by user.followers.count? How is this different from user.followers.to_a.count? Hint: Suppose that the user had a million followers. 
>

## Section 14.2.1 - Sample following data
1 - Using the console, confirm that User.first.followers.count matches the value expected from Listing 14.14.
>

2 - Confirm that User.first.following.count is correct as well. 
>

## Section 14.2.2 - Stats and a follow form
1 - Verify that /users/2 has a follow form and that /users/5 has an unfollow form. Is there a follow form on /users/1?
>

2 - Confirm in the browser that the stats appear correctly on the Home page and on the profile page.
>

3 - Write tests for the stats on the Home page. Hint: Add to the test in Listing 13.28. Why don’t we also have to test the stats on the profile page? 
>

## Section 14.2.3 - Following and followers pages
1 - Verify in a browser that /users/1/followers and /users/1/following work. Do the image links in the sidebar work as well?
>

2 - Comment out the application code needed to turn the assert_select tests in Listing 14.29 red to confirm they’re testing the right thing.
>

## Section 14.2.4 - A working follow button the standard way 
1 - Follow and unfollow /users/2 through the web. Did it work?
>

2 - According to the server log, which templates are rendered in each case? 
>

## Section 14.2.5 - A working follow button with Ajax
1 - Unfollow and refollow /users/2 through the web. Did it work?
> 

2 - According to the server log, which templates are rendered in each case? 
>

## Section 14.2.6 - Following tests
1 - By commenting and uncommenting each of the lines in the respond_to blocks (Listing 14.36), verify that the tests are testing the right things. Which test fails in each case?
>

2 - What happens if you delete one of the occurrences of xhr: true in Listing 14.40? Explain why this is a problem, and why the procedure in the previous exercise would catch it. 
>

## Section 14.3.1 - Motivation and strategy
1 - Assuming the micropost’s ids are numbered sequentially, with larger numbers being more recent, what would user.feed.map(&:id) return for the feed shown in Figure 14.22? Hint: Recall the default scope from Section 13.1.4. 
>

## Section 14.3.2 - A first feed implementation
1 - In Listing 14.44, remove the part of the query that finds the user’s own posts. Which test in Listing 14.42 breaks?
>

2 - In Listing 14.44, remove the part of the query that finds the followed users’ posts. Which test in Listing 14.42 breaks?
> 

3 - How could you change the query in Listing 14.44 to have the feed erroneously return microposts of unfollowed users, thereby breaking the third test in Listing 14.42? Hint: Returning all the microposts would do the trick. 
>

## Section 14.3.3 - Subselects
1 - Write an integration test to verify that the first page of the feed appears on the Home page as required. A template appears in Listing 14.49.
>

2 - Note that Listing 14.49 escapes the expected HTML using CGI.escapeHTML (which is closely related to the CGI.escape method we used in Section 11.2.3 to escape URLs). Why is escaping the HTML necessary in this case? Hint: Try removing the escaping and carefully inspect the page source for the micropost content that doesn’t match. Using the search feature of your terminal shell (Cmd-F on Ctrl-F on most systems) to find the word “sorry” may prove particularly helpful. 
>