# Chapter 9 - Advanced login
## Section 9.1.1 - Remember token and digest
1 - In the console, assign user to the first user in the database, and verify by calling it directly that the remember method works. How do remember_token and remember_digest compare?  
> `>> @user.remember`  
   `(0.1ms)  begin transaction`  
  `SQL (0.3ms)  UPDATE "users" SET "updated_at" = ?, "remember_digest" = ? WHERE "users"."id" = ?  [["updated_at", "2017-10-08 22:53:44.492916"], ["remember_digest", "a0KBITHN94HP47q70wPSMI./YCEfbfyGkIbEq5nugH335607jM2GFC"], ["id", 1]]`  
   `(91.7ms)  commit transaction`  
`=> true`  
> The remember_token attribute is encrypted by the digest method and updated as remember_digest.

2 - In Listing 9.3, we defined the new token and digest class methods by explicitly prefixing them with User. This works fine and, because they are actually called using User.new_token and User.digest, it is probably the clearest way to define them. But there are two perhaps more idiomatically correct ways to define class methods, one slightly confusing and one extremely confusing. By running the test suite, verify that the implementations in Listing 9.4 (slightly confusing) and Listing 9.5 (extremely confusing) are correct. (Note that, in the context of Listing 9.4 and Listing 9.5, self is the User class, whereas the other uses of self in the User model refer to a user object instance. This is part of what makes them confusing.)  
> Both lists works and testing green. 

## Section 9.1.2 - Login with remembering
1 - By finding the cookie in your local browser, verify that a remember token and encrypted user id are present after logging in.  
> ![](https://image.ibb.co/kQdMab/Captura_de_tela_de_2017_10_08_20_53_37.png)

2 - At the console, verify directly that the authenticated? method defined in Listing 9.6 works correctly.   
> ![](https://image.ibb.co/nJDjTw/Captura_de_tela_de_2017_10_08_21_54_05.png)

## Section 9.1.3 - Forgetting users
1 - After logging out, verify that the corresponding cookies have been removed from your browser.   
> Cookies are no longer present.

## Section 9.1.4 - Two subtle bugs
1 - Comment out the fix in Listing 9.16 and then verify that the first subtle bug is present by opening two logged-in tabs, logging out in one, and then clicking “Log out” link in the other.  
> Can not log out.

2 - Comment out the fix in Listing 9.19 and verify that the second subtle bug is present by logging out in one browser and closing and opening the second browser.  
> After log out in first browser, close and then open another browser, the error "BCrypt :: Errors :: InvalidHash in StaticPages # home" appears.

3 - Uncomment the fixes and confirm that the test suite goes from red to green.   
> GREEN  
`Finished in 0.691723s, 33.2503 runs/s, 89.6313 assertions/s.`  
`23 runs, 62 assertions, 0 failures, 0 errors, 0 skips`  

## Section 9.2 - “Remember me” checkbox
1 - By inspecting your browser’s cookies directly, verify that the “remember me” checkbox is having its intended effect.  
> When the checkbox is checked, i can view the cookie.

2 - At the console, invent examples showing both possible behaviors of the ternary operator (Box 9.2).   
> `>> a = true  ? 'a' : 'b' #=> "a"`  
`=> "a"`  

## Section 9.3.1 - Testing the “remember me” box
1 - As mentioned above, the application currently doesn’t have any way to access the virtual remember_token attribute in the integration test in Listing 9.25. It is possible, though, using a special test method called assigns. Inside a test, you can access instance variables defined in the controller by using assigns with the corresponding symbol. For example, if the create action defines an @user variable, we can access it in the test using assigns(:user). Right now, the Sessions controller create action defines a normal (non-instance) variable called user, but if we change it to an instance variable we can test that cookies correctly contains the user’s remember token. By filling in the missing elements in Listing 9.27 and Listing 9.28 (indicated with question marks ? and FILL_IN), complete this improved test of the “remember me” checkbox.   
> change `user` to `@user`

> `assert_equal assigns[:user].remember_token, cookies['remember_token']`

## Section 9.3.2 - Testing the remember branch
1 - Verify by removing the authenticated? expression in Listing 9.33 that the second test in Listing 9.31 fails, thereby confirming that it tests the right thing.  
> `bin/rails test test/helpers/sessions_helper_test.rb:15`  
`..............`  
`Finished in 0.700205s, 38.5601 runs/s, 97.1144 assertions/s.`  
`27 runs, 68 assertions, 1 failures, 0 errors, 0 skips`  

> `Finished in 0.696363s, 38.7729 runs/s, 97.6502 assertions/s.`  
`27 runs, 68 assertions, 0 failures, 0 errors, 0 skips`



