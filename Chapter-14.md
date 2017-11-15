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
> `Finished in 3.558114s, 16.5818 runs/s, 84.5954 assertions/s.`  
`59 runs, 301 assertions, 0 failures, 0 errors, 0 skips`

## Section 14.1.4 - Followed users
1 - At the console, replicate the steps shown in Listing 14.9.
> `>> user = User.find(40)`  
`>> another_user = User.find(41)`  
`>> user.following?(another_user)` 
`=> false`  
`>> user.follow(another_user)`  
`>> user.following?(another_user)`  
`=> true`  
`>> user.unfollow(another_user)`  
`>> user.following?(another_user)`  
`=> false`  


2 - What is the SQL for each of the commands in the previous exercise? 
> `SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 40], ["LIMIT", 1]]`  
`SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 41], ["LIMIT", 1]]`  
`SELECT  1 AS one FROM "users" INNER JOIN "relationships" ON "users"."id" = "relationships"."followed_id" WHERE "relationships"."follower_id" = ? AND "users"."id" = ? LIMIT ?  [["follower_id", 40], ["id", 41], ["LIMIT", 1]]`  
`SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 40], ["LIMIT", 1]]`  
  `SQL (0.5ms)  INSERT INTO "relationships" ("follower_id", "followed_id", "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["follower_id", 40], ["followed_id", 41]`  
`SELECT  "users".* FROM "users" INNER JOIN "relationships" ON "users"."id" = "relationships"."followed_id" WHERE "relationships"."follower_id" = ? LIMIT ?  [["follower_id", 40], ["LIMIT", 11]]`  
`SELECT  1 AS one FROM "users" INNER JOIN "relationships" ON "users"."id" = "relationships"."followed_id" WHERE "relationships"."follower_id" = ? AND "users"."id" = ? LIMIT ?  [["follower_id", 40], ["id", 41], ["LIMIT", 1]]`  
`DELETE FROM "relationships" WHERE "relationships"."follower_id" = ? AND "relationships"."followed_id" = 41  [["follower_id", 40]]`  
`SELECT  1 AS one FROM "users" INNER JOIN "relationships" ON "users"."id" = "relationships"."followed_id" WHERE "relationships"."follower_id" = ? AND "users"."id" = ? LIMIT ?  [["follower_id", 40], ["id", 41], ["LIMIT", 1]]`  


## Section 14.1.5 - Followers
1 - At the console, create several followers for the first user in the database (which you should call user). What is the value of user.followers.map(&:id)?
> `>> user = User.first`  
  `User Load (0.3ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]`  
`=> #<User id: 1, name: "Example User", email: "example@railstutorial.org", created_at: "2017-11-03 21:26:39", updated_at: "2017-11-03 21:26:39", password_digest: "a0$kcZ/4luTEgCuG5TyYPCXUuFWR.F9gAbV6iTQDYqlmdY...", remember_digest: nil, admin: true, activation_digest: "a0$kh50ywgRQfBN/BZGmfjdE.QAHBBKVB/4ZTzBcdoOzAh...", activated: true, activated_at: "2017-11-03 21:26:39", reset_digest: nil, reset_sent_at: nil>`  
`>> for i in 21..25 do`  
`?> User.find(i).follow(user)`  
`>> end`  
  `User Load (0.3ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 21], ["LIMIT", 1]]`  
   `(0.3ms)  begin transaction`  
  `User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 21], ["LIMIT", 1]]`  
  `SQL (0.8ms)  INSERT INTO "relationships" ("follower_id", "followed_id", "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["follower_id", 21], ["followed_id", 1], ["created_at", "2017-11-14 00:34:17.432273"], ["updated_at", "2017-11-14 00:34:17.432273"]]`  
   `(85.2ms)  commit transaction`  
  `User Load (0.3ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 22], ["LIMIT", 1]]`  
   `(0.1ms)  begin transaction`  
  `User Load (0.2ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 22], ["LIMIT", 1]]`  
  `SQL (0.4ms)  INSERT INTO "relationships" ("follower_id", "followed_id", "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["follower_id", 22], ["followed_id", 1], ["created_at", "2017-11-14 00:34:17.534447"], ["updated_at", "2017-11-14 00:34:17.534447"]]`  
   `(93.5ms)  commit transaction`  
  `User Load (0.3ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 23], ["LIMIT", 1]]`  
   `(0.1ms)  begin transaction`  
  `User Load (0.3ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 23], ["LIMIT", 1]]`  
  `SQL (0.3ms)  INSERT INTO "relationships" ("follower_id", "followed_id", "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["follower_id", 23], ["followed_id", 1], ["created_at", "2017-11-14 00:34:17.645369"], ["updated_at", "2017-11-14 00:34:17.645369"]]`  
   `(71.6ms)  commit transaction`  
  `User Load (0.4ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 24], ["LIMIT", 1]]`  
   `(0.1ms)  begin transaction`  
  `User Load (0.3ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 24], ["LIMIT", 1]]`  
  `SQL (0.3ms)  INSERT INTO "relationships" ("follower_id", "followed_id", "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["follower_id", 24], ["followed_id", 1], ["created_at", "2017-11-14 00:34:17.733877"], ["updated_at", "2017-11-14 00:34:17.733877"]]`  
   `(93.8ms)  commit transaction`  
  `User Load (0.2ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 25], ["LIMIT", 1]]`  
   `(0.1ms)  begin transaction`  
  `User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 25], ["LIMIT", 1]]`  
  `SQL (0.3ms)  INSERT INTO "relationships" ("follower_id", "followed_id", "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["follower_id", 25], ["followed_id", 1], ["created_at", "2017-11-14 00:34:17.838611"], ["updated_at", "2017-11-14 00:34:17.838611"]]`  
   `(100.6ms)  commit transaction`  
`=> 21..25`  
`>> user.followers.map(&:id)`  
  `User Load (0.4ms)  SELECT "users".* FROM "users" INNER JOIN "relationships" ON "users"."id" = "relationships"."follower_id" WHERE "relationships"."followed_id" = ?  [["followed_id", 1]]`  
`=> [21, 22, 23, 24, 25]`  


2 - Confirm that user.followers.count matches the number of followers you created in the previous exercise.
> `user.followers.count`  
   `(0.5ms)  SELECT COUNT(*) FROM "users" INNER JOIN "relationships" ON "users"."id" = "relationships"."follower_id" WHERE "relationships"."followed_id" = ?  [["followed_id", 1]]`  
`=> 5`  


3 - What is the SQL used by user.followers.count? How is this different from user.followers.to_a.count? Hint: Suppose that the user had a million followers. 
> `SELECT COUNT(*) FROM "users" INNER JOIN "relationships" ON "users"."id" = "relationships"."follower_id" WHERE "relationships"."followed_id" = ?  [["followed_id", 1]]`

## Section 14.2.1 - Sample following data
1 - Using the console, confirm that User.first.followers.count matches the value expected from Listing 14.14.
> `User.first.followers.count`  
  `User Load (0.2ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]`  
   `(0.2ms)  SELECT COUNT(*) FROM "users" INNER JOIN "relationships" ON "users"."id" = "relationships"."follower_id" WHERE "relationships"."followed_id" = ?  [["followed_id", 1]]`  
`=> 38` 

2 - Confirm that User.first.following.count is correct as well. 
> `User.first.following.count`  
  `User Load (0.3ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]`  
   `(0.3ms)  SELECT COUNT(*) FROM "users" INNER JOIN "relationships" ON "users"."id" = "relationships"."followed_id" WHERE "relationships"."follower_id" = ?  [["follower_id", 1]]`  
`=> 49`  

## Section 14.2.2 - Stats and a follow form
1 - Verify that /users/2 has a follow form and that /users/5 has an unfollow form. Is there a follow form on /users/1?
> ![](https://image.ibb.co/jcUBxb/Captura_de_tela_de_2017_11_13_23_10_25.png)
![](https://image.ibb.co/ceH3Aw/Captura_de_tela_de_2017_11_13_23_10_46.png)

2 - Confirm in the browser that the stats appear correctly on the Home page and on the profile page.
> ![](https://image.ibb.co/b7yh3G/Captura_de_tela_de_2017_11_13_23_16_30.png)
![](https://image.ibb.co/g8Dh3G/Captura_de_tela_de_2017_11_13_23_16_47.png)

3 - Write tests for the stats on the Home page. Hint: Add to the test in Listing 13.28. Why don’t we also have to test the stats on the profile page? 
>

## Section 14.2.3 - Following and followers pages
1 - Verify in a browser that /users/1/followers and /users/1/following work. Do the image links in the sidebar work as well?
> ![](https://image.ibb.co/nHvfQ6/Captura_de_tela_de_2017_11_15_00_14_15.png)
![](https://image.ibb.co/dvoH56/Captura_de_tela_de_2017_11_15_00_14_27.png)

2 - Comment out the application code needed to turn the assert_select tests in Listing 14.29 red to confirm they’re testing the right thing.
> `Running via Spring preloader in process 25055`  
`Run options: --seed 41844`  
`# Running:`  
`...................................E`  
`Error:`  
`FollowingTest#test_followers_page:`  
`ActionView::Template::Error: undefined method `any?' for nil:NilClass`  
    `app/views/users/show_follow.html.erb:12:in `_app_views_users_show_follow_html_erb__3073864537049525972_74052800'`  
    `app/controllers/users_controller.rb:66:in `followers'`  
    `test/integration/following_test.rb:20:in `block in <class:FollowingTest>'`  
`bin/rails test test/integration/following_test.rb:19`  
`E`  
`Error:`  
`FollowingTest#test_following_page:`  
`ActionView::Template::Error: undefined method `any?' for nil:NilClass`  
    `app/views/users/show_follow.html.erb:12:in `_app_views_users_show_follow_html_erb__3073864537049525972_74052800'`  
    `app/controllers/users_controller.rb:59:in `following'`  
    `test/integration/following_test.rb:11:in `block in <class:FollowingTest>'`  
`bin/rails test test/integration/following_test.rb:10`  
`...........................`  
`Finished in 2.390128s, 26.7768 runs/s, 128.4450 assertions/s.`  
`64 runs, 307 assertions, 0 failures, 2 errors, 0 skips`  

## Section 14.2.4 - A working follow button the standard way 
1 - Follow and unfollow /users/2 through the web. Did it work?
> ![](https://image.ibb.co/mnq5Q6/Captura_de_tela_de_2017_11_15_00_22_56.png)
![](https://image.ibb.co/bHFddR/Captura_de_tela_de_2017_11_15_00_23_33.png)
![](https://image.ibb.co/mnqYCm/Captura_de_tela_de_2017_11_15_00_24_02.png)

2 - According to the server log, which templates are rendered in each case? 
> `Started GET "/users/1/following" for 127.0.0.1 at 2017-11-15 00:23:58 -0200`  
`Processing by UsersController#following as HTML`  
  `Parameters: {"id"=>"1"}`  
  `User Load (0.3ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]`  
  `User Load (0.4ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]`  
  `Rendering users/show_follow.html.erb within layouts/application`  

> `Rendered collection of users/_user.html.erb [30 times] (7.7ms)`  
  `CACHE  (0.0ms)  SELECT COUNT(*) FROM "users" INNER JOIN "relationships" ON "users"."id" = "relationships"."followed_id" WHERE "relationships"."follower_id" = ?  [["follower_id", 1]]`  
  `Rendered users/show_follow.html.erb within layouts/application (29.6ms)`  

## Section 14.2.5 - A working follow button with Ajax
1 - Unfollow and refollow /users/2 through the web. Did it work?
> Works fine, the button changes and the counter is incremented automatically.

2 - According to the server log, which templates are rendered in each case? 
> `Rendering relationships/create.js.erb`  
`Rendered relationships/create.js.erb (4.5ms)`  

> `Rendering relationships/destroy.js.erb`  
  `Rendered users/_follow.html.erb (1.3ms)`  
`Rendered relationships/destroy.js.erb (4.0ms)`  

## Section 14.2.6 - Following tests
1 - By commenting and uncommenting each of the lines in the respond_to blocks (Listing 14.36), verify that the tests are testing the right things. Which test fails in each case?
> ![](https://image.ibb.co/dHMPJR/Captura_de_tela_de_2017_11_15_10_36_08.png)
![](https://image.ibb.co/kDFZJR/Captura_de_tela_de_2017_11_15_10_39_57.png)

2 - What happens if you delete one of the occurrences of xhr: true in Listing 14.40? Explain why this is a problem, and why the procedure in the previous exercise would catch it. 
> ![](https://image.ibb.co/kN4GXm/Captura_de_tela_de_2017_11_15_10_43_57.png)
> Without xhr, the ajax request is not issued, and method js is not performed to perform the test.

## Section 14.3.1 - Motivation and strategy
1 - Assuming the micropost’s ids are numbered sequentially, with larger numbers being more recent, what would user.feed.map(&:id) return for the feed shown in Figure 14.22? Hint: Recall the default scope from Section 13.1.4. 
> [2, 10, 8, 1, 7, 2, 1]

## Section 14.3.2 - A first feed implementation
1 - In Listing 14.44, remove the part of the query that finds the user’s own posts. Which test in Listing 14.42 breaks?
> **Posts from self**
> ![](https://image.ibb.co/mTDtCm/Captura_de_tela_de_2017_11_15_11_14_11.png)

2 - In Listing 14.44, remove the part of the query that finds the followed users’ posts. Which test in Listing 14.42 breaks?
> **Posts from followed user**
> ![](https://image.ibb.co/mFoodR/Captura_de_tela_de_2017_11_15_11_16_01.png)

3 - How could you change the query in Listing 14.44 to have the feed erroneously return microposts of unfollowed users, thereby breaking the third test in Listing 14.42? Hint: Returning all the microposts would do the trick. 
> Micropost.all  
**Posts from unfollowed user**

![](https://image.ibb.co/dEPByR/Captura_de_tela_de_2017_11_15_11_20_05.png)

## Section 14.3.3 - Subselects
1 - Write an integration test to verify that the first page of the feed appears on the Home page as required. A template appears in Listing 14.49.
> assert_match CGI.escapeHTML(micropost.content), response.body

2 - Note that Listing 14.49 escapes the expected HTML using CGI.escapeHTML (which is closely related to the CGI.escape method we used in Section 11.2.3 to escape URLs). Why is escaping the HTML necessary in this case? Hint: Try removing the escaping and carefully inspect the page source for the micropost content that doesn’t match. Using the search feature of your terminal shell (Cmd-F on Ctrl-F on most systems) to find the word “sorry” may prove particularly helpful. 
> 