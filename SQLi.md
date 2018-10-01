# SQL Injection Lab (SQLi)

The goal for this lab is to learn the basics of SQLi attacks.

# What is SQLi

SQL Injections (SQLi) is a vulnerability that may exist in applications that access databases.
This vulnerability is present whenever the input provided by an attacker in not verified.
These may lead to situations where this input is added to query strings and consequently the attacker may perform queries in the database. This code is usually written in the form of small (partial) SQL sentences.

Although simple, this vulnerability is very powerful as an attacker may steal all the information from a database.

To demonstrate these attacks we will use a purposely ill-developed blog application hosted in our website.

Remember, __you should run these challenges inside a VM__ and __you must be in the IST VPN__ in order to be able to play these challenges.


## Problem 1

This problem is running at http://mustard.stt.rnl.tecnico.ulisboa.pt:12101

We will start with a simple problem of direct access to the database and will then move to more complex form of attacks.


### Task 1.1. Look at the website's functionality. Can you find a SQLi vulnerability?

Whenever looking for a SQLi we must find the fileds that are injectable.

- Can you find them?

- Can you login as the `admin` and read his profile?


### Task 1.2. And why not become reach?

Create your own user. __DO NOT WASTE HERE A MEANINGFULL PASSWORD! THIS SITE IS COMPLETELY BROKEN!!!!__

Do you want to be reach? Get the JACKPOT! But how come as your profile is _readonly_?


### Task 1.3. And now for some really nice stuff.

- Is there any other interesting info in this website? I've heard that there is a juicy secret blogpost yet to be released. Can you find it?

- Are there other vulnerable input fiels? Look for a functionality you haven't tried to inject into yet.

- oh, and it might be usefull to have a look at `sqlite_master`.



## Problem 2

This problem is running at http://mustard.stt.rnl.tecnico.ulisboa.pt:12102


### Task 2.1. Sometimes we are just temporarily blind.

The admin was in a hurry but he managed to fix the login and update profile problems! He just lacked the time to fix the search bar injection... but to prevent it from being exploited the `admin` just stopped showing the blog posts.

- Can you still exploit it??
