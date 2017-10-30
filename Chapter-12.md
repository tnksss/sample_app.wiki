# Chapter 12 - Password reset
## Section 12.1.1 - Password resets controller
1 - Verify that the test suite is still green.
> 

2 - Why does Table 12.1 list the _url form of the edit named route instead of the _path form? Hint: The answer is the same as for the similar account activations exercise (Section 11.1.1.1). 
>

## Section 12.1.2 - New password resets
1 - Why does the form_for in Listing 12.4 use :password_reset instead of @password_reset? 
>

## Section 12.1.3 - Password reset create action
1 - Submit a valid email address to the form shown in Figure 12.6. What error message do you get?
>

2 - Confirm at the console that the user in the previous exercise has valid reset_digest and reset_sent_at attributes, despite the error. What are the attribute values? 
>

## Section 12.2.1 - Password reset mailer and templates
1 - Preview the email templates in your browser. What do the Date fields read for your previews?
>

2 - Submit a valid email address to the new password reset form. What is the content of the generated email in the server log?
>

3 - At the console, find the user object corresponding to the email address from the previous exercise and verify that it has valid reset_digest and reset_sent_at attributes. 
>

## Section 12.2.2 - Email tests
1 - Run just the mailer tests. Are they green?
>

2 - Confirm that the test goes red if you remove the second call to CGI.escape in Listing 12.12. 
>

## Section 12.3.1 - Reset edit action
1 - Follow the link in the email from the server log in Section 12.2.1.1. Does it properly render the form as shown in Figure 12.11?
>

2 - What happens if you submit the form from the previous exercise? 
>

## Section 12.3.2 - Updating the reset
1 - Follow the email link from Section 12.2.1.1 again and submit mismatched passwords to the form. What is the error message?
>

2 - In the console, find the user belonging to the email link, and retrieve the value of the password_digest attribute. Now submit valid matching passwords to the form shown in Figure 12.12. Did the submission appear to work? How did it affect the value of password_digest? Hint: Use user.reload to retrieve the new value. 
>

## Section 12.3.3 - Password reset test
1 - In Listing 12.6, the create_reset_digest method makes two calls to update_attribute, each of which requires a separate database operation. By filling in the template shown in Listing 12.20, replace the two update_attribute calls with a single call to update_columns, which hits the database only once. After making the changes, verify that the test suite is still green. (For convenience, Listing 12.20 includes the results of solving the exercise in Listing 11.39.)
>

2 - Write an integration test for the expired password reset branch in Listing 12.16 by filling in the template shown in Listing 12.21. (This code introduces response.body, which returns the full HTML body of the page.) There are many ways to test for the result of an expiration, but the method suggested by Listing 12.21 is to (case-insensitively) check that the response body includes the word “expired”.
>

3 - Expiring password resets after a couple of hours is a nice security precaution, but there is an even more secure solution for cases where a public computer is used. The reason is that the password reset link remains active for 2 hours and can be used even if logged out. If a user reset their password from a public machine, anyone could press the back button and change the password (and get logged in to the site). To fix this, add the code shown in Listing 12.22 to clear the reset digest on successful password update.
>

4 - Add a line to Listing 12.18 to test for the clearing of the reset digest in the previous exercise. Hint: Combine assert_nil (first seen in Listing 9.25) with user.reload (Listing 11.33) to test the reset_digest attribute directly. 
>

## Section 12.4 - Email in production (take two)
1 - Sign up for a new account in production. Did you get the email?
> 

2 - Click on the link in the activation email to confirm that it works. What is the corresponding entry in the server log? Hint: Run heroku logs at the command line.
>

3 - Are you able to successfully update your password? 
>