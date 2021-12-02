# ASP.Net Web Applications

## Task 1 Razor Pages Movies (8 Marks)

Complete Step 1-3 of the ASP.NET Core Razor Pages Movies tutorial here:

[ASP.NET Core 5.0 Razor Pages Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/razor-pages/?view=aspnetcore-5.0)     
[GitHub Classroom Repository Link](https://classroom.github.com/a/Q4VLQ4bn)

Provide suitable evidence in the form of screenshots that you have:

1. Successfully created a Razor Pages App
2. Added a model
3. Scaffolded the model 
4. Added your 3 favourite movies

Screenshot your code and working UI where appropriate

https://github.com/BNU-550/asp-razor-movies-Densai2/tree/master

#### Added a model and scaffolding
![image](https://user-images.githubusercontent.com/61013618/144155330-6ca296d3-6c60-484a-9223-ba8aa49fa72a.png)

### 3 favourite movies
![image](https://user-images.githubusercontent.com/61013618/144155381-59a5845e-70aa-407a-90b1-03ce317c8c9a.png)

 
## Task 2 MVC Movies (8 Marks)

Complete Step 1-2 of the ASP.NET Core MVC Movies tutorial here:

[ASP.NET Core 5.0 MVC Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/first-mvc-app/start-mvc?view=aspnetcore-5.0&tabs=visual-studio)     
[GitHub Classroom Repository Link](https://classroom.github.com/a/XsXjq5mZ)

Provide suitable evidence in the form of screenshots that you have:
1. Created an MVC App
2. Added and model
3. Scaffolded a model
4. Added your three favourite movies

Screenshot your code and working UI where appropriate

https://github.com/BNU-550/asp-mvc-movies-Densai2/tree/master

#### Added a model and scaffolding
![image](https://user-images.githubusercontent.com/61013618/144156102-50d0cadf-e2bd-435c-92f6-33ba167aca32.png)
### 3 favourite movies
![image](https://user-images.githubusercontent.com/61013618/144155908-b8a64da9-bec8-480a-b351-1f84f2e69b7c.png)

## Task 4 MVC Contoso (10 marks)

Complete Step 1 of the ASP.NET Core MVC Contoso tutorial here:

ASP.NET Core 5.0 MVC Contoso Tutorial 

Provide suitable evidence in the form of screenshots that you have:
5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model 
8. Initialised a database and seeded the database 

Use test data where the first five student names are people you know.

Screenshot your code and working UI where appropriate

https://github.com/BNU-550/asp-mvc-contoso-Densai2/tree/master


#### Configured and scaffolded model
![image](https://user-images.githubusercontent.com/61013618/144265070-bada5ecc-54ef-4376-a661-1cab93566af7.png)

#### ASP.NET core web app
![image](https://user-images.githubusercontent.com/61013618/144265265-79af781f-a590-42f8-8815-daa7fded6ba9.png)
## Question 5 (1 mark)

Explain one benefit of using the Entity Framework (EF) approach instead of direct database querying?

The main benefit of EF compared with direct data access is developer productivity. Very few developers write Assembly code anymore, we let the compiler generate it. As the tools like EF get better we will use them more and stop writing SQL.

## Question 6 (6 marks)

Research the following concepts and explain in your own words what they are and how they differ from each other 
#### Database First
If you have already a designed database and you don’t want to do extra effort then you can go with this approach. You can modify the database manually and update model from database. So, the entity framework is able to create your model classes based on tables and columns from relational database.

#### Model First
You need to draw your model first and let workflow to decide to generate your database. If you are going to work with small project then it will be best. You cannot make manual change into database because of you don’t have command on database, but you can made the changes into model classes.

So, using the entity framework designer, you can create your model classes and based on your model classes your database will be generated.
#### Code First
It is very popular approach between MVC programmers. It has full control over the code rather than database activity. Using this approach we can do all the database activity from the code. So, we can say manual changes to database have been lost to use this and everything is depended on the code.

(Reference: https://msdn.microsoft.com/en-us/library/ms178359.aspx#dbfmfcf)

## Question 7 (2 mark): 

Which of the approaches in question 3 are we using in the ASP.NET Razor Pages tutorial (from Task 1)?

For task one we are using client side code, as there is no interaction between the website and a server. Since it doesn't even have one to interact with.