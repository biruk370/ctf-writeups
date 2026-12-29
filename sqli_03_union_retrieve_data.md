#  SQL injection UNION attack, retrieving data from other tables

Category : Web Security / SQL Injection

Platform : PortSwigger Web Security Academy

Difficulty: PRACTITIONER

## Objective
retrieving data from other tables


## Approach & Steps

To Solve This problem I use NULL SQL Parameter Because NULL Parameter is Compatible with every SQL data Type.
use ' to close String Value Input and use + to add Space Between query use UNION to merge first query and my last query use SELECT query to check number of Column

given information from the lab description i know table name `users` and with column `username` and `password` and target the `administrator` account

### Step 1: Try One Column

My first attempt is Think Column is One(1) so To check This use `'+UNION+SELECT+NULL -- ` This is not work column is not 1 because i understand by server Response. The server responds 500 (Internal Server Error) 

### Step 2: Try Two Column

Next I try by 2(Two) column by use this query `'+UNION+SELECT+NULL,NULL -- ` this is work and i know by the server response the Server responds 200(OK)

### Step 3 : Check The first column is Text

I try to identify or check whether the first column is text by using `'+UNION+SELECT+'abc',NULL -- ` this work the first column is text because i know by the server response the server responds 200(OK)

### Step 4 : check the second column is Text

next I try check the second element is text by using `'+UNION+SELECT+'abc','def' -- ` this is work know the second element is text because i know by the server response the server responds 200(OK)

### Step 5 : try to get username and password from users table

finally i try get information from users Table  i use `'+UNION+SELECT+username,+password+FROM+users--` this is work i know by the server response the server responds 200(OK) and I saw the usernames and password on page below product list

### Step 6 : try to login my account 

i try to login myaccount by using displayed username and password this is success i know by the page logged into theadministrator page


## Remediation (How to fix)

- Root Cause : user Input not filtered and sanitized before being concatenated into the SQL query

- Primary Fix : Use Parameterized queries (prepared statements) so user input is treated as data, never executable SQL.

- Defense in Depth : Allow-list input validation, least-privilege database accounts,use password hashing(Argon2 / bcrypt) so even if the table is exposed, attackers cannot read plaintext passwords.
