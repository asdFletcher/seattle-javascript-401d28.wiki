# 17 OAuth

From wikipedia:
> OAuth is an open standard for access delegation, commonly used as a way for Internet users to grant websites or applications access to their information on other websites but without giving them the passwords.

There are various parties involved in an OAuth authentication cycle:

1. The user initiuates OAuth thru some service (say, Google)
2. Google presents the user with a pop-up to accept credentials
3. Google then sends the application a code
4. The application then exchanges that code for a token, via a different Google server
5. The token can then be used as authorization for access to protected resources (a variety of other Google services)

`Notes: `
When the code is sent back to the application in step 3, there is also included some salt that was sent along with the code request in step 1. This should be compared to help verify that nothing is wrong.

`History:`
OAuth 1.0 was released in 2007, and 2.0 in 2012. 

`Vulnerabilities:`
The most severe vulnerability to OAuth is phishing attacks, where the application visually presents a similar interface for entering passwords. There is no way for the user to know that the box they're entering data into is from the trusted source.

