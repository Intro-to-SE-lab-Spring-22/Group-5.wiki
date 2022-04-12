Test Case 1: Account Creation

Inputs - Username, Email, Password, Password Confirmation

Expected Outputs - Sufficient error messages upon incorrect information and User creation upon correct

Outcome: Discovered an incorrect error message on Password confirmation, will submit bug report`


***
Test Case 2: Account Login

Inputs - Username and Password

Expected Outputs - Sufficient error messages upon incorrect information and User login upon correct

Outcome: No errors discovered
***
Test Case 3: Posts and likes

Inputs - Post, Likes

Expected Outputs - Posts can be created and a post's likes can be incremented

Outcome: No errors discovered

***

Test Case 3: Comments

Inputs - A post, then a comment on that post

Expected Outputs - A post can have comments attached with their own content

Outcome: Because comments know their posts by a related field, a comment cannot find its post in the code, needs fix will submit bug report
