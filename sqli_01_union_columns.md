# SQL injection UNION attack, determining the number of columns returned by the query


Category: Web Security / SQL Injection

Platform: PortSwigger Web Security Academy

Difficulty: PRACTITIONER


## Objective 

determining the number of columns returned by the query

## Approach & Steps

To Solve This problem I use NULL SQL Parameter Because NULL Parameter is Compatible with every SQL data Type.
use ' to close String Value Input and use + to add Space Between query use UNION to merge first query and my last query use SELECT query to check number of Column


### Step 1: Try One Column

My first attempt is Think Column is One(1) so To check This use `'+UNION+SELECT+NULL -- ` This is not work column is not 1 because i understand by server Response. The server responds 500 (Internal Server Error) 

### Step 2: Try Two Column

Next I try by 2(Two) column by use this query `'+UNION+SELECT+NULL,NULL -- ` This not Work So The Column is not 2 because Server responds again 500(Internal Server Error).


### Step 3: Try Three Column

Finally I try 3(three) Column by use this query `'+UNION+SELECT+NULL,NULL,NULL -- ` Found The Column The Column Number is 3(Three) because I know By The Server Response, The Server Responds 200(OK)


## Remediation (How To fix)

- Root Cause : user Input not filtered and sanitize before being concatenated into the SQL query

- Primary Fix : Use Parameterized queries (prepared statements) so user input is treated as data, never executable SQL.

- Defense in Depth : Allow-list input validation, least-privilege database accounts.

