# Chapter 6 - Modeling users
## Section 6.1.1 - Database migrations
1 - Rails uses a file called schema.rb in the db/ directory to keep track of the structure of the database (called the schema, hence the filename). Examine your local copy of db/schema.rb and compare its contents to the migration code in Listing 6.2.
> In the db / schema.db file the created_at and updated_at fields appear instead of the timestamps field of the migration file.

2 - Most migrations (including all the ones in this tutorial) are reversible, which means we can “migrate down” and undo them with a single command, called db:rollback:  
`$ rails db:rollback`

After running this command, examine db/schema.rb to confirm that the rollback was successful. (See Box 3.1 for another technique useful for reversing migrations.) Under the hood, this command executes the drop_table command to remove the users table from the database. The reason this works is that the change method knows that drop_table is the inverse of create_table, which means that the rollback migration can be easily inferred. In the case of an irreversible migration, such as one to remove a database column, it is necessary to define separate up and down methods in place of the single change method. Read about migrations in the Rails Guides for more information.  
>  The db/schema.db file as been cleaned.

3 - Re-run the migration by executing rails db:migrate again. Confirm that the contents of db/schema.rb have been restored.  
> contents of db/schema.rb have been restored  

## Section 6.1.2 - The model file
1 - In a Rails console, use the technique from Section 4.4.4 to confirm that User.new is of class User and inherits from ApplicationRecord.
> `>> User.new.class`  
`=> User(id: integer, name: string, email: string, created_at: datetime, updated_at: datetime)`  
`>> User.new.class.superclass`  
`=> ApplicationRecord(abstract)`  

2 - Confirm that ApplicationRecord inherits from ActiveRecord::Base.  
> `>> User.new.class`  
`=> User(id: integer, name: string, email: string, created_at: datetime, updated_at: datetime)`  
`>> User.new.class.superclass`  
`=> ApplicationRecord(abstract)`  
`>> User.new.class.superclass.superclass`  
`=> ActiveRecord::Base`

## Section 6.1.3 - Creating user objects
1 - Confirm that user.name and user.email are of class String.  
> `>> user.name.class`  
`=> String`  
`>> user.email.class`  
`=> String`  

2 - Of what class are the created_at and updated_at attributes?  
> `>> user.created_at.class`  
`=> ActiveSupport::TimeWithZone`  
`>> user.updated_at.class`  
`=> ActiveSupport::TimeWithZone`  

## Section 6.1.4 - Finding user objects
1 - Find the user by name. Confirm that find_by_name works as well. (You will often encounter this older style of find_by in legacy Rails applications.)  
> `>> User.find_by_name("Michael Hartl")`  
  `User Load (0.2ms)  SELECT  "users".* FROM "users" WHERE "users"."name" = ? LIMIT ?  [["name", "Michael Hartl"], ["LIMIT", 1]]`  
`=> #<User id: 1, name: "Michael Hartl", email: "mhartl@example.com", created_at: "2017-09-16 14:31:15", updated_at: "2017-09-16 14:31:15">`  

> It Works!


2 - For most practical purposes, User.all acts like an array, but confirm that in fact it’s of class User::ActiveRecord_Relation.  
> `>> User.all.class`  
`=> User::ActiveRecord_Relation`  


3 - Confirm that you can find the length of User.all by passing it the length method (Section 4.2.3). Ruby’s ability to manipulate objects based on how they act rather than on their formal class type is called duck typing, based on the aphorism that “If it looks like a duck, and it quacks like a duck, it’s probably a duck.”   
> `>> User.all.length`  
  `User Load (0.3ms)  SELECT "users".* FROM "users"`  
`=> 2`  


## Section 6.1.5 - Updating user objects  
1 - Update the user’s name using assignment and a call to save.  
> `>> user.name = "Robson Barbosa"`  
`=> "Robson Barbosa"`  
`>> user.save`  
   `(0.2ms)  SAVEPOINT active_record_1`  
  `SQL (0.3ms)  UPDATE "users" SET "name" = ?, "updated_at" = ? WHERE "users"."id" = ?  [["name", "Robson Barbosa"], ["updated_at", "2017-09-16 15:12:00.314527"], ["id", 1]]`  
   `(0.1ms)  RELEASE SAVEPOINT active_record_1`  
`=> true`  

2 - Update the user’s email address using a call to update_attributes.  
> `>> user.update_attribute(:email, "robson@tsi.com")`  
   `(0.2ms)  SAVEPOINT active_record_1`  
  `SQL (0.4ms)  UPDATE "users" SET "email" = ?, "updated_at" = ? WHERE "users"."id" = ?  [["email", "robson@tsi.com"], ["updated_at", "2017-09-16 15:14:25.363318"], ["id", 1]]`  
   `(0.1ms)  RELEASE SAVEPOINT active_record_1`  
`=> true`  

3 - Confirm that you can change the magic columns directly by updating the created_at column using assignment and a save. Use the value 1.year.ago, which is a Rails way to create a timestamp one year before the present time. 
> `>> user.created_at = 1.year.ago`  
`=> Fri, 16 Sep 2016 15:17:13 UTC +00:00`  

## Section 6.2.1 - A validity test
1 - In the console, confirm that a new user is currently valid.  
> False. Created for test only

2 - Confirm that the user created in Section 6.1.3 is also valid. 
>  False. Only existed during that session on the rails console.

## Section 6.2.2 - Validating presence
1 - Make a new user called u and confirm that it’s initially invalid. What are the full error messages?  
> `>> u.valid?`  
`=> false`

> `>> u.errors.full_messages`  
`=> ["Name can't be blank", "Email can't be blank"]`  

2 - Confirm that u.errors.messages is a hash of errors. How would you access just the email errors?  
> `>> u.errors.messages`  
`=> {:name=>["can't be blank"], :email=>["can't be blank"]}`

> `>> u.errors[:email]`  
`=> ["can't be blank"]`

## Section 6.2.3 - Length validation
1 - Make a new user with too-long name and email and confirm that it’s not valid.  
> `>> user = User.new(name: "Pedro de Alcântara João Carlos Leopoldo Salvador Bibiano Francisco Xavier de Paula Leocádio Miguel Gabriel Rafael Gonzaga", email: "pedro" * 100 + "@example.com")`  
`=> #<User id: nil, name: "Pedro de Alcântara João Carlos Leopoldo Salvador B...", email: "pedropedropedropedropedropedropedropedropedropedro...", created_at: nil, updated_at: nil>`  
`>> user.valid?`  
`=> false`

2 - What are the error messages generated by the length validation? 
> `>> user.errors.full_messages`  
`=> ["Name is too long (maximum is 50 characters)", "Email is too long (maximum is 255 characters)"]`  

## Section 6.2.4 - Format validation
1 - By pasting in the valid addresses from Listing 6.18 and invalid addresses from Listing 6.19 into the test string area at Rubular, confirm that the regex from Listing 6.21 matches all of the valid addresses and none of the invalid ones.
> No errors found.
 
2 - As noted above, the email regex in Listing 6.21 allows invalid email addresses with consecutive dots in the domain name, i.e., addresses of the form foo@bar..com. Add this address to the list of invalid addresses in Listing 6.19 to get a failing test, and then use the more complicated regex shown in Listing 6.23 to get the test to pass.  
> With new regex `  VALID_EMAIL_REGEX = /\A[\w+\-.]+@[a-z\d\-]+(\.[a-z\d\-]+)*\.[a-z]+\z/i`, the test pass.

3 - Add foo@bar..com to the list of addresses at Rubular, and confirm that the regex shown in Listing 6.23 matches all the valid addresses and none of the invalid ones.  
>  Results according to the regex.

## Section 6.2.5 - Uniqueness validation
1 - Add a test for the email downcasing from Listing 6.32, as shown in Listing 6.33. This test uses the reload method for reloading a value from the database and the assert_equal method for testing equality. To verify that Listing 6.33 tests the right thing, comment out the before_save line to get to red, then uncomment it to get to green.  
> with comment:  
`Finished in 0.508783s, 29.4821 runs/s, 66.8261 assertions/s.`  
`15 runs, 34 assertions, 1 failures, 0 errors, 0 skips`

> without comment:  
`Finished in 0.512783s, 29.2521 runs/s, 66.3048 assertions/s.`  
`15 runs, 34 assertions, 0 failures, 0 errors, 0 skips`  

2 - By running the test suite, verify that the before_save callback can be written using the “bang” method email.downcase! to modify the email attribute directly, as shown in Listing 6.34.   
> GREEN!  
`Finished in 0.521107s, 28.7849 runs/s, 65.2458 assertions/s.`  
`15 runs, 34 assertions, 0 failures, 0 errors, 0 skips`  

## Section 6.3.2 - User has secure password
1 - Confirm that a user with valid name and email still isn’t valid overall.  
> `>> user = User.new(name: "Robson", email: "robson@tsi.com")`  
`=> #<User id: nil, name: "Robson", email: "robson@tsi.com", created_at: nil, updated_at: nil, password_digest: nil>`  
`>> user.valid?`  
  `User Exists (0.3ms)  SELECT  1 AS one FROM "users" WHERE LOWER("users"."email") = LOWER(?) LIMIT ?  [["email", "robson@tsi.com"], ["LIMIT", 1]]`  
`=> false`  

2 - What are the error messages for a user with no password?  
> `>> user.errors[:password]`  
`=> ["can't be blank"]`  

## Section 6.3.3 - Minimum password standards
1 - Confirm that a user with valid name and email but a too-short password isn’t valid.  
> `>> user = User.new(name: "Robson", email: "robson@tsi.com", password: "abc")`  
`=> #<User id: nil, name: "Robson", email: "robson@tsi.com", created_at: nil, updated_at: nil, password_digest: "a0$u1VBT4ml/1TG6Jv8Wn5MSuCEE9WH78NLSsweZCNLVLS...">`  
`>> user.valid?`  
  `User Exists (0.2ms)  SELECT  1 AS one FROM "users" WHERE LOWER("users"."email") = LOWER(?) LIMIT ?  [["email", "robson@tsi.com"], ["LIMIT", 1]]`  
`=> false`  
  
2 - What are the associated error messages?  
> `>> user.errors.messages`  
`=> {:password=>["is too short (minimum is 6 characters)"]}`  

## Section 6.3.4 - Creating and authenticating a user
1 - Quit and restart the console, and then find the user created in this section.
> `>> user = User.find_by(email: "mhartl@example.com")`  
  `User Load (0.2ms)  SELECT  "users".* FROM "users" WHERE "users"."email" = ? LIMIT ?  [["email", "mhartl@example.com"], ["LIMIT", 1]]`  
`=> #<User id: 1, name: "Michael Hartl", email: "mhartl@example.com", created_at: "2017-09-20 02:07:15", updated_at: "2017-09-20 02:07:15", password_digest: "a0$qSCo0kZm6evVFhppp5hiV.zE3V9NDdYnA8yYKW0tPY....">`  

2 - Try changing the name by assigning a new name and calling save. Why didn’t it work?  
> Because when save is called, the check does not find the password attribute 

3 - Update user’s name to use your name. Hint: The necessary technique is covered in Section 6.1.5. 
> `user.update_attribute(:name, "Robson Barbosa")`
