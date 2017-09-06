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
>  `if s == s.reverse`

2 - By running your palindrome tester on “racecar” and “onomatopoeia”, confirm that the first is a palindrome and the second isn’t.
>  ![](https://image.ibb.co/eRWSPF/Captura_de_tela_de_2017_09_03_11_49_24.png)

3 - By calling the nil? method on palindrome_tester("racecar"), confirm that its return value is nil (i.e., calling nil? on the result of the method should return true). This is because the code in Listing 4.10 prints its responses instead of returning them.
> `palindrome_tester("racecar").nil?`  
`it's a palindrome!`  
`true`  

## Section 4.3.1 - Arrays and ranges
1 - Assign a to be to the result of splitting the string “A man, a plan, a canal, Panama” on comma-space.  
`a = "A man, a plan, a canal, Panama".split(", ")`  
`=> ["A man", "a plan", "a canal", "Panama"]`  

2 - Assign s to the string resulting from joining a on nothing.  
>`>> s = a.join`  
`=> "Amana plana canalPanama"`  

2 - Split s on whitespace and rejoin on nothing. Use the palindrome test from Listing 4.10 to confirm that the resulting string s is not a palindrome by the current definition. Using the downcase method, show that s.downcase is a palindrome.
>`s.split(' ')`  
`=> ["A", "mana", "plana", "canalPanama"]`  
s.join  
=> "AmanaplanacanalPanama"  
  
3 - Use the palindrome test from Listing 4.10 to confirm that the resulting string s is not a palindrome by the current definition. Using the downcase method, show that s.downcase is a palindrome.
>`>> palindrome_tester(s)`  
`It's not a palindrome!`  
`=> nil`  
`>> palindrome_tester(s.downcase)`  
`It's a palindrome!`  
`=> nil`  
`>> `  

4 - What is the result of selecting element 7 from the range of letters a through z? What about the same range reversed? Hint: In both cases you will have to convert the range to an array. 
>  `a = ('a'..'z').to_a`  
`a[7]`  
`=> "h"`  
`a.reverse[7]`  
`=> "s"`

## Section 4.3.2 - Blocks
1 - Using the range 0..16, print out the first 17 powers of 2.  
>  `(0..17).map {|i| 2**i}`

2 - Define a method called yeller that takes in an array of characters and returns a string with an ALLCAPS version of the input. Verify that yeller([’o’, ’l’, ’d’]) returns "OLD". Hint: Combine map, upcase, and join.  
> `def yeller(a)`  
`a = a.map(&:upcase).join`  
`return a`
`end`  
`=> :yeller`  
`yeller(['o','l','d'])`  
`=> "OLD"`  


3 - Define a method called random_subdomain that returns a randomly generated string of eight letters.  
>`def random_subdomain`  
`rnd_str = (('a'..'z').to_a.shuffle)[0..7].join`  
return `rnd_str`  
`end`  
`:random_subdomain`  
`random_subdomain`  
`"bhduneis"`  

4 - By replacing the question marks in Listing 4.12 with the appropriate methods, combine split, shuffle, and join to write a function that shuffles the letters in a given string.  
>`def string_shuffle(s)`  
`s.split('').shuffle.join`  
`end`
`:string_shuffle`  
`string_shuffle("foobar")`  
`"obarfo"`  

## Section 4.3.3 - Hashes and symbols
1 - Define a hash with the keys ’one’, ’two’, and ’three’, and the values ’uno’, ’dos’, and ’tres’. Iterate over the hash, and for each key/value pair print out "’#{key}’ in Spanish is ’#{value}’".
> `hash = {one: "uno", two: "dos", three: "tres"}`  
`hash.each do |key, value|`  
`puts "'#{key}' in Spanish is '#{value}'."`  
`end`  

2 - Create three hashes called person1, person2, and person3, with first and last names under the keys :first and :last. Then create a params hash so that params[:father] is person1, params[:mother] is person2, and params[:child] is person3. Verify that, for example, params[:father][:first] has the right value.  
>  `person1 = {:first => "Hank", :last => "Moody"}`  
`=> {:first=>"Hank", :last=>"Moody"}`  
`person2 = {:first => "Gemma", :last => "Teller"}`  
`=> {:first=>"Gemma", :last=>"Teller"}`  
`person3 = {:first => "Elliot", :last => "Alderson"}`  
`=> {:first=>"Elliot", :last=>"Alderson"}`  
`params = {:father => person1, :mother => person2, :child => person3}`  
`=> {:father=>{:first=>"Hank", :last=>"Moody"}, :mother=>{:first=>"Gemma", :last=>"Teller"}, :child=>{:first=>"Elliot", :last=>"Alderson"}}`  
`params[:father][:first]`  
`=> "Hank"`  

3 - Define a hash with symbol keys corresponding to name, email, and a “password digest”, and values equal to your name, your email address, and a random string of 16 lower-case letters.  
> `user = { :name => "Dexter", :email => "dexter@lamorgue.com", :password_digest => (('a'..'z').to_a.shuffle)[0..15].join }`  
`=> {:name=>"Dexter", :email=>"dexter@lamorgue.com", :password_digest=>"uzcdxlfimqaprost"}`

4 - Find an online version of the Ruby API and read about the Hash method merge. What is the value of the following expression? `{ "a" => 100, "b" => 200 }.merge({ "b" => 300 })`  
>    `{"a" => 100, "b" => 300}`    
## Section 4.4.1 - Constructors
1 - What is the literal constructor for the range of integers from 1 to 10?
> `literal_cnstrct_range = (1..10)`  
`=> 1..10`  

2 - What is the constructor using the Range class and the new method? Hint: new takes two arguments in this context.  
> `range = Range.new(1,10)`  
`=> 1..10`  

3 - Confirm using the == operator that the literal and named constructors from the previous two exercises are identical.  
> `literal_cnstrct_range == range`  
> `=> true`  

## Section 4.4.2 - Class inheritance
1 - What is the class hierarchy for a range? For a hash? For a symbol?  
>  Range [Class > Module > Object > BasicObject]  
hash [Integer > Numeric > Object > BasicObject]  
symbol [Class > Module > Object > BasicObject]

2 - Confirm that the method shown in Listing 4.15 works even if we replace self.reverse with just reverse.  
> `>> class Word < String`  
`>> def palindrome?`  
`>> self == reverse`  
`>> end`  
`>> end`  
`=> :palindrome?`  
`>> s = Word.new("level")`  
`=> "level"`  
`>> s.palindrome?`  
`=> true`  
It Work's!

## Section 4.4.3 - Modifying built-in classes
1 - Verify that “racecar” is a palindrome and “onomatopoeia” is not. What about the name of the South Indian language “Malayalam”? Hint: Downcase it first.  
> `?> class String`  
`>> def palindrome?`  
`>> self == reverse`  
`>> end`  
`>> end`  
`=> :palindrome?`  
`>> "racecar".palindrome?`  
`=> true`  
`>> "onomatopoeia".palindrome?`  
`=> false`  
`>> "Malayalam".downcase.palindrome?`  
`=> true`  
 

2 - Using Listing 4.16 as a guide, add a shuffle method to the String class. Hint: Refer to Listing 4.12.
Verify that Listing 4.16 works even if you remove self.  
>  `self.split('').shuffle.join`  

## Section 4.4.4 - A controller class
1 - By running the Rails console in the toy app’s directory from Chapter 2, confirm that you can create a user object using User.new.  
> `>> User.new`  
`=> #<User id: nil, name: nil, email: nil, created_at: nil, updated_at: nil>`  


2 - Determine the class hierarchy of the user object.  
> `>> user.class`  
`=> User(id: integer, name: string, email: string, created_at: datetime, updated_at: datetime)`  
`>> user.class.superclass`  
`=> ApplicationRecord(abstract)`  
`>> user.class.superclass.superclass`  
`=> ActiveRecord::Base`  
`>> user.class.superclass.superclass.superclass`  
`=> Object`  
`>> user.class.superclass.superclass.superclass.superclass`  
`=> BasicObject`  
`>> user.class.superclass.superclass.superclass.superclass.superclass`  

## Section 4.4.5 - A user class
1 - In the example User class, change from name to separate first and last name attributes, and then add a method called full_name that returns the first and last names separated by a space. Use it to replace the use of name in the formatted email method.  
> `class User`  
  `attr_accessor :first_name, :last_name, :email`  
  `def initialize(attributes = {})`  
    `@first_name  = attributes[:first_name]`  
    `@last_name  = attributes[:last_name]`  
    `@email = attributes[:email]`  
  `end`  

> `def formatted_email`  
    `"#{full_name} <#{@email}>"`  
  `end`  

> `def full_name`  
  	`"#{@first_name} #{@last_name}"`  
  `end`  
`end`  

2 - Add a method called alphabetical_name that returns the last name and first name separated by comma-space.  
> `def alphabetical_name`  
`"#{@last_name}, #{@first_name}`  
`end`  

3 - Verify that full_name.split is the same as alphabetical_name.split(’, ’).reverse.  
> `>> example.full_name.split`  
`=> ["Robson", "Barbosa"]`  
`>> example.alphabetical_name.split(', ').reverse`  
`=> ["Robson", "Barbosa"]`  
`>> example.full_name.split == example.alphabetical_name.split(', ').reverse`  
`=> true`  
 
