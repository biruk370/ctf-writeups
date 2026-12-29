# SQL injection UNION attack, finding a column containing text

Category : Web Security / SQL Injection

Platform : PortSwigger Web Security Academy

Difficulty: PRACTITIONER


## Objective

finding a column containing text


## Approach & Steps

To Solve This problem I use NULL SQL Parameter Because NULL Parameter is Compatible with every SQL data Type.
use ' to close String Value Input and use + to add Space Between query use UNION to merge first query and my last query use SELECT query to check number of Column use 'PfAn1g' given form lab on the lab banner To retrieving The string and  To know wchich Column is Containing Text 


### Step 1: Try One Column

My first attempt is Think Column is One(1) so To check This use `'+UNION+SELECT+NULL -- ` This is not work column is not 1 because i understand by server Response. The server responds 500 (Internal Server Error) 

### Step 2: Try Two Column

Next I try by 2(Two) column by use this query `'+UNION+SELECT+NULL,NULL -- ` This not Work So The Column is not 2 because Server responds again 500(Internal Server Error).


### Step 3: Try Three Column

Next I try 3(three) Column by use this query `'+UNION+SELECT+NULL,NULL,NULL -- ` Found The Column The Column Number is 3(Three) because I know By The Server Response, The Server Responds 200(OK)

### Step 4 : Try First Column is Text

Then I start test the column containing text First attempt by the first column is text by using `'+UNION+SELECT+'PfAn1g',NULL,NULL -- ` this not work the first column is not containg text because i know by the server response the server responds 500(Internal Server Error)

### Step 5 : Try Second Column is Text

next I use `'+UNION+SELECT+NULL,'PfAn1g',NULL -- ` to know is that the second column is containing the text. This is work the second column is exactly containg text bacause i know by the server response the server responds 200(OK) and the Text 'PfAn1g' display on the screen.


## Remediation (How To fix)

- Root Case : user input is not filtered and sanitize before concatenated in to SQL query and not identify data type coming from the user

- Primary Fix : Use Parameterized queries (prepared statements) so user input is treated as data, never executable SQL.

- Defense in Depth : Allow-list input validation, least-privilege database accounts.