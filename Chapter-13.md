# Chapter 13 - User microposts
## Section 13.1.1 - The basic model
1 - Using Micropost.new in the console, instantiate a new Micropost object called micropost with content “Lorem ipsum” and user id equal to the id of the first user in the database. What are the values of the magic columns created_at and updated_at?
> `>> micropost = Micropost.new({:user_id => User.first.id, :content => "Lorem ipsum"})`  
  `User Load (0.1ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]`  
`=> #<Micropost id: nil, content: "Lorem ipsum", user_id: 1, created_at: nil, updated_at: nil>`  

2 - What is micropost.user for the micropost in the previous exercise? What about micropost.user.name?
> `>> micropost.user.name`  
  `User Load (0.3ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]`  
`=> "Example User"`  

3 - Save the micropost to the database. What are the values of the magic columns now? 
> `micropost.save`  
   `(0.2ms)  begin transaction`  
  `SQL (0.8ms)  INSERT INTO "microposts" ("content", "user_id", "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["content", "Lorem ipsum"], ["user_id", 1], ["created_at", "2017-11-03 16:58:16.062703"], ["updated_at", "2017-11-03 16:58:16.062703"]]`  
   `(125.2ms)  commit transaction`  
`=> true`  

## Section 13.1.2 - Micropost validations
1 - At the console, instantiate a micropost with no user id and blank content. Is it valid? What are the full error messages?
> `>> micropost = Micropost.new`  
`=> #<Micropost id: nil, content: nil, user_id: nil, created_at: nil, updated_at: nil>`  
`>> micropost.valid?`  
`=> false`  
`micropost.errors.full_messages`
`=> ["User must exist", "User can't be blank", "Content can't be blank"]`


2 - At the console, instantiate a second micropost with no user id and content that’s too long. Is it valid? What are the full error messages? 
> `second_micropost = Micropost.new({:content => "Maecenas ipsum velit, consectetuer eu, lobortis ut, dictum at, dui. In rutrum. Sed ac dolor sit amet purus malesuada congue. In laoreet, magna"})`  
`=> #<Micropost id: nil, content: "Maecenas ipsum velit, consectetuer eu, lobortis ut...", user_id: nil, created_at: nil, updated_at: nil>`  
`>> second_micropost.valid?`  
`=> false`  
`>> second_micropost.errors.full_messages`  
`=> ["User must exist", "User can't be blank", "Content is too long (maximum is 140 characters)"]`  

## Section 13.1.3 - User/Micropost associations
1 - Set user to the first user in the database. What happens when you execute the command micropost = user.microposts.create(content: "Lorem ipsum")?
> The micropost is created on db.

> `user = User.first`  
  `User Load (0.1ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]`  
`=> #<User id: 1, name: "Example User", email: "example@railstutorial.org", created_at: "2017-10-22 20:20:16", updated_at: "2017-10-31 01:20:18", password_digest: "a0LsDaCHfEvfi4YrOkdLfmOrHQ8HEol28US9903uiRjt...", remember_digest: nil, admin: true, activation_digest: "a0$OEuE4oM7bRObG8Bl/IOoDOAoJkonld6vFKsDWKBaxO3...", activated: true, activated_at: "2017-10-22 20:20:15", reset_digest: "a0$PfMxymYe4cEHrayFpYk3teamuoJ75pA518XLDk.Fjug...", reset_sent_at: "2017-10-31 00:20:00">`  
`>> micropost = user.microposts.create(content: "Lorem ipsum")`  
   `(0.1ms)  begin transaction`  
  `SQL (1.1ms)  INSERT INTO "microposts" ("content", "user_id", "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["content", "Lorem ipsum"], ["user_id", 1], ["created_at", "2017-11-03 19:24:13.483404"], ["updated_at", "2017-11-03 19:24:13.483404"]]`  
   `(231.3ms)  commit transaction`  
`=> #<Micropost id: 4, content: "Lorem ipsum", user_id: 1, created_at: "2017-11-03 19:24:13", updated_at: "2017-11-03 19:24:13">`  

2 - The previous exercise should have created a micropost in the database. Confirm this by running user.microposts.find(micropost.id). What if you write micropost instead of micropost.id?
> Returns the micropost.

> `>> user.microposts.find(micropost.id)`  
  `Micropost Load (0.3ms)  SELECT  "microposts".* FROM "microposts" WHERE "microposts"."user_id" = ? AND "microposts"."id" = ? LIMIT ?  [["user_id", 1], ["id", 4], ["LIMIT", 1]]`  
`=> #<Micropost id: 4, content: "Lorem ipsum", user_id: 1, created_at: "2017-11-03 19:24:13", updated_at: "2017-11-03 19:24:13">`   

> `>> user.microposts.find(micropost)`  
`ArgumentError: You are passing an instance of ActiveRecord::Base to `find`. Please pass the id of the object by calling `.id`.`  
	`from (irb):5`  

3 - What is the value of user == micropost.user? How about user.microposts.first == micropost? 
> `>> user == micropost.user`  
`=> true`

> `user.microposts.first == micropost`  
  `Micropost Load (0.3ms)  SELECT  "microposts".* FROM "microposts" WHERE "microposts"."user_id" = ? ORDER BY "microposts"."id" ASC LIMIT ?  [["user_id", 1], ["LIMIT", 1]]`  
`=> false`  

## Section 13.1.4 - Micropost refinements
1 - How does the value of Micropost.first.created_at compare to Micropost.last.created_at?
> `>> Micropost.first.created_at == Micropost.last.created_at`  
  `Micropost Load (0.4ms)  SELECT  "microposts".* FROM "microposts" ORDER BY "microposts"."created_at" DESC LIMIT ?  [["LIMIT", 1]]`  
  `Micropost Load (0.8ms)  SELECT  "microposts".* FROM "microposts" ORDER BY "microposts"."created_at" ASC LIMIT ?  [["LIMIT", 1]]`  
`=> false`  

2 - What are the SQL queries for Micropost.first and Micropost.last? Hint: They are printed out by the console.
> From first, `DESC`, from last, `ASC`

3 - Let user be the first user in the database. What is the id of its first micropost? Destroy the first user in the database using the destroy method, then confirm using Micropost.find that the user’s first micropost was also destroyed. 
> id: 1
> `>> user.microposts`  
  `Micropost Load (0.2ms)  SELECT  "microposts".* FROM "microposts" WHERE "microposts"."user_id" = ? ORDER BY "microposts"."created_at" DESC LIMIT ?  [["user_id", 1], ["LIMIT", 11]]`  
`=> #<ActiveRecord::Associations::CollectionProxy [#<Micropost id: 4, content: "Lorem ipsum", user_id: 1, created_at: "2017-11-03 19:24:13", updated_at: "2017-11-03 19:24:13">, #<Micropost id: 3, content: "Lorem ipsum", user_id: 1, created_at: "2017-11-03 19:20:29", updated_at: "2017-11-03 19:20:29">, #<Micropost id: 2, content: "Lorem ipsum", user_id: 1, created_at: "2017-11-03 19:16:26", updated_at: "2017-11-03 19:16:26">, #<Micropost id: 1, content: "Lorem ipsum", user_id: 1, created_at: "2017-11-03 16:58:16", updated_at: "2017-11-03 16:58:16">]>`  

> `>> user.destroy`   
   `(0.1ms)  begin transaction`  
  `Micropost Load (0.3ms)  SELECT "microposts".* FROM "microposts" WHERE "microposts"."user_id" = ? ORDER BY "microposts"."created_at" DESC  [["user_id", 1]]`  
  `SQL (2.2ms)  DELETE FROM "microposts" WHERE "microposts"."id" = ?  [["id", 4]]`  
  `SQL (0.2ms)  DELETE FROM "microposts" WHERE "microposts"."id" = ?  [["id", 3]]`  
  `SQL (0.2ms)  DELETE FROM "microposts" WHERE "microposts"."id" = ?  [["id", 2]]`  
  `SQL (0.1ms)  DELETE FROM "microposts" WHERE "microposts"."id" = ?  [["id", 1]]`  
  `SQL (0.2ms)  DELETE FROM "users" WHERE "users"."id" = ?  [["id", 1]]`  
   `(88.6ms)  commit transaction`  
`=> #<User id: 1, name: "Example User", email: "example@railstutorial.org", created_at: "2017-10-22 20:20:16", updated_at: "2017-10-31 01:20:18", password_digest: "a0LsDaCHfEvfi4YrOkdLfmOrHQ8HEol28US9903uiRjt...", remember_digest: nil, admin: true, activation_digest: "a0$OEuE4oM7bRObG8Bl/IOoDOAoJkonld6vFKsDWKBaxO3...", activated: true, activated_at: "2017-10-22 20:20:15", reset_digest: "a0$PfMxymYe4cEHrayFpYk3teamuoJ75pA518XLDk.Fjug...", reset_sent_at: "2017-10-31 00:20:00">`  
 

> `>> User.first.microposts.find(1)`  
  `User Load (0.2ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]`  
  `Micropost Load (0.2ms)  SELECT  "microposts".* FROM "microposts" WHERE "microposts"."user_id" = ? AND "microposts"."id" = ? ORDER BY "microposts"."created_at" DESC LIMIT ?  [["user_id", 2], ["id", 1], ["LIMIT", 1]]` 
   
> `ActiveRecord::RecordNotFound: Couldn't find Micropost with 'id'=1 [WHERE "microposts"."user_id" = ?]`  


## Section 13.2.1 - Rendering microposts
1 - As mentioned briefly in Section 7.3.3, helper methods like time_ago_in_words are available in the Rails console via the helper object. Using helper, apply time_ago_in_words to 3.weeks.ago and 6.months.ago.
> `>> helper.time_ago_in_words(3.weeks.ago)`  
`=> "21 days"`  
`>> helper.time_ago_in_words(6.months.ago)`  
`=> "6 months"`  

2 - What is the result of helper.time_ago_in_words(1.year.ago)?
> `>> helper.time_ago_in_words(1.year.ago)`  
`=> "about 1 year"`  

3 - What is the Ruby class for a page of microposts? Hint: Use the code in Listing 13.23 as your model, and call the class method on paginate with the argument page: nil. 
> `>> @user = User.first`  
  `User Load (0.2ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]`  
`=> #<User id: 1, name: "Example User", email: "example@railstutorial.org", created_at: "2017-11-03 20:58:07", updated_at: "2017-11-03 20:58:07", password_digest: "a0$P2QO2W.tGuwDUifTkGJxqOxGGMQRLP0rGgaDU6XECaH...", remember_digest: nil, admin: true, activation_digest: "a02NaDl.LetbTED/nwC.1K.PaYrKsOOUWv6dg59e67HM...", activated: true, activated_at: "2017-11-03 20:58:07", reset_digest: nil, reset_sent_at: nil>`  
`>> @microposts = @user.microposts.paginate(page: nil).class`  
`=> Micropost::ActiveRecord_AssociationRelation`  


## Section 13.2.2 - Sample microposts
1 - See if you can guess the result of running (1..10).to_a.take(6). Check at the console to see if your guess is right.
> Best Guess!

> `>> (1..10).to_a.take(6)`  
`=> [1, 2, 3, 4, 5, 6]`

2 - Is the to_a method in the previous exercise necessary?
> Unnecessary  
`>> (1..6).take(6)`  
`=> [1, 2, 3, 4, 5, 6]`

3 - Faker has a huge number of occasionally amusing applications. By consulting the Faker documentation, learn how to print out a fake university name, a fake phone number, a fake Hipster Ipsum sentence, and a fake Chuck Norris fact. 
> `>> Faker::University.name`  
`=> "The O'Conner University"`  
`>> Faker::PhoneNumber.phone_number`  
`=> "1-276-579-4623"`  
`>> Faker::Hipster.sentence(1)`  
`=> "Selfies shabby chic."`  
`>> Faker::ChuckNorris.fact`  
`=> "Chuck Norris's beard can type 140 wpm."`  

## Section 13.2.3 - Profile micropost tests
1 - Comment out the application code needed to change the two ’h1’ lines in Listing 13.28 from green to red.
> `<!--  <%= gravatar_for @user %>`  
        `<%= @user.name %> -->`  

> `Failure:`  
`UsersProfileTest#test_profile_display [/home/tnks/workspace/sample_app/test/integration/users_profile_test.rb:13]:`  
`<Michael Example> expected but was <>.. `  
`Expected 0 to be >= 1.`  

2 - Update Listing 13.28 to test that will_paginate appears only once. Hint: Refer to Table 5.2. 
> `assert_select 'div.pagination', count:1`

## Section 13.3.1 - Micropost access control
1 - Why is it a bad idea to leave a copy of logged_in_user in the Users controller? 
> The method is used on two controllers. From this, the best way to use it is to add it to the base controller.

## Section 13.3.2 - Creating microposts
1 - Refactor the Home page to use separate partials for the two branches of the if-else statement. 
> `<% if logged_in? %>`  
    `<%= render 'layouts/user_microposts' %>`  
`<% else %>`  
    `<%= render 'layouts/home' %>`  
`<% end %>`  

## Section 13.3.3 - A proto-feed
1 - Use the newly created micropost UI to create the first real micropost. What are the contents of the INSERT command in the server log?
> `INSERT INTO "microposts" ("content", "user_id", "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["content", "Olá"], ["user_id", 1], ["created_at", "2017-11-04 13:46:46.388226"], ["updated_at", "2017-11-04 13:46:46.388226"]]`

2 - In the console, set user to the first user in the database. Confirm that the values of by Micropost.where("user_id = ?", user.id), user.microposts, and user.feed are all the same. Hint: It’s probably easiest to compare directly using ==. 
> `>> Micropost.where("user_id = ?", user.id) == user.microposts`  
  `Micropost Load (0.8ms)  SELECT "microposts".* FROM "microposts" WHERE (user_id = 1) ORDER BY "microposts"."created_at" DESC`  
`=> true`  
`>> Micropost.where("user_id = ?", user.id) == user.feed`  
`=> true`  
`>> user.microposts == user.feed`  
  `Micropost Load (1.3ms)  SELECT "microposts".* FROM "microposts" WHERE (user_id = 1) ORDER BY "microposts"."created_at" DESC`  
`=> true`  

## Section 13.3.4 - Destroying microposts
1 - Create a new micropost and then delete it. What are the contents of the DELETE command in the server log?
> `DELETE FROM "microposts" WHERE "microposts"."id" = ?  [["id", 295]]`

2 - Confirm directly in the browser that the line redirect_to request.referrer || root_url can be replaced with the line redirect_back(fallback_location: root_url). (This method was added in Rails 5.) 
> `redirect_back(fallback_location: root_url)`  
    `# redirect_to request.referrer || root_url`  

> It Work's
![](https://image.ibb.co/cqvc8G/Captura_de_tela_de_2017_11_04_12_03_18.png)

## Section 13.3.5 - Micropost tests
1 - For each of the four scenarios indicated by comments in Listing 13.55 (starting with “Invalid submission”), comment out application code to get the corresponding test to red, then uncomment to get back to green.
> ![](https://image.ibb.co/cqkxaw/Captura_de_tela_de_2017_11_04_12_23_51.png)
![](https://image.ibb.co/nFSeNb/Captura_de_tela_de_2017_11_04_12_47_26.png)
![](https://image.ibb.co/cLd5TG/Captura_de_tela_de_2017_11_04_12_51_48.png)
![](https://image.ibb.co/eWNFTG/Captura_de_tela_de_2017_11_04_12_55_15.png)

2 - Add tests for the sidebar micropost count (including proper pluralization). Listing 13.57 will help get you started. 
> `test "micropost sidebar count" do`  
    `log_in_as(@user)`  
    `get root_path`  
    `assert_match "#{@user.microposts.count} microposts", response.body`  
    `# User with zero microposts`  
    `other_user = users(:malory)`  
    `log_in_as(other_user)`  
    `get root_path`  
    `assert_match "0 microposts", response.body`  
    `other_user.microposts.create!(content: "A micropost")`  
    `get root_path`  
    `assert_match "#{other_user.microposts.count} micropost", response.body`  
  `end`  

## Section 13.4.1 - Basic image upload
1 - Upload a micropost with attached image. Does the result look too big? (If so, don’t worry; we’ll fix it in Section 13.4.3).
> ![](https://image.ibb.co/cCdfTG/Captura_de_tela_de_2017_11_04_13_49_02.png)

2 - Following the template in Listing 13.63, write a test of the image uploader in Section 13.4. As preparation, you should add an image to the fixtures directory (using, e.g, cp app/assets/images/rails.png test/fixtures/). The additional assertions in Listing 13.63 check both for a file upload field on the Home page and for a valid image attribute on the micropost resulting from valid submission. Note the use of the special fixture_file_upload method for uploading files as fixtures inside tests.18 Hint: To check for a valid picture attribute, use the assigns method mentioned in Section 11.3.3 to access the micropost in the create action after valid submission. 
> `assert_select 'input[type=file]'`  
      `picture = fixture_file_upload('test/fixtures/rails.png', 'image/png')`  
      `post microposts_path, params: { micropost: { content: content, picture: picture } }`  
   `assert @user.microposts.first.picture?`  



## Section 13.4.2 - Image validation
1 - What happens if you try uploading an image bigger than 5 megabytes?
> Client-side treated error first
 ![](https://image.ibb.co/izrZ7b/Captura_de_tela_de_2017_11_04_14_53_14.png)

2 - What happens if you try uploading a file with an invalid extension? 
> Server-side treated error
![](https://image.ibb.co/kWBvDG/Captura_de_tela_de_2017_11_04_14_57_47.png)

## Section 13.4.3 - Image resizing
1 - Upload a large image and confirm directly that the resizing is working. Does the resizing work even if the image isn’t square?
> The image is resized by the largest side and another follows the aspect ratio of the original image to 400px.
 ![](https://image.ibb.co/n6fxtG/Captura_de_tela_de_2017_11_04_15_07_50.png)
![](https://image.ibb.co/i05mnb/Captura_de_tela_de_2017_11_04_15_10_35.png)

2 - If you completed the image upload test in Listing 13.63, at this point your test suite may be giving you a confusing error message. Fix this issue by configuring CarrierWave to skip image resizing in tests using the initializer file shown in Listing 13.68. 
> `Finished in 2.305858s, 24.2860 runs/s, 129.2360 assertions/s.`
`56 runs, 298 assertions, 0 failures, 0 errors, 0 skips`

## Section 13.4.4 - Image upload in production
1 - Upload a large image and confirm directly that the resizing is working in production. Does the resizing work even if the image isn’t square? 
> In production, work's like in development enviroment
![](https://image.ibb.co/hcq0fw/Captura_de_tela_de_2017_11_04_16_27_28.png)




