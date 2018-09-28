# Cross-Site Scripting Lab (XSS)

The goal for this lab is to learn the basics of XSS attacks.

# What is XSS

Cross-site scripting (XSS) is a vulnerability that may exist in web applications.
This vulnerability is present whenever an attacker is able to inject malicious code in a website. This code will then be run by any client web browser that accesses that website. This code is usually written in the form of a small JavaScript program.

Although simple, this vulnerability is very powerful as an attacker may steal the victim’s credentials, such as cookies, allowing him to impersonate the victim.

To demonstrate these attacks we will use a purposely ill-developed blog application hosted in our website.

Remember, __you must be in the IST VPN__ in order to be able to play these challenges.

## Problem 1

This problem is running at http://mustard.stt.rnl.tecnico.ulisboa.pt:12003

We will start with a simple problem of using malicious code against ourselves and will then evolve to a scenario where we will use malicious code against the `admin` of our platform.


### Task 1.1. Look at the website's functionality. Can you find a XSS vulnerability?

The first task whenever you are looking for a XSS vulnerability is to do some recon of the system searching for the presence of the vulnerability. Can you find one? Can you find a place where you can inject code that will be _reflected_, i.e., executed in your own browser?

Try to inject that code and see what happens. 

- Does it affect just yourself? Or everyone else?


### Task 1.2. Find a way to display your own cookies on the screen

Ok, you were able to find a place where you can inject code but can you make it more interesting? Can you use it to steal your own cookies and display them on the screen?

* Get your first flag (XSS0) and submit it in our [scoreboard](https://scoreboard.ssof.rnl.tecnico.ulisboa.pt/). Flag is of the form `SSof{....}`.


### Task 1.3. Send your cookies to a website you control

At this point you know how to display your own cookies in your screen but can you send it to a website that you control?

* You may use your Técnico credentials to SSH to `nexus.rnl.tecnico.ulisboa.pt` (e.g. `ssh ist1337@nexus.rnl.tecnico.ulisboa.pt`) and run `nc -vv -l -p PORT` to listen for a request on `PORT` (where PORT should be between 30000 and 40000) and use `ip a` to get the `IP` address of the machine. `IP` should in principle be `193.136.164.129`.

    - You may also use `sigma.tecnico.ulisboa.pt` however in this case there is some load balancing involved and your `ip` address will possibly be different every time you login. Remember to check it with `ip a` after you login!

* You can then test if it is indeed listening by going to the browser and running `http://IP:PORT` and see if you get anything in `nexus`.

* Setting this up, were wou able to get your cookies in `nexus`? It should be something of the form `SSof{....}`. _In some cases you might need to encode `+` as `%2B`_.

    - Have a look at `window.location`. It might be useful.


### Task 1.4. Steal admin's cookies

Now find a way to steal the `admin`'s cookie. As you have seen, there is a field `SECRET` in every cookie in our application. The goal here is as before to _lure_ the admin to perform a request to your website that is collecting the cookies. If he does that, then his request will have the admin's cookie and consequently you will learn his `SECRET`.

* You should use the previously developed XSS.

* First, can you lure one of your colleagues and steal his token? Team up in groups of two for this task.

* Now, how can you _lure_ the admin to click the link with the vulnerability you found?

* Get another flag (XSS1) and submit it in our [scoreboard](https://scoreboard.ssof.rnl.tecnico.ulisboa.pt/). Flag is of the form `SSof{....}`.


### Lessons Learned

Although we have used this technique against ourselves, you can easily see that it is possible to _lure_ someone into clicking in a link that will run code in his own browser.




## Problem 2

This problem is running at http://mustard.stt.rnl.tecnico.ulisboa.pt:12004

### Task 2.1. Bypassing simple WAF

Now there seems like the developers created a very simple WAF that is blocking some words like `script` and `img`, and the traditional bypasses `sCript`, `SCriPT`, etc.

- What happens when you try your old scripts?

- Find another way to get the `admin`'s cookie.

- Get another flag (XSS2) and submit it in our [scoreboard](https://scoreboard.ssof.rnl.tecnico.ulisboa.pt/). Flag is of the form `SSof{....}`.


### Lessons Learned

Avoid using _ad-hoc_ filtering techniques. Rely on standard escaping techniques.




## Problem 3

This problem is running at http://mustard.stt.rnl.tecnico.ulisboa.pt:12005

It seems that this feedback form is giving us enough problems so we decided to disable it.
Also, we figured out that we would need more than a clumsy WAF and this time we asked our developers to properly protect ourselves from XSS attacks by properly escaping the necessary characters.

### Task 3.1. Analyse escaped solution

Try your old attacks in this new version. View the source code and check the differences (against Problem 1). Check also the different answers.


### Task 3.2. Explore the new feature. Review blogposts.

Now our application allows you to submit new blogposts but, in order to perform a triage of malicious content, we have to review it first before putting it online. But no worries, we do it really fast. Five seconds max!


* Explore the new feature. Can you find any bugs in it? 

* Don't just try a default payload. `view-source` to see what is actually happening in the html.

* Bear in mind that the `admin` will read your post once you submit it for review.

* Do you know what the `XMLHttpRequest` JavaScript object does?

* `nc` can only handle a connection at a time. Have you ever heard of a tool like [requestbin](https://requestbin.fullcontact.com) or [postbin](http://postb.in/)?

* Get another flag (XSS3) and submit it in our [scoreboard](https://scoreboard.ssof.rnl.tecnico.ulisboa.pt/). Flag is of the form `SSof{....}`.


### Lessons Learned

There are more to XSS than reflecting attacks




## Conclusion

In this lab you learned that it is possible to execute malicious code in a victim's browser and in particular to steal the victim's credentials by performing XSS attacks. We did not illustrate what you could do with these credentials but, as it is expected, you can do mostly everything that the user could do. If these credentials were the session credentials of the user then you could perform the same actions as the user.
