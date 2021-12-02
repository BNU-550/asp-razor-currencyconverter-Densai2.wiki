# ASP.NET Web Applications
Logbook 1 (Unit 2)


## Task 1 (4 marks)

Create a simple Razor Pages script which lets a user enter their name and email address into input fields, press a button, and then a message which displays their name should appear. See Unit 2 slides for the relevant walkthrough. 

Make sure that your form can only accept a valid email address, and displays a suitable error message if no name
is entered. 

https://github.com/BNU-550/asp-razor-currencyconverter-Densai2/tree/master

#### Displaying name and email in a message.
![image](https://user-images.githubusercontent.com/61013618/144153066-c4a9ed11-0886-4431-9e32-708a08a3fdc7.png)

#### Full name field needs data
![image](https://user-images.githubusercontent.com/61013618/144154344-989122d6-a9ea-4e02-a123-cad3969ad150.png)

#### Email needs the correct format
![image](https://user-images.githubusercontent.com/61013618/144154577-9fb013fa-3100-44ad-b4ac-9ffbadb3792d.png)

#### Amount needs a value
![image](https://user-images.githubusercontent.com/61013618/144154635-cac7d0a2-b40b-4cdb-9c5d-a00541e3ec61.png)

## Task 2 (4 marks)

Implement a simple currency convertor script using Razor Pages.  You may hard-code the exchange rate into the script. 

https://github.com/BNU-550/asp-razor-currencyconverter-Densai2/tree/master

![image](https://user-images.githubusercontent.com/61013618/144153162-9b8236a7-a57a-430b-bba6-eea80c012930.png)

## Question 3 (2 marks)

Explain the difference between client-side code and server-side code.

A client-side script is a program that is processed within the client browser. These kinds of scripts are small programs which are downloaded, compiled and run by the browser. However, a server-side script is processed on the web server when the user requests information. These kinds of scripts can run before a web page is loaded. They are needed for anything that requires dynamic data, such as storing user login details.

## Question 4 (2 marks)
What is the purpose of a database in a web application?

The purpose of a database for a web application is to store information for a website such as usernames, emails, phone numbers and more. Additionally a database is able to store information like the products a website sells.

## Question 5 (4 marks)
Discuss the differences and similarities between ASP.NET Web Forms and ASP.NET Core Razor pages and explain why Razor Pages is more appropriate for modern web application development compared to Web Forms (Include at least 2 references and write at least 200 words)

https://stackoverflow.com/questions/11380607/asp-net-webforms-vs-asp-net-websiterazor-vs-asp-net-mvc

Razor is a engine that parses server-side code, like ASP.NET Web Forms only with different and more streamlined syntax. ASP.NET web forms is generally clunky, with razor it is able to figure out the server code. I makes writing html with server code more intuitive.  ASP.NET web pages is a frame work for generally simple applications.

https://www.learnrazorpages.com/

To begin framework and language is easy to learn, well supported and robust. If you are considering making a career as a programmer, you probably want to know that the skills you acquire while learning your new framework will enhance your value to potential employers. In both cases, learning C# as a language and ASP.NET Core as a framework will tick those boxes. If you are a seasoned developer, the Razor Pages framework is likely to add to your skillset with the minimum amount of effort.

https://www.telerik.com/blogs/razor-pages-the-natural-successor-to-web-forms

The last time that Web Forms was updated was almost a year ago. It still only works with Internet Information Services web server on Windows, and it requires an installation of the full .NET Framework. Developers new to ASP.NET are not learning Web Forms.

For years, the only alternative to Web Forms for existing ASP.NET developers was the MVC (Model-View-Controller) framework. One of the biggest stumbling blocks with MVC is the architecture itself. Page-Controller-based development is pretty easy to understand. Each page has its own controller, which might be the page itself, or in a separate corresponding object such as a “code-behind”.
