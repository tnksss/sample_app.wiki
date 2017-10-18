# Updating, showing, and deleting users
## Section 10.1.1 - Edit form
1 - As noted above, there’s a minor security issue associated with using target="_blank" to open URLs, which is that the target site gains control of what’s known as the “window object” associated with the HTML document. The result is that the target site could potentially introduce malicious content, such as a phishing page. This is extremely unlikely to happen when linking to a reputable site like Gravatar, but it turns out that we can eliminate the risk entirely by setting the rel attribute (“relationship”) to "noopener" in the origin link. Add this attribute to the Gravatar edit link in Listing 10.2.
> `<a href="http://gravatar.com/emails" target="_blank" rel="noopener">change</a>`

2 - Remove the duplicated form code by refactoring the new.html.erb and edit.html.erb views to use the partial in Listing 10.5, as shown in Listing 10.6 and Listing 10.7. Note the use of the provide method, which we used before in Section 3.4.3 to eliminate duplication in the layout.3 (If you solved the exercise corresponding to Listing 7.27, this exercise won’t work exactly as written, and you’ll have to apply your technical sophistication to resolve the discrepancy. My suggestion is to use the variable-passing technique shown in Listing 10.5 to pass the needed URL from Listing 10.6 and Listing 10.7 to the form in Listing 10.5.) 
> Duplication was removed through the partials.

## Section 10.1.2 - Unsuccessful edits
1 - Confirm by submitting various invalid combinations of username, email, and password that the edit form won’t accept invalid submissions. 
> ![](https://image.ibb.co/nbDtbG/Captura_de_tela_de_2017_10_13_20_46_36.png)

## Section 10.1.3 - Testing unsuccessful edits
1 - Add a line in Listing 10.9 to test for the correct number of error messages. Hint: Use an assert_select (Table 5.2) that tests for a div with class alert containing the text “The form contains 4 errors.” 
> `assert_select "div.alert.alert-danger", "The form contains 4 errors."`

## Section 10.1.4 - Successful edits (with TDD)
1 - Double-check that you can now make edits by making a few changes on the development version of the application.
> ![](https://image.ibb.co/fDfybG/Captura_de_tela_de_2017_10_13_21_23_19.png)

2 - What happens when you change the email address to one without an associated Gravatar? 
> An default image from gravatar appears.

## Section 10.2.1 - Requiring logged-in users
1 - As noted above, by default before filters apply to every action in a controller, which in our cases is an error (requiring, e.g., that users log in to hit the signup page, which is absurd). By commenting out the only: hash in Listing 10.15, confirm that the test suite catches this error. 
> ![](https://image.ibb.co/c7Avqb/Captura_de_tela_de_2017_10_13_21_50_53.png)

## Section 10.2.2 Requiring the right user
1 - Why is it important to protect both the edit and update actions?
> To prevent users from changing information from other users.

2 - Which action could you more easily test in a browser? 
> Edit, change ids in url.

## Section 10.2.3 - Friendly forwarding
1 - Write a test to make sure that friendly forwarding only forwards to the given URL the first time. On subsequent login attempts, the forwarding URL should revert to the default (i.e., the profile page). Hint: Add to the test in Listing 10.29 by checking for the right value of session[:forwarding_url].
> `assert_nil session[:forwarding_url]`  
`log_in_as(@user)`  
`assert_redirected_to user_url(@user)`  

2 - Put a debugger (Section 7.1.3) in the Sessions controller’s new action, then log out and try to visit /users/1/edit. Confirm in the debugger that the value of session[:forwarding_url] is correct. What is the value of request.get? for the new action? (Sometimes the terminal can freeze up or act strangely when you’re using the debugger; use your technical sophistication (Box 1.1) to resolve any issues.) 
> ![](https://image.ibb.co/eoVowR/Captura_de_tela_de_2017_10_17_22_51_23.png)

## Section 10.3.1 - Users index
1 - We’ve now filled in all the links in the site layout. Write an integration test for all the layout links, including the proper behavior for logged-in and non-logged-in users. Hint: Use the log_in_as helper and add to the steps shown in Listing 5.32.
> `require 'test_helper'`  
  
`class SiteLayoutTest < ActionDispatch::IntegrationTest`  
    `def setup`  
        `@user = users(:michael)`  
    `end`  
  
  `test "layout links non-loggen-in" do`  
    `get root_path`  
    `assert_template 'static_pages/home'`  
    `assert_select "a[href=?]", root_path, count: 2`  
    `assert_select "a[href=?]", help_path`  
    `assert_select "a[href=?]", about_path`  
    `assert_select "a[href=?]", contact_path`  
    `assert_select "a[href=?]", signup_path`  
    `assert_select "a[href=?]", login_path`  
  
    `get contact_path`  
    `assert_select "title", full_title("Contact")`  
  
    `get signup_path`  
    `assert_select "title", full_title("Sign up")`  
  `end`  
  
    `test "layout links logged-in" do`  
  
    `log_in_as(@user)`  
  
    `assert_select "a[href=?]", users_path`  
    `assert_select "a[href=?]", logout_path`  
    `assert_select "a[href=?]", user_path(@user)`  
    `assert_select "a[href=?]", edit_user_path(@user)`  
    `assert_select "a[href=?]", "#"`  
    `assert_select "a[href=?]", "http://www.railstutorial.org"`  
    `assert_select "a[href=?]", signup_path`  

  `end`  
`end`  

## Section 10.3.2 - Sample users
1 - Verify that trying to visit the edit page of another user results in a redirect as required by Section 10.2.2. 
> I was redirected to the root

## Section 10.3.3 - Pagination
1 - Confirm at the console that setting the page to nil pulls out the first page of users.
> ![](https://image.ibb.co/kCW6i6/Captura_de_tela_de_2017_10_17_23_48_25.png)

2 - What is the Ruby class of the pagination object? How does it compare to the class of User.all? 
> `>> User.paginate(page:1).class`  
`=> User::ActiveRecord_Relation`  
`>> User.all.class`  
`=> User::ActiveRecord_Relation`  

## Section 10.3.4 = Users index test
1 - By commenting out the pagination links in Listing 10.45, confirm that the test in Listing 10.48 goes red.
> `Error:`  
`UsersIndexTest#test_index_including_pagination:`  
`SyntaxError: /home/tnks/workspace/sample_app/app/views/users/index.html.erb:6: syntax error`  

2 - Confirm that commenting out only one of the calls to will_paginate leaves the tests green. How would you test for the presence of both sets of will_paginate links? Hint: Use a count from Table 5.2. 
> The tests are green with only 1 will_paginates.  
`assert_select "div.pagination", count:2`

## Section 10.3.5 - Partial refactoring
1 - Comment out the render line in Listing 10.52 and confirm that the resulting tests are red. 
> `Failure:`  
`UsersIndexTest#test_index_including_pagination [/home/tnks/workspace/sample_app/test/integration/users_index_test.rb:15]:`

## Section 10.4.1 - Administrative users
1 - By issuing a PATCH request directly to the user path as shown in Listing 10.56, verify that the admin attribute isn’t editable through the web. To be sure your test is covering the right thing, your first step should be to add admin to the list of permitted parameters in user_params so that the initial test is red. 
> `def user_params`  
      `params.require(:user).permit(:name, :email, :password, :admin,`  
                                   `:password_confirmation)`  
    `end`  

> ![](https://image.ibb.co/gcb3wR/Captura_de_tela_de_2017_10_18_00_23_54.png)

with assert @other_user.reload.admin?  
> `Failure:`  
`UsersControllerTest#test_should_not_allow_the_admin_attribute_to_be_edited_via_the_web [/home/tnks/workspace/sample_app/test/controllers/users_controller_test.rb:39]:`  
`Expected false to be truthy.`  

## Section 10.4.2 - The destroy action
1 - As the admin user, destroy a few sample users through the web interface. What are the corresponding entries in the server log? 
> ![](https://image.ibb.co/mz8xqm/Captura_de_tela_de_2017_10_18_00_39_54.png)

## Section 10.4.3 - User destroy tests
1 - By commenting out the admin user before filter in Listing 10.59, confirm that the tests go red. 
> RED  
`Failure:`
`UsersControllerTest#test_should_redirect_destroy_when_logged_in_as_a_non-admin [/home/tnks/workspace/sample_app/test/controllers/users_controller_test.rb:50]:`
`"User.count" didn't change by 0.`


