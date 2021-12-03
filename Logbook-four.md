# ASP.Net Software Tools

## Question 1 (12 marks) – Explain Git
1. What is it?
2. What is commit, push and pull
3. What is clone
4. What is branching
5. What is a pull request
6. What is an Issue

#### What is it?
Git is a software that keeps tabs on changes for files which programmers to work collaboratively and uploading their code. The main aim for git is to provide speed, data integrity and support for workflows.

#### What is commit, push and pull

**Commit-** 
A commit is when you record the recent changes made to a repository. Commits are done locally.

**Push-** 
Pushing sends recent commit history from the local repository to GitHub. If there is only one person working on the repository then it's simple compared to multiple people working on a repository. This means it has to be pulled before pushing.

**Pull-** 
Pulling is when you grab changes from the GitHub repository and merge them with your local repository. 
Minimising code in webpage can reduce load time sand bandwidth usage on websites. This then improves the speed, quality and overall user experience.

#### What is clone?
A clone is when you make a local version from the remote repository. You can make all edits locally rather than directly to source files of a repository. 

#### What is branching?
Branching is when a repository is create with content on GitHub. GitHub creates the repository with a single branch. The first branch is the default which is displayed when anyone visits your repository. 

#### What is a pull request?
A pull request lets you communicate changes which has been pushed to a branch in a repository. Once a pull request is made, you can discuss and review changes with collaborators and full-up commits before your changes are merged into the bas branch.

#### What is an issue?
An issue lets you track work on GitHub, generally when development happens. Making an issue inside another issue or pull, the issue's timeline reflects the reference so that you can keep track of the work. To indicate that the work is in progress, you can link an issue to a pull request.

## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

Minimising code in webpage can reduce load time sand bandwidth usage on websites. This then improves the speed, quality and overall user experience.

## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

Bootstrap is a open source CSS frame work which helps with responsive mobile-first development. It's based on a flexbox grid which enables the devloper to build many different sized layouts. Bootstrap can provide many different templates and solutions.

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



