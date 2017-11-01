# Chapter 12 - Password reset
## Section 12.1.1 - Password resets controller
1 - Verify that the test suite is still green.
> GREEN  

> `Finished in 5.198564s, 7.8868 runs/s, 33.0861 assertions/s.`  
`41 runs, 172 assertions, 0 failures, 0 errors, 0 skips`


2 - Why does Table 12.1 list the _url form of the edit named route instead of the _path form? Hint: The answer is the same as for the similar account activations exercise (Section 11.1.1.1). 
> Because _url provide an absolute path, they be used when providing links for external use.

## Section 12.1.2 - New password resets
1 - Why does the form_for in Listing 12.4 use :password_reset instead of @password_reset? 
> Does not reference the database, used only for the form.

## Section 12.1.3 - Password reset create action
1 - Submit a valid email address to the form shown in Figure 12.6. What error message do you get?
> ![](https://image.ibb.co/e03pi6/Captura_de_tela_de_2017_10_30_22_02_32.png)

2 - Confirm at the console that the user in the previous exercise has valid reset_digest and reset_sent_at attributes, despite the error. What are the attribute values? 
> `user = User.find_by(email: "example@railstutorial.org")`  
  `User Load (0.2ms)  SELECT  "users".* FROM "users" WHERE "users"."email" = ? LIMIT ?  [["email", "example@railstutorial.org"], ["LIMIT", 1]]`  
`=> #<User id: 1, name: "Example User", email: "example@railstutorial.org", created_at: "2017-10-22 20:20:16", updated_at: "2017-10-31 00:02:21", password_digest: "a0$vRgyfN1Lj4ARsnmiXj970.ddIfMlF6PvuU1ixeQmJxV...", remember_digest: nil, admin: true, activation_digest: "a0$OEuE4oM7bRObG8Bl/IOoDOAoJkonld6vFKsDWKBaxO3...", activated: true, activated_at: "2017-10-22 20:20:15", reset_digest: "a0$xm4GfvZlF9C7aJm52lKttOXePYJF9A.eoLjE7UdmOH8...", reset_sent_at: "2017-10-31 00:02:21">`  
`>> user.reset_digest`  
`=> "a0$xm4GfvZlF9C7aJm52lKttOXePYJF9A.eoLjE7UdmOH89WCcqhElSe"`  
`>> user.reset_sent_at`  
`=> Tue, 31 Oct 2017 00:02:21 UTC +00:00`  

## Section 12.2.1 - Password reset mailer and templates
1 - Preview the email templates in your browser. What do the Date fields read for your previews?
> ![](https://image.ibb.co/hyRdRR/Captura_de_tela_de_2017_10_30_22_22_08.png)

> The date is fetched by the current date.

2 - Submit a valid email address to the new password reset form. What is the content of the generated email in the server log?
> `Sent mail to example@railstutorial.org (6.1ms)`  
`Date: Mon, 30 Oct 2017 22:20:00 -0200`  
`From: noreply@example.com`  
`To: example@railstutorial.org`  
`Message-ID: <59f7c1b0926f8_2f82123b6ac25d0@dev.mail>`  
`Subject: Password reset`  
`Mime-Version: 1.0`  
`Content-Type: multipart/alternative;`  
 `boundary="--==_mimepart_59f7c1b0913fb_2f82123b6ac24e9";`  
 `charset=UTF-8`  
`Content-Transfer-Encoding: 7bit`  
`----==_mimepart_59f7c1b0913fb_2f82123b6ac24e9`  
`Content-Type: text/plain;`  
 `charset=UTF-8`  
`Content-Transfer-Encoding: 7bit`  
`To reset your password click the link below:`  
`http://localhost:3000/password_resets/8jgt4X621VUOTN8AmZmHhA/edit?email=example%40railstutorial.org`  
`This link will expire in two hours.`  
`If you did not request your password to be reset, please ignore this email and`  
`your password will stay as it is.`  
`----==_mimepart_59f7c1b0913fb_2f82123b6ac24e9`  
`Content-Type: text/html;`  
 `charset=UTF-8`  
`Content-Transfer-Encoding: 7bit`  
`<!DOCTYPE html>`  
`<html>`  
  `<head>`  
    `<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />`  
    `<style>`  
      `/* Email styles need to be inline */`  
    `</style>`  
  `</head>`  
  `<body>`  
    `<h1>Password reset</h1>`  
`<p>To reset your password click the link below:</p>`  
`<a href="http://localhost:3000/password_resets/8jgt4X621VUOTN8AmZmHhA/edit?email=example%40railstutorial.org">Reset password</a>`  
`<p>This link will expire in two hours.</p>`  
`<p>`  
`If you did not request your password to be reset, please ignore this email and`  
`your password will stay as it is.`  
`</p>`  
  `</body>`  
`</html>`  


3 - At the console, find the user object corresponding to the email address from the previous exercise and verify that it has valid reset_digest and reset_sent_at attributes. 
> `user = User.find_by(email: "example@railstutorial.org")`  
  `User Load (1.5ms)  SELECT  "users".* FROM "users" WHERE "users"."email" = ? LIMIT ?  [["email", "example@railstutorial.org"], ["LIMIT", 1]]`  
`=> #<User id: 1, name: "Example User", email: "example@railstutorial.org", created_at: "2017-10-22 20:20:16", updated_at: "2017-10-31 00:20:00", password_digest: "a0$vRgyfN1Lj4ARsnmiXj970.ddIfMlF6PvuU1ixeQmJxV...", remember_digest: nil, admin: true, activation_digest: "a0$OEuE4oM7bRObG8Bl/IOoDOAoJkonld6vFKsDWKBaxO3...", activated: true, activated_at: "2017-10-22 20:20:15", reset_digest: "a0$PfMxymYe4cEHrayFpYk3teamuoJ75pA518XLDk.Fjug...", reset_sent_at: "2017-10-31 00:20:00">`  
`>> user.reset_digest`  
`=> "a0$PfMxymYe4cEHrayFpYk3teamuoJ75pA518XLDk.FjugFiPW4IzTwq"`  
`>> user.reset_sent_at`  
`=> Tue, 31 Oct 2017 00:20:00 UTC +00:00`  

## Section 12.2.2 - Email tests
1 - Run just the mailer tests. Are they green?
> GREEN  
`rails t test/mailers/`  
`Running via Spring preloader in process 14775`  
`Run options: --seed 52156`  
`# Running:`  
`..`  
`Finished in 0.593795s, 3.3682 runs/s, 26.9453 assertions/s.`  
`2 runs, 16 assertions, 0 failures, 0 errors, 0 skips`  


2 - Confirm that the test goes red if you remove the second call to CGI.escape in Listing 12.12. 
> `Failure:`  
`UserMailerTest#test_password_reset [/home/tnks/workspace/sample_app/test/mailers/user_mailer_test.rb:28]:`  
`Expected /michael@example\.com/ to match # encoding: US-ASCII`  
`"\r\n----==_mimepart_59f7c7737f765_3aa01054f5077616\r\nContent-Type: text/plain;\r\n charset=UTF-8\r\nContent-Transfer-Encoding: 7bit\r\n\r\nTo reset your password click the link below:\r\n\r\nhttp://localhost:3000/password_resets/y228JkciqZ38qKgfyYOjYQ/edit?email=michael%40example.com\r\n\r\nThis link will expire in two hours.\r\n\r\nIf you did not request your password to be reset, please ignore this email and\r\nyour password will stay as it is.\r\n\r\n----==_mimepart_59f7c7737f765_3aa01054f5077616\r\nContent-Type: text/html;\r\n charset=UTF-8\r\nContent-Transfer-Encoding: 7bit\r\n\r\n<!DOCTYPE html>\r\n<html>\r\n  <head>\r\n    <meta http-equiv=\"Content-Type\" content=\"text/html; charset=utf-8\" />\r\n    <style>\r\n      /* Email styles need to be inline */\r\n    </style>\r\n  </head>\r\n\r\n  <body>\r\n    <h1>Password reset</h1>\r\n\r\n<p>To reset your password click the link below:</p>\r\n\r\n<a href=\"http://localhost:3000/password_resets/y228JkciqZ38qKgfyYOjYQ/edit?email=michael%40example.com\">Reset password</a>\r\n\r\n<p>This link will expire in two hours.</p>\r\n\r\n<p>\r\nIf you did not request your password to be reset, please ignore this email and\r\nyour password will stay as it is.\r\n</p>\r\n  </body>\r\n</html>\r\n\r\n----==_mimepart_59f7c7737f765_3aa01054f5077616--\r\n".`  
`bin/rails test test/mailers/user_mailer_test.rb:20`  
`Finished in 0.580134s, 3.4475 runs/s, 27.5799 assertions/s.`  
`2 runs, 16 assertions, 1 failures, 0 errors, 0 skips`  

## Section 12.3.1 - Reset edit action
1 - Follow the link in the email from the server log in Section 12.2.1.1. Does it properly render the form as shown in Figure 12.11?
> YES
![](https://image.ibb.co/nCQV6R/Captura_de_tela_de_2017_10_30_22_55_29.png)

2 - What happens if you submit the form from the previous exercise? 
> ![](https://image.ibb.co/fgG3RR/Captura_de_tela_de_2017_10_30_22_56_54.png)

## Section 12.3.2 - Updating the reset
1 - Follow the email link from Section 12.2.1.1 again and submit mismatched passwords to the form. What is the error message?
> ![](https://image.ibb.co/i7wv6R/Captura_de_tela_de_2017_10_30_23_11_41.png)

2 - In the console, find the user belonging to the email link, and retrieve the value of the password_digest attribute. Now submit valid matching passwords to the form shown in Figure 12.12. Did the submission appear to work? How did it affect the value of password_digest? Hint: Use user.reload to retrieve the new value. 
> ![](https://image.ibb.co/kWqBfm/Captura_de_tela_de_2017_10_30_23_14_12.png)
`>> user.password_digest`  
`=> "a0$Er3FuTeP8j72L6h1MP2BHuwqI/CurBoxTarw/p2McknwOKrFpjcga"`  
`>> user.reload`  
  `User Load (0.6ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]`  
`=> #<User id: 1, name: "Example User", email: "example@railstutorial.org", created_at: "2017-10-22 20:20:16", updated_at: "2017-10-31 01:20:18", password_digest: "a0LsDaCHfEvfi4YrOkdLfmOrHQ8HEol28US9903uiRjt...", remember_digest: nil, admin: true, activation_digest: "a0$OEuE4oM7bRObG8Bl/IOoDOAoJkonld6vFKsDWKBaxO3...", activated: true, activated_at: "2017-10-22 20:20:15", reset_digest: "a0$PfMxymYe4cEHrayFpYk3teamuoJ75pA518XLDk.Fjug...", reset_sent_at: "2017-10-31 00:20:00">`  
`>> user.password_digest`  
`=> "a0LsDaCHfEvfi4YrOkdLfmOrHQ8HEol28US9903uiRjtyPus1.SopW"`  

> It work's, the password_digest change.

## Section 12.3.3 - Password reset test
1 - In Listing 12.6, the create_reset_digest method makes two calls to update_attribute, each of which requires a separate database operation. By filling in the template shown in Listing 12.20, replace the two update_attribute calls with a single call to update_columns, which hits the database only once. After making the changes, verify that the test suite is still green. (For convenience, Listing 12.20 includes the results of solving the exercise in Listing 11.39.)
> `update_columns(reset_digest:  User.digest(reset_token), reset_sent_at: Time.zone.now)`

> `Finished in 1.757534s, 24.4661 runs/s, 112.0889 assertions/s.`  
`43 runs, 197 assertions, 0 failures, 0 errors, 0 skips`

2 - Write an integration test for the expired password reset branch in Listing 12.16 by filling in the template shown in Listing 12.21. (This code introduces response.body, which returns the full HTML body of the page.) There are many ways to test for the result of an expiration, but the method suggested by Listing 12.21 is to (case-insensitively) check that the response body includes the word “expired”.
> `assert_match /expired/i, response.body`

> `Finished in 1.779879s, 24.7208 runs/s, 112.3672 assertions/s.`  
`44 runs, 200 assertions, 0 failures, 0 errors, 0 skips`

3 - Expiring password resets after a couple of hours is a nice security precaution, but there is an even more secure solution for cases where a public computer is used. The reason is that the password reset link remains active for 2 hours and can be used even if logged out. If a user reset their password from a public machine, anyone could press the back button and change the password (and get logged in to the site). To fix this, add the code shown in Listing 12.22 to clear the reset digest on successful password update.
> `@user.update_attribute(:reset_digest, nil)`

4 - Add a line to Listing 12.18 to test for the clearing of the reset digest in the previous exercise. Hint: Combine assert_nil (first seen in Listing 9.25) with user.reload (Listing 11.33) to test the reset_digest attribute directly. 
> `user.reload`  
`assert_nil user.reset_digest    `

> `Finished in 1.685459s, 26.1057 runs/s, 119.2554 assertions/s.`  
`44 runs, 201 assertions, 0 failures, 0 errors, 0 skips`

## Section 12.4 - Email in production (take two)
1 - Sign up for a new account in production. Did you get the email?
> ![](https://image.ibb.co/gFcLaw/Captura_de_tela_de_2017_10_31_22_38_36.png)

2 - Click on the link in the activation email to confirm that it works. What is the corresponding entry in the server log? Hint: Run heroku logs at the command line.
> ![](https://image.ibb.co/idtAaw/Captura_de_tela_de_2017_10_31_22_43_54.png)

> `SQL (2.7ms)  UPDATE "users" SET "activated" = 't', "activated_at" = '2017-11-01 00:40:11.597944' WHERE "users"."id" =   [["id", 103]]`

3 - Are you able to successfully update your password? 
> ![](https://image.ibb.co/hLmfaw/Captura_de_tela_de_2017_10_31_22_49_15.png)
> ![](https://image.ibb.co/iwZ0aw/Captura_de_tela_de_2017_10_31_22_48_25.png)