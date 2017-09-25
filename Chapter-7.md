# Chapter 7 - Sign up
## Section 7.1.1 - Debug and Rails environments
1 - Visit /about in your browser and use the debug information to determine the controller and action of the params hash. 
> Controller: static_pages  
Action: about

2 - In the Rails console, pull the first user out of the database and assign it to the variable user. What is the output of puts user.attributes.to_yaml? Compare this to using the y method via y user.attributes. 
> ![](https://image.ibb.co/iPCy65/Captura_de_tela_de_2017_09_23_12_48_38.png)  
The two methods have the same output, but the second is shorter.

## Section 7.1.2 - A Users resource
1 - Using embedded Ruby, add the created_at and updated_at “magic column” attributes to the user show page from Listing 7.4.
> `<%= @user.created_at %>, <%= @user.updated_at %> `

2 - Using embedded Ruby, add Time.now to the user show page. What happens when you refresh the browser? 
> Time is updated.

## Section 7.1.3 - Debugger
1 - With the debugger in the show action as in Listing 7.6, hit /users/1. Use puts to display the value of the YAML form of the params hash. Hint: Refer to the relevant exercise in Section 7.1.1.1. How does it compare to the debug information shown by the debug method in the site template?
> Through the params[:id] searched in byebug console, one can check if the id shown in the view corresponds to the id of the database.

2 - Put the debugger in the User new action and hit /users/new. What is the value of @user? 
> ![](https://image.ibb.co/f3qCYk/Captura_de_tela_de_2017_09_23_13_43_10.png)

## Section 7.1.4 - A Gravatar image and a sidebar
1 - Associate a Gravatar with your primary email address if you haven’t already. What is the MD5 hash associated with the image?
> 8ee1d62ef6c2d682c64965549a7f0a52

2 - Verify that the code in Listing 7.12 allows the gravatar_for helper defined in Section 7.1.4 to take an optional size parameter, allowing code like gravatar_for user, size: 50 in the view. (We’ll put this improved helper to use in Section 10.3.1.)  
> Implementing and working additional parameters.

3 - The options hash used in the previous exercise is still commonly used, but as of Ruby 2.0 we can use keyword arguments instead. Confirm that the code in Listing 7.13 can be used in place of Listing 7.12. What are the diffs between the two? 
> In listing 7.12 the parameter is inserted through a hash and in listing 7.13 it happens through a keyword argument. Listing 7.12 seems more repetitive.

## Section 7.2.1 - Using `form_for`
1 - In Listing 7.15, replace :name with :nome. What error message do you get as a result?
> ActionView::Template::Error (undefined method `nome' for #<User:0x007f170c63beb8>


2 - Confirm by replacing all occurrences of f with foobar that the name of the block variable is irrelevant as far as the result is concerned. Why might foobar nevertheless be a bad choice? 
> After the changes, the results is the same. Because "foobar" has no significance in the context.

## Section 7.2.2 - Signup form HTML
1 - Learn Enough HTML to Be Dangerous, in which all HTML is written by hand, doesn’t cover the form tag. Why not? 
>

## Section 7.3.2 - Strong parameters
1 - By hitting the URL /users/new?admin=1, confirm that the admin attribute appears in the params debug information. 
> --- !ruby/object:ActionController::Parameters  
parameters: !ruby/hash:ActiveSupport::HashWithIndifferentAccess  
  admin: '1'  
  controller: users  
  action: new  
permitted: false  

## Section 7.3.3 - Signup error messages
1 - Confirm by changing the minimum length of passwords to 5 that the error message updates automatically as well.
> Yes!
![](https://image.ibb.co/n4JAok/Captura_de_tela_de_2017_09_24_18_54_54.png)

2 - How does the URL on the unsubmitted signup form (Figure 7.12) compare to the URL for a submitted signup form (Figure 7.18)? Why don’t they match? 
> Due to condition added to users_controller.  
`if @user.save`  
      `redirect_to @user`  
    `else`  
      `render 'new'`  
    `end`  

## Section 7.3.4 - A test for invalid submission
1 - Write a test for the error messages implemented in Listing 7.20. How detailed you want to make your tests is up to you; a suggested template appears in Listing 7.25.
> `assert_select 'div#error_explanation'`  
    `assert_select 'div.alert-danger'`  

2 - The URLs for an unsubmitted signup form and for a submitted signup form are /signup and /users, respectively, which don’t match. This is due to our use of a custom named route in the former case (added in Listing 5.43) and a default RESTful route in the latter case (Listing 7.3). Resolve this discrepancy by adding the code shown in Listing 7.26 and Listing 7.27. Submit the new form to confirm that both cases now use the same /signup URL. Are the tests still green? Why?
> Both ways are with `/signup`. Test still GREEN. 

3 - Update the post in Listing 7.25 to use the new URL from the previous exercise. Confirm that the tests are still green.
>

4 - Confirm by reverting Listing 7.27 to its previous form (Listing 7.20) that the tests are still green. This is a problem, because the URL being posted to isn’t right. Add an assert_select to the test in Listing 7.25 to catch this bug and get to red, then change the form back to Listing 7.27 to get the tests green again. Hint: Test for the presence of ’form[action="/signup"]’ before posting to the form in the test. 
>

## Section 7.4.1 - The finished signup form
1 - Using the Rails console, verify that a user is in fact created when submitting valid information.
> `>> user.find(2)`  
  `User Load (0.3ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 2], ["LIMIT", 1]]`  
`=> #<User id: 2, name: "Foobar", email: "foobar@invalid.com", created_at: "2017-09-24 22:44:13", updated_at: "2017-09-24 22:44:13", password_digest: "a0$fwzbvnxDM14QCTJdKXqvA.M0Nl9gRXDRgUEUjECAtXB...">`  

2 - Confirm by updating Listing 7.28 and submitting a valid user that redirect_to user_url(@user) has the same effect as redirect_to @user. 
> Updated. Both way has the same effect.

## Section 7.4.2 - The flash
1 - In the console, confirm that you can use interpolation (Section 4.2.2) to interpolate a raw symbol. For example, what is the return value of "#{:success}"?
> `=> "success"`  

2 - How does the previous exercise relate to the flash iteration shown in Listing 7.30? 
> 

## Section 7.4.3 - The first signup
1 - Using the Rails console, find by the email address to double-check that the new user was actually created. The result should look something like Listing 7.32.
> `>> User.find(email: "example@railstutorial.org")`  
  `User Load (0.2ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", nil], ["LIMIT", 1]]`  
`ActiveRecord::RecordNotFound: Couldn't find User with 'id'={:email=>"example@railstutorial.org"}`  
	`from (irb):1`  

2 - Create a new user with your primary email address. Verify that the Gravatar correctly appears. 
> It Works.
![](https://image.ibb.co/jXOhJk/Captura_de_tela_de_2017_09_24_21_22_30.png)

## Section 7.4.4 - A test for valid submission
1 - Write a test for the flash implemented in Section 7.4.2. How detailed you want to make your tests is up to you; a suggested ultra-minimalist template appears in Listing 7.34, which you should complete by replacing FILL_IN with the appropriate code. (Even testing for the right key, much less the text, is likely to be brittle, so I prefer to test only that the flash isn’t empty.)
> `assert_not flash.empty?`

2 - As noted above, the flash HTML in Listing 7.31 is ugly. Verify by running the test suite that the cleaner code in Listing 7.35, which uses the Rails content_tag helper, also works.
> ![](https://image.ibb.co/gvn6B5/Captura_de_tela_de_2017_09_24_20_49_59.png)

3 - Verify that the test fails if you comment out the redirect line in Listing 7.28.  
> `Finished in 0.580631s, 32.7230 runs/s, 68.8906 assertions/s.`  
`19 runs, 40 assertions, 0 failures, 1 errors, 0 skips`  

4 - Suppose we changed @user.save to false in Listing 7.28. How does this change verify that the assert_difference block is testing the right thing? 
> Due to this change, the test will be performed by `assert_no_difference`.

## Section 7.5.3 - Production deployment
1 - Confirm on your browser that the SSL lock and https appear.
> ![](https://image.ibb.co/dCNEW5/Captura_de_tela_de_2017_09_24_21_25_18.png)

2 - Create a user on the production site using your primary email address. Does your Gravatar appear correctly? 
> ![](https://image.ibb.co/dCNEW5/Captura_de_tela_de_2017_09_24_21_25_18.png)

