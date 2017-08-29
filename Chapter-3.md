# Chapter 3 - Mostly static pages
## Section 3.1 - Sample app setup

1 - Confirm that Bitbucket renders the Markdown for the README in Listing 3.3 as HTML.  
> A: ![source-code](https://image.ibb.co/eABEgk/Captura_de_tela_de_2017_08_28_23_28_34.png)

2 - By visiting the root route on the production server, verify that the deployment to Heroku succeeded.
> A: ![heroku-root](https://image.ibb.co/cu1uE5/Captura_de_tela_de_2017_08_28_23_23_37.png)  

## Section 3.2.1 - Generate static pages
1 - Generate a controller called Foo with actions bar and baz.  
> ``A: rails generate controller Foo bar baz``  

2 - By applying the techniques described in Box 3.1, destroy the Foo controller and its associated actions.  
> A: rails destroy controller Foo bar baz

## Section 3.4.2 - Adding pages titles (Green)
1 - You may have noticed some repetition in the Static Pages controller test (Listing 3.24). In particular, the base title, “Ruby on Rails Tutorial Sample App”, is the same for every title test. Using the special function setup, which is automatically run before every test, verify that the tests in Listing 3.30 are still green. (Listing 3.30 uses an instance variable, seen briefly in Section 2.2.2 and covered further in Section 4.4.5, combined with string interpolation, which is covered further in Section 4.2.2.)  
> A: After interpolation that test are still green.  

## Section 3.4.3 - Layouts and Embedded Ruby (Refactor)
1 - Make a Contact page for the sample app.17 Following the model in Listing 3.15, first write a test for the existence of a page at the URL /static_pages/contact by testing for the title “Contact | Ruby on Rails Tutorial Sample App”. Get your test to pass by following the same steps as when making the About page in Section 3.3.3, including filling the Contact page with the content from Listing 3.40.   
> A: ![test](https://image.ibb.co/hpKPGk/Captura_de_tela_de_2017_08_29_17_18_46.png)  

## Section - 3.4.4 Setting the root route  
1 - Adding the root route in Listing 3.41 leads to the creation of a Rails helper called root_url (in analogy with helpers like static_pages_home_url). By filling in the code marked FILL_IN in Listing 3.42, write a test for the root route.  
`test "should get root" do`  
  	`get root_url`  
    `assert_response :success`  
  `end`  

2 - Due to the code in Listing 3.41, the test in the previous exercise is already green. In such a case, it’s harder to be confident that we’re actually testing what we think we’re testing, so modify the code in Listing 3.41 by commenting out the root route to get to red (Listing 3.43). (We’ll talk more about Ruby comments in Section 4.2.1.) Then uncomment it (thereby restoring the original Listing 3.41) and verify that you get back to green.  
> A:   Without root route:  

`Finished in 0.373014s, 13.4043 runs/s, 21.4469 assertions/s.`
`5 runs, 8 assertions, 0 failures, 1 errors, 0 skips`  
  
> with root route:  

`Finished in 0.347177s, 14.4019 runs/s, 25.9234 assertions/s.`  
`5 runs, 9 assertions, 0 failures, 0 errors, 0 skips`   

