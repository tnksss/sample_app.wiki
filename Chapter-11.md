# Chapter 11 - Account activation
## Section 11.1.1 - Account activations controller
1 - Verify that the test suite is still green.
> ![](https://image.ibb.co/ix9B5m/Captura_de_tela_de_2017_10_22_14_19_06.png)

2 - Why does Table 11.2 list the _url form of the named route instead of the _path form? Hint: We’re going to use it in an email.
> This is the relative path when using _path and absolute path when using _url

## Section 11.1.2 - Account activation data model
1 - Verify that the test suite is still green after the changes made in this section.
> The tests still GREEN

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
> The date is fetched by the current date.

## Section 11.2.3 - Email tests
1 - Verify that the full test suite is still green.
> `Finished in 4.236729s, 9.2052 runs/s, 31.6282 assertions/s.`  
`39 runs, 134 assertions, 0 failures, 0 errors, 0 skips`

2 - Confirm that the test goes red if you remove the call to CGI.escape in Listing 11.20. 
> RED

## Section 11.2.4 - Updating the Users create action
1 - Sign up as a new user and verify that you’re properly redirected. What is the content of the generated email in the server log? What is the value of the activation token?
> ![](https://image.ibb.co/b3DZBR/Captura_de_tela_de_2017_10_24_21_25_53.png)

> `<!DOCTYPE html>`  
`<html>`  
  `<head>`  
    `<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />`  
    `<style>`  
      `/* Email styles need to be inline */`  
    `</style>`  
  `</head>`  
  `<body>`  
    `<h1>Sample App</h1>`  
    `<p>Hi Lara Sophie,</p>`  
    `<p>`  
    `Welcome to the Sample App! Click on the link below to activate your account:`  
    `</p>`  
`<a href="http://localhost:3000/account_activations/ZBnimj_YEnESbKzBWxFSAQ/edit?email=lara%40sophie.com">Activate</a>`  
  `</body>`  
`</html>`  

> `>> @user = User.last.activation_digest`
  `User Load (0.3ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" DESC LIMIT ?  [["LIMIT", 1]]`
`=> "a0$W5LoNAqxdRorMVWxrmLl8OIZgluf5XapyPVE4NqN0n/twRNhbCuw."`


2 - Verify at the console that the new user has been created but that it is not yet activated. 
> `>> @user = User.last.activated?`
  `User Load (0.3ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" DESC LIMIT ?  [["LIMIT", 1]]`
`=> false`

## Section 11.3.1 - Generalizing the authenticated? method
1 - Create and remember new user at the console. What are the user’s remember and activation tokens? What are the corresponding digests?
> `@user.remember_token`  
`=> "9zdk5zuecr-3JIbrJaROjA"`  
`>> @user.activation_token`  
`=> "_FiPClaazUasqKU8j6VynA"`  
`>> @user.remember_digest`  
`=> "a0$LtVFFtSRDRuf6loZoNkdR.i9HwEvvmgqpAtSsLsp/cUlGwDJ/Jsny"`  
`>> @user.activation_digest`  
`=> "a0$BR/PyjA.lrT4Io3AjyjBnOqRktAIDWd9fuL50lC53ssPN1zhDal8q"`  


2 - Using the generalized authenticated? method from Listing 11.26, verify that the user is authenticated according to both the remember token and the activation token. 
> `>> @user.authenticated?(:remember, @user.remember_token)`  
`=> true`  
`>> @user.authenticated?(:activation, @user.activation_token)`  
`=> true`  

## Section 11.3.2 - Activation edit action
1 - Paste in the URL from the email generated in Section 11.2.4. What is the activation token?
>   `Parameters: {"email"=>"lara@sophie.com", "id"=>"ZBnimj_YEnESbKzBWxFSAQ"}`

2 - Verify at the console that the User is authenticated according to the activation token in the URL from the previous exercise. Is the user now activated? 
> `#<User id: 101, name: "Lara Sophie", email: "lara@sophie.com", created_at: "2017-10-24 23:09:44", updated_at: "2017-10-24 23:55:55", password_digest: "a0$IYYKGXWay4QNkjBDrzLm..f7VtREBsgYAQzw2VTwKWy...", remember_digest: nil, admin: false, activation_digest: "a0$W5LoNAqxdRorMVWxrmLl8OIZgluf5XapyPVE4NqN0n/...", activated: true, activated_at: "2017-10-24 23:55:55">`  
`>> user.authenticated?(:activation, "ZBnimj_YEnESbKzBWxFSAQ")`  
`=> true`  
`>> user.activated?`  
`=> true`  

## Section 11.3.3 - Activation test and refactoring
1 - In Listing 11.35, the activate method makes two calls to the update_attribute, each of which requires a separate database transaction. By filling in the template shown in Listing 11.39, replace the two update_attribute calls with a single call to update_columns, which hits the database only once. After making the changes, verify that the test suite is still green.
> `update_columns(activated: true, activated_at: Time.zone.now)`

> `Finished in 1.466556s, 26.5929 runs/s, 95.4617 assertions/s.`
`39 runs, 140 assertions, 0 failures, 0 errors, 0 skips`

2 - Right now all users are displayed on the user index page at /users and are visible via the URL /users/:id, but it makes sense to show users only if they are activated. Arrange for this behavior by filling in the template shown in Listing 11.40.9 (This uses the Active Record where method, which we’ll learn more about in Section 13.3.3.)
> `@users = User.where(activated: true).paginate(page: params[:page])`

> `redirect_to root_url and return unless @user.activated?`

3 - To test the code in the previous exercise, write integration tests for both /users and /users/:id. 
> `test "should only show profiles of activated users" do`  
    `log_in_as(@admin)`  
    `get users_path`  
    `assert_template 'users/index'`  
    `assert_select 'div.pagination'`  
    `User.paginate(page: 1).each do |user|`  
      `if user.activated?`  
        `assert_select 'a[href=?]', user_path(user), text: user.name`  
        `unless user == @admin`  
          `assert_select 'a[href=?]', user_path(user), text: 'delete'`  
        `end`  
      `else`  
        `assert_select 'a[href=?]', user_path(user), false`  
      `end`  
    `end`  
  `end`  

> `def setup`  
	    `@user             = users(:archer)`  
	    `@unactivated_user = users(:lana)`  
    `end`  
    `test "Should not show unactivated user" do`  
    	`log_in_as (@user)`  
    	`get user_path(@unactivated_user)`  
    	`assert_redirected_to root_url`  
	`end`  

> `Finished in 1.503928s, 27.2619 runs/s, 114.3672 assertions/s.`  
`41 runs, 172 assertions, 0 failures, 0 errors, 0 skips`


## Section 11.4 - Email in production
1 - Sign up for a new account in production. Did you get the email?
> ![](https://image.ibb.co/hBwnWR/Captura_de_tela_de_2017_10_24_23_27_43.png)

>![](https://image.ibb.co/gdZ7WR/Captura_de_tela_de_2017_10_24_23_29_19.png)

2 - Click on the link in the activation email to confirm that it works. What is the corresponding entry in the server log? Hint: Run heroku logs at the command line. 
> ![](https://image.ibb.co/ip3qkm/Captura_de_tela_de_2017_10_24_23_32_28.png)

>![](https://image.ibb.co/i8asy6/Captura_de_tela_de_2017_10_24_23_37_46.png)
