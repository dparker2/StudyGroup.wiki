1. signup page gets 4 inputs  
user, pass, pass2, email  
2. signup sends 3 inputs to server  
user, pass, email
3. server does database check  looks if user / email is taken
4. if not taken, database saves user/pass/email
5. server returns Y/N to signup page  
6a. Y if not taken, account created  
6b. N if taken, account not created  
  
  
quick database howtos:  
SHOW databases; - to see all databases  
USE [name]; - to select a database  
SELECT [what] FROM [table name]; - query  
current databases: Accounts  
current table: accounts (username, pass, email)  
  
INSERT INTO accounts (username, pass, email) VALUES ('[name goes here]', '[password goes here]', '[email goes here]');