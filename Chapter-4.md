# Chapter 4 - Rails-flavored Ruby
## Section 4.2.2 - Strings
1 - Assign variables city and state to your current city and state of residence. (If residing outside the U.S., substitute the analogous quantities.)  
>`city = "Guarapuava"`  
`state = "PR"  `

2 - Using interpolation, print (using puts) a string consisting of the city and state separated by a comma and as space, as in “Los Angeles, CA”.
>`puts "#{city}, #{state}"`  
  
3 - Repeat the previous exercise but with the city and state separated by a tab character.  
>`puts "#{city}\t#{state}"`  
  
4 - What is the result if you replace double quotes with single quotes in the previous exercise?  
>The interpolation not happens and all text is displayed

## Section 4.2.3 - Objects and message passing
1 - What is the length of the string “racecar”?  
>7

2 - Confirm using the reverse method that the string in the previous exercise is the same when its letters are reversed.
>`"racecar".reverse`  
`"racecar"`

3 - Assign the string “racecar” to the variable s. Confirm using the comparison operator == that s and s.reverse are equal.  
>`s = "racecar"`  
`if s == s.reverse`  
`puts "The strings are equals"`  
`end`  
`"The strings are equals"`  

4 - What is the result of running the code shown in Listing 4.9? How does it change if you reassign the variable s to the string “onomatopoeia”? Hint: Use up-arrow to retrieve and edit previous commands.  
>With s = "racecar"  
`puts "It's a palindrome!" if s == s.reverse`  
`"It's a palindrome!"`  
`nil`  
  
>With s = "onomatopoeia"  
`puts "It's a palindrome!" if s == s.reverse`  
`nill`  


## Section 4.2.4 - Method definitions
1 - By replacing FILL_IN with the appropriate comparison test shown in Listing 4.10, define a method for testing palindromes. Hint: Use the comparison shown in Listing 4.9.  
>  

2 - By running your palindrome tester on “racecar” and “onomatopoeia”, confirm that the first is a palindrome and the second isn’t.
>  

3 - By calling the nil? method on palindrome_tester("racecar"), confirm that its return value is nil (i.e., calling nil? on the result of the method should return true). This is because the code in Listing 4.10 prints its responses instead of returning them.
>  

## Section 4.3.1 - Arrays and ranges
1 - Assign a to be to the result of splitting the string “A man, a plan, a canal, Panama” on comma-space.
Assign s to the string resulting from joining a on nothing.
>
  
2 - Split s on whitespace and rejoin on nothing.
>
  
3 - Use the palindrome test from Listing 4.10 to confirm that the resulting string s is not a palindrome by the current definition. Using the downcase method, show that s.downcase is a palindrome.
>  

4 - What is the result of selecting element 7 from the range of letters a through z? What about the same range reversed? Hint: In both cases you will have to convert the range to an array. 
>  

## Section 4.3.2 - Blocks
1 - Using the range 0..16, print out the first 17 powers of 2.  
>  

2 - Define a method called yeller that takes in an array of characters and returns a string with an ALLCAPS version of the input. Verify that yeller([’o’, ’l’, ’d’]) returns "OLD". Hint: Combine map, upcase, and join.  
>  

3 - Define a method called random_subdomain that returns a randomly generated string of eight letters.  
>  

4 - By replacing the question marks in Listing 4.12 with the appropriate methods, combine split, shuffle, and join to write a function that shuffles the letters in a given string.  

## Section 4.3.3 - Hashes and symbols
1 - Define a hash with the keys ’one’, ’two’, and ’three’, and the values ’uno’, ’dos’, and ’tres’. Iterate over the hash, and for each key/value pair print out "’#{key}’ in Spanish is ’#{value}’".
>

2 - Create three hashes called person1, person2, and person3, with first and last names under the keys :first and :last. Then create a params hash so that params[:father] is person1, params[:mother] is person2, and params[:child] is person3. Verify that, for example, params[:father][:first] has the right value.  
>  

3 - Define a hash with symbol keys corresponding to name, email, and a “password digest”, and values equal to your name, your email address, and a random string of 16 lower-case letters.  
> 

4 - Find an online version of the Ruby API and read about the Hash method merge. What is the value of the following expression? 
>   ``{ "a" => 100, "b" => 200 }.merge({ "b" => 300 })``

## Section 4.4.1 - Constructors
1 - What is the literal constructor for the range of integers from 1 to 10?
>

2 - What is the constructor using the Range class and the new method? Hint: new takes two arguments in this context.  
>  

3 - Confirm using the == operator that the literal and named constructors from the previous two exercises are identical. 
>  

## Section 4.4.2 - Class inheritance
1 - What is the class hierarchy for a range? For a hash? For a symbol?  
>  

2 - Confirm that the method shown in Listing 4.15 works even if we replace self.reverse with just reverse.  
>  

## Section 4.4.3 - Modifying built-in classes
1 - Verify that “racecar” is a palindrome and “onomatopoeia” is not. What about the name of the South Indian language “Malayalam”? Hint: Downcase it first.  
>  

2 - Using Listing 4.16 as a guide, add a shuffle method to the String class. Hint: Refer to Listing 4.12.
Verify that Listing 4.16 works even if you remove self..   
>  

## Section 4.4.4 - A controller class
1 - By running the Rails console in the toy app’s directory from Chapter 2, confirm that you can create a user object using User.new.  
>  

2 - Determine the class hierarchy of the user object.  
>  

## Section 4.4.5 - A user class
1 - In the example User class, change from name to separate first and last name attributes, and then add a method called full_name that returns the first and last names separated by a space. Use it to replace the use of name in the formatted email method.  
>  

2 - Add a method called alphabetical_name that returns the last name and first name separated by comma-space.  
>  

3 - Verify that full_name.split is the same as alphabetical_name.split(’, ’).reverse.  
>  
