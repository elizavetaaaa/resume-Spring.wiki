Welcome to the resume-Spring wiki!

##  RESUME BUILDER WITH SPRING BOOT
 _A good beginning makes a good end._
_Louis L’Amour_



##  I n t r o d u c t i o n.
To succeed in any new business, you have to  approach this business responsibly from the very beginning. That is why a good and well-written resume is the key to success in getting a new job. Here we present you a spring-boot based project where a user can easily create a resume . This project is presented as a web application, that makes it accessible to any user , convenient and easy in  using. This application also can be used as a private website by any company.This can really simplify the work of the candidate and the employer during the routine of hiring a new person to work. Data fields that are needed for company only are added, so the company staff will get exactly that information that they need. And for job candidates, there is no need to be stuck with creating a resume.


## PROJECT STRUCTURE 
1.Java 11 - as a core

2.Gradle - an open-source build automation tool that is designed to be flexible enough to build almost any type of software.

3.Spring Boot- an open source Java-based framework used to create a micro Service

4.Thymeleaf, Spring Web, Spring DevTools - basic Spring dependencies

5.Some extra important dependencies:
Spring-boot-starter-validation - checking whether the input is valid 
Jspdf - for generating a pdf document from any html page


_project structure_

![project structure](https://i.imgur.com/S8wANwV.png);

_JS  module dependencies diagram_

![js structure](https://i.imgur.com/rjMy1Lc.png);

# Starting the app 
After starting the application spring boot returns us the first page - addUser.html

![addUser](https://i.imgur.com/xrxt0yp.png);


# Website interface(first page)
When a user first visits the  site he will be able to meet such a form where he can put all necessary data for creating a cv.
Form divided into three main parts :
1. Basic (personal) information 
2. Skills
3. Professional experience

![1 part](https://i.imgur.com/24yNvO2.png);![2 part](https://i.imgur.com/8mQJZY8.png);

_Job role part gives us several options to choose a work user can apply for._

![jobs](https://i.imgur.com/PCNKOXW.png);



To keep this data in memory for the next page all posted information is handled in a form:
![form](https://i.imgur.com/qJYxCi6.png);

# V a l i d a t i o n
Users can not put any data to each of the fields. Each field should be completed with the exact appropriate information. In case something was added in a not correct way  spring validation will do its job.If the checking task will find any errors it will not let to go to the second page.

![validation_method](https://i.imgur.com/PNUjYuD.png);

_In the website it looks like in the images below:_

![valid in web page](https://i.imgur.com/vuOodTt.png);

_Only valid data can be added:_

![number](https://i.imgur.com/SUNAnoZ.png);

# Website interface(second page)

In the case of successfully putting all data and after clicking the submit button the user will be able to see his resume with structured information:

![resume_html](https://i.imgur.com/aixPgxB.png);

_After clicking the CV in PDF button the user will be able to see the message as below:_
![ready to download](https://i.imgur.com/5BFJUUp.png);

That message informs us that generating the user's cv was successful.



_That job is done because of using several js scripts and jQuery function:_
![js](https://i.imgur.com/qOUgGRl.png);

# Let’s view the result!
![ready](https://i.imgur.com/dsN4veu.png);

During the cv generation “CV in PDF” button transforms to something like a firm sign (each company has own logo, like adidas or nike, so let us also have it =D)


![cv logo](https://i.imgur.com/kQVB4in.png);






# Link for the source code

All code can be seen via visiting my github repository:
https://github.com/elizavetaaaa/resume-Spring

After downloading the project you can start it by entering:
http://localhost:2020/addUser

# References
Before listing the links and information I used to create this app,
I’d like to say special thanks for all Indian guys and their amazing programming tutorials. 
Life would be much more difficult without you!


Understanding basic concepts of spring-boot
https://www.edureka.co/blog/spring-tutorial/
https://www.youtube.com/watch?v=vtPkZShrvXQ
https://www.youtube.com/watch?v=edgZo2g-LTM

Spring MVC Form Handling Tutorial 
https://www.codejava.net/frameworks/spring/spring-mvc-form-handling-tutorial-and-example

Spring validation
https://habr.com/ru/post/424819/

Styling web forms
https://developer.mozilla.org/en-US/docs/Learn/Forms/Styling_web_forms









