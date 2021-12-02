# ASP.Net Software Tools

## Question 1 (12 marks) – Explain Git
1. What is it?
2. What is commit, push and pull
3. What is clone
4. What is branching
5. What is a pull request
6. What is an Issue

Minimising code in webpage can reduce load time sand bandwidth usage on websites. This then improves the speed, quality and overall user experience.

## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

Bootstrap is a open source CSS frame work which helps with responsive mobile-first development. It's based on a flexbox grid which enables the devloper to build many different sized layouts. Bootstrap can provide many different templates and solutions.

## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

## Question 4 (2 mark) – User Sign Up and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

Making your own registration system is time consuming, when you're able to use the Microsoft accounts in ASP.NET core.

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```
A question mark means that the value can be nullable.

## Question 6 (8 marks) – demonstrate your understanding of MVC

a) Explain the different roles of Models, Views, and Controllers in the MVC paradigm. 
b) Where should your business logic predominantly reside (Models, Views, or Controllers)?
c) Can you use C# code in your Views? (yes/no – and then explain)
d) Explain the MVVM design pattern used by Razor Pages

a) Models are used for setting attributes, which later can be used for scaffolding other parts of the code. The views are the web pages themselves. And the controllers are the middle man, taking the inputs and deciding what to do with it.

b) The business logic should usually reside in the  

c) You can use c# in your code, this can be used to display different attributes, or different values. This page is able to have a mix of html and c#, allowing for a smooth experience.

d)  The model is that it holds the information, but not behaviors or services that manipulate the information. It is not responsible for formatting text to look pretty on the screen, or fetching a list of items from a remote server. Business logic is typically kept separate from the model, and encapsulated in other classes that act on the model. This is not always true: for example, some models may contain validation.

In MVVM, the view is active. As opposed to a passive view which has no knowledge of the model and is completely manipulated by a controller/presenter, the view in MVVM contains behaviours, events, and data-bindings that ultimately require knowledge of the underlying model and viewmodel. While these events and behaviours might be mapped to properties, method calls, and commands, the view is still responsible for handling it’s own events and does not turn this completely over to the view model.



