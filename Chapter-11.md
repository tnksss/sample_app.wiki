# Chapter 11 - Account activation
## Section 11.1.1 - Account activations controller
1 - Verify that the test suite is still green.
> ![](https://image.ibb.co/ix9B5m/Captura_de_tela_de_2017_10_22_14_19_06.png)

2 - Why does Table 11.2 list the _url form of the named route instead of the _path form? Hint: We’re going to use it in an email.
>

## Section 11.1.2 - Account activation data model
1 - Verify that the test suite is still green after the changes made in this section.
> THe tests still GREEN

2 - By instantiating a User object in the console, confirm that calling the create_activation_digest method raises a NoMethodError due to its being a private method. What is the value of the user’s activation digest?
> `>> @user = User.first`  
  `User Load (0.2ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]`  
`=> #<User id: 1, name: "Example User", email: "example@railstutorial.org", created_at: "2017-10-22 20:20:16", updated_at: "2017-10-22 20:20:16", password_digest: "a0$vRgyfN1Lj4ARsnmiXj970.ddIfMlF6PvuU1ixeQmJxV...", remember_digest: nil, admin: true, activation_digest: "a0$OEuE4oM7bRObG8Bl/IOoDOAoJkonld6vFKsDWKBaxO3...", activated: true, activated_at: "2017-10-22 20:20:15">`  
`>> @user.created_activation_digest`  
`NoMethodError: undefined method 'created_activation_digest' for #<User:0x000000039e5748>`  
`Did you mean?  created_at_change`  

3 - In Listing 6.34, we saw that email downcasing can be written more simply as email.downcase! (without any assignment). Make this change to the downcase_email method in Listing 11.3 and verify by running the test suite that it works. 
> with  `before_save {email.downcase!}`
> the tests stiil green.

## Section 11.2.1 - Mailer templates
1 - At the console, verify that the escape method in the CGI module escapes out the email address as shown in Listing 11.15. What is the escaped value of the string "Don’t panic!"? 
> `=> "Don%27t+Panic%21"`


## Section 11.2.2 - Email previews
1 - Preview the email templates in your browser. What do the Date fields read for your previews? 

## Section 11.2.3 - Email tests
1 - Verify that the full test suite is still green.
>

2 - Confirm that the test goes red if you remove the call to CGI.escape in Listing 11.20. 
>

## Section 11.2.4 - Updating the Users create action
1 - Sign up as a new user and verify that you’re properly redirected. What is the content of the generated email in the server log? What is the value of the activation token?
>

2 - Verify at the console that the new user has been created but that it is not yet activated. 
>

## Section 11.3.1 - Generalizing the authenticated? method
1 - Create and remember new user at the console. What are the user’s remember and activation tokens? What are the corresponding digests?
>

2 - Using the generalized authenticated? method from Listing 11.26, verify that the user is authenticated according to both the remember token and the activation token. 
>

## Section 11.3.2 - Activation edit action
1 - Paste in the URL from the email generated in Section 11.2.4. What is the activation token?
>

2 - Verify at the console that the User is authenticated according to the activation token in the URL from the previous exercise. Is the user now activated? 
>

## Section 11.3.3 - Activation test and refactoring
1 - In Listing 11.35, the activate method makes two calls to the update_attribute, each of which requires a separate database transaction. By filling in the template shown in Listing 11.39, replace the two update_attribute calls with a single call to update_columns, which hits the database only once. After making the changes, verify that the test suite is still green.
>

2 - Right now all users are displayed on the user index page at /users and are visible via the URL /users/:id, but it makes sense to show users only if they are activated. Arrange for this behavior by filling in the template shown in Listing 11.40.9 (This uses the Active Record where method, which we’ll learn more about in Section 13.3.3.)
>

3 - To test the code in the previous exercise, write integration tests for both /users and /users/:id. 
>

## Section 11.4 - Email in production
1 - Sign up for a new account in production. Did you get the email?
>

2 - Click on the link in the activation email to confirm that it works. What is the corresponding entry in the server log? Hint: Run heroku logs at the command line. 
>

