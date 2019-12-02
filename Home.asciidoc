Project name: HTML Editor and Bulk Email

Description: To develop a fully functional and user interactive online html editor with bulk email which can broadcast a single message to multiple recipients.

Table of Contents: Optionally, include a table of contents in order to allow other people to quickly navigate especially long or detailed READMEs.

Installation: 
Node.js® is a JavaScript-based environment which you can use to create web-servers and networked applications. You can also use it to perform helpful tasks on your computer such as concatenating and minifying JavaScript files and compiling Sass files into CSS.
NPM is a “package manager” that makes installing Node “packages” fast and easy. 
NPM is installed when you install Node.js®

Steps:
1) Download the Windows installer from Nodejs.org. 
2) Run the installer (the .msi file you downloaded in the previous step.)
3) Follow the prompts in the installer (Accept the license agreement, click the NEXT button a bunch of times and accept 
   the default installation settings).
4) Restart your computer. You won’t be able to run Node.js until you restart your computer.

Test It:
Make sure you have Node and NPM installed by running simple commands to see what version of each is installed:

Test Node: 
To see if Node is installed, open the Windows Command Prompt, Powershell or a similar command line tool, and 
  type node -v. 
This should print the version number so you’ll see something like this v0.10.35.

Test NPM:
To see if NPM is installed, type npm -v in Terminal. 
This should print the version number so you’ll see something like this 1.4.28

Create a test file and run it:
 A simple way to test that node.js works is to create a simple JavaScript file: name it hello.js, and just add the code 
  console.log('Node is installed!');. 
To run the code simply open your command line program, navigate to the folder where you save the file and type node 
   hello.js. 
This will start Node.js and run the code in the hello.js file. 
You should see the output Node is installed!.

Maintenance of node js:
 You developed your shiny web application with Node.js, but the work doesn’t stop there. App maintenance can be just as 
  complicated as the coding process.
Problems and malfunctions can lead to discouraging clients from using your app. However, if you handle all the issues 
  properly, there is nothing to worry about.
 Node.js is a runtime environment that allows executing JavaScript on the server side. 
Node.js requires a slightly different approach and poses different challenges when it comes to maintenance. 
Node.js is a great fit for many solutions, but as any other technology, it may cause problems if it isn’t maintained 
  properly. 
 Whenever you encounter a problem, dig into the code, verify the documentation, and discuss the application with an 
  experienced team. 
 The vast majority of issues with Node.js applications can be detected with a code review and solved with a right 
  approach.
Challenges with Node.js Maintenance
1. Extensive stack
2. Technical Debt
3. Scalability challanges
4. Poor documentation
How to Deal With Maintenance Problems:
1. Conduct code review
2. Use microservices
3. Improve code quality
4. Test before new feature implementation
5. Improve documentation
6. Update the stack
7. Dig into the roots
 

Usage: 
	Send email to bulk recipients
	Enter the addresses of the recipients in the “To” column.
	User mentions the subject specific to the email content.
	User writes the content of the email (body of the email).
	 Changes can be made to the text and the alignment by using the options available.
	The user enters the secret key for authentication.
	The user hits the submit button to send the email.
	The text and images and converted to HTML.
	The email is sent one by one and records either success or failure.
	The recipients receive the email.



architectural design:
We used Early design model as this is a new requirement and we don’t have any previous experience to reuse an existing model. We are not using DB programming so we are not using Application model. We have no experience on architecture design so we are not using post architecture model.
prototype:

scenarios:


Use-Case Reports
User:
Name of Use Case – User of the application.
Description – the recipients receive the email sent by the user.
Pre Condition –
The user must have a password(secret key) to send the email through the application.
Normal Flow of Events – 
	User enters recipient’s email addresses.
	An email is written by user of the application.	
	Validate the secret key.
	Convert text and image to HTML.
	Send email one by one. Record success/failure.
	The recipient receives the email.

Use-Case Model Survey

User: - is responsible for dealing with all the proceedings of the project.
a.	List of Recipients: - The user inputs all the address of the recipients for the email to be sent. 
b.	Sender’s address: - The user mentions the address in the “from” block. This can only be one address.
c.	Write content: - The user writes the body of the email positing the information to be reached to the recipients.
d.	Write subject: - The user mentions the subject of the email, which is a brief description of the body of the email for a crisp understanding of the recipients the email is all about.
e.	Upload an image: - If the user would like to add an image, he can do it through a button to add the attachment(picture) in the email. 
f.	Edit font/style: - User can make changes to the text and the alignment of the text with the use of the alignment buttons, font options and text size options available in the same page.
g.	Secret key: User inputs the secret key in order to authenticate himself for sending the email.
h.	Submit: This button is used by the user to send the email to the recipients.


Test cases

Failures:
It couldn't detect if the email was sent. It still showed red even after the email was sent to the recipient's email.

project progress- gantt
![Gantt chart](https://i.imgur.com/0tbcFoo.png)


cost:
We are 2 person team, and per day we invested 2 hours per person on average. Overall we have 90 hours per person cost estimated.
