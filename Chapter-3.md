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