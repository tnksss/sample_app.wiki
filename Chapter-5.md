# Chapter 5 - Filling in the layout
## Section 5.1.1 - Site navigation
1 - It’s well-known that no web page is complete without a cat image. Using the command in Listing 5.4, arrange to download the kitten pic shown in Figure 5.3.  
> ![dl image](https://image.ibb.co/bNdd4F/Captura_de_tela_de_2017_09_07_21_45_29.png)

2 - Using the mv command, move kitten.jpg to the correct asset directory for images (Section 5.2.1).  
> `$ mv kitten.jpg app/assets/images/`

3 - Using image_tag, add kitten.jpg to the Home page, as shown in Figure 5.4.   
> `<%= link_to image_tag("kitten.jpg", alt: "Kitten")`  

## Section 5.1.2 - Bootstrap and custom CSS5.
1 - Using code like that shown in Listing 5.10, comment out the cat image from Section 5.1.1.1. Verify using a web inspector that the HTML for the image no longer appears in the page source.  
> With # on line, the image does not appear in the source code.  

2 - By adding the CSS in Listing 5.11 to custom.scss, hide all images in the application—currently just the Rails logo on the Home page). Verify with a web inspector that, although the image doesn’t appear, the HTML source is still present.
> With display:none, the image doesn't appear on the view, but the code is still present on the source-code.

## Section 5.1.3 - Partials
1 - Replace the default Rails head with the call to render shown in Listing 5.18. Hint: For convenience, cut the default header rather than just deleting it.  
> `<%= render 'layouts/rails_default' %>`

2 - Because we haven’t yet created the partial needed by Listing 5.18, the tests should be red. Confirm that this is the case.
> ![](https://image.ibb.co/fAqw8a/Captura_de_tela_de_2017_09_08_10_49_07.png)

3 - Create the necessary partial in the layouts directory, paste in the contents, and verify that the tests are now green again. 
> > `touch app/views/layouts/_rails_default.html.erb`

> `<%= csrf_meta_tags %>`  
    `<%= stylesheet_link_tag    'application', media: 'all',`  
                                              `'data-turbolinks-track': 'reload' %>`  
    `<%= javascript_include_tag 'application', 'data-turbolinks-track': 'reload' %>`  
![](https://image.ibb.co/m3LhEF/Captura_de_tela_de_2017_09_08_10_53_45.png)

## Section 5.2 - Sass and the asset pipeline
1 - As suggested in Section 5.2.2, go through the steps to convert the footer CSS from Listing 5.17 to Listing 5.20 to SCSS by hand.  
> Changes in the footer were performed  

## Section 5.3.2 - Rails routes
1 - It’s possible to use a named route other than the default using the as: option. Drawing inspiration from this famous Far Side comic strip, change the route for the Help page to use helf (Listing 5.29).
> ![](https://image.ibb.co/j90nGv/Captura_de_tela_de_2017_09_09_14_09_33.png)

2 - Confirm that the tests are now red. Get them to green by updating the route in Listing 5.28.
> ![](https://image.ibb.co/j90nGv/Captura_de_tela_de_2017_09_09_14_09_33.png)

3 - Revert the changes from these exercises using Undo. 
> The changes are undone.  

## Section 5.3.3 - Using named routes
1 - Update the layout links to use the helf route from Listing 5.29.
> routes.rb `get  '/help',    to: 'static_pages#help', as: 'helf'`  
_header.html.erb `<li><%= link_to "Help",    helf_path %></li>`




2 - Revert the changes using Undo.
> routes.rb `get  '/help',    to: 'static_pages#help'`  
_header.html.erb `<li><%= link_to "Help",    help_path %></li>`

## Section 5.3.4 - Layout link tests
1 - In the footer partial, change about_path to contact_path and verify that the tests catch the error.
> ![](https://image.ibb.co/kciKeF/Captura_de_tela_de_2017_09_09_14_49_58.png)

2 - It’s convenient to use the full_title helper in the tests by including the Application helper into the test helper, as shown in Listing 5.35. We can then test for the right title using code like Listing 5.36. This is brittle, though, because now any typo in the base title (such as “Ruby on Rails Tutoial”) won’t be caught by the test suite. Fix this problem by writing a direct test of the full_title helper, which involves creating a file to test the application helper and then filling in the code indicated with FILL_IN in Listing 5.37. (Listing 5.37 uses assert_equal <expected>, <actual>, which verifies that the expected result matches the actual value when compared with the == operator.)  
> `assert_equal full_title, "Ruby on Rails Tutorial Sample App"`  
`assert_equal full_title("Help"), "Help | " . full_title`  

> `Finished in 0.361666s, 2.7650 runs/s, 16.5899 assertions/s.`  
`1 runs, 6 assertions, 0 failures, 0 errors, 0 skips`  


## Section 5.4.1 - Users controller
1 - Per Table 5.1, change the route in Listing 5.41 to use signup_path instead of users_new_url.
> `get  users_new_url` to `get signup_path`

2 - The route in the previous exercise doesn’t yet exist, so confirm that the tests are now red. (This is intended to help us get comfortable with the red/green flow of Test Driven Development (TDD, Box 3.3); we’ll get the tests back to green in Section 5.4.2.) 
> `Error:`  
`UsersControllerTest#test_should_get_new:`  
`NameError: undefined local variable or method 'signup_path' for #<UsersControllerTest:0x000000036977d0>`  
    `test/controllers/users_controller_test.rb:5:in 'block in <class:UsersControllerTest>'`  

## Section 5.4.2 - Signup URL
1 - If you didn’t solve the exercise in Section 5.4.1.1, change the test in Listing 5.41 to use the named route signup_path. Because of the route defined in Listing 5.43, this test should initially be green.
> exercise was resolved at that time.

2 - In order to verify the correctness of the test in the previous exercise, comment out the signup route to get to red, then uncomment to get to green.
> with #
`Error:`  
`UsersControllerTest#test_should_get_new:`  
`NoMethodError: undefined method `response_code' for nil:NilClass`  
    `test/controllers/users_controller_test.rb:6:in `block in <class:UsersControllerTest>'`  

> without #
`Finished in 0.409522s, 14.6512 runs/s, 36.6281 assertions/s.`  
`6 runs, 15 assertions, 0 failures, 0 errors, 0 skips`  

3 - In the integration test from Listing 5.32, add code to visit the signup page using the get method and verify that the resulting page title is correct. Hint: Use the full_title helper as in Listing 5.36. 
> `get signup_path`  
`assert_select "title", full_title("Sign up")`  

> `Finished in 0.418815s, 2.3877 runs/s, 16.7138 assertions/s.`  
`1 runs, 7 assertions, 0 failures, 0 errors, 0 skips`
