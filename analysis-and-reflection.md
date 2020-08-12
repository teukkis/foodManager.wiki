# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
In this section we are going to evaluate also the project management


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 4.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 4.5 points after completing the Analysis and Reflection section.
</bloquote>

</details>

---

# Analysis and reflection

## Future Work

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Future work is provided and carefully thought out: <strong>1.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: 

### client
Current login functionality is for demonstration purposes only, which means that login works by requesting a user by it's username. Password is not needed. All the private content can be requested by just typing an URL in the address bar. One solution for that is using web tokens, which will be stored in Localstorage of the browser. In real world, private data should be accessed using passwords, which makes it necessary to have password check in the future.

Login/register page can be a little confusing, because there are no separet pages for them, just two buttons for handling different tasks. Solution is to have two different pages for each task to avoid misconceptions.

### Server
There are no authentication or authorization on server side. Private data should be accessed only through strong authentication and authorization.
One solution is to generate a token when login, which is stored in the browser. This way makes it possible to keep server statelessness and follow REST principles. And every time when client is requesting private information, token will be validated and unauthorized persons cannot get the information.

shoppingListFoodItem model has fields for storing unit and quantity of an food item, but pantryFoodItem does not store that information. The solution is to make small changes to the database. This could be useful feature for keeping track of numbers of that specific food item.


## Lessons learnt

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of what was learned while working on the project <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: 

Now we know much more about RESTful APIs, so more careful planning would be the number one improvement. However, must me taken into account that better planning wouldn't have been possible with the experience we had at beginning of this project. We were familiar with CRUD-style applications before, hypermedia was a new thing, but not anymore. Both, server client have been built for utilizing hypermedia.

Database design was one of the most time consuming phases, but it works how it should, while keeping an eye on the best practices of relational database desing.

RESTful React.js client took maybe too much man power to get it done. We think we would try to build python terminal client and leave more hours for extra features, like making use of external public APIs. React has become so popular that we decided to give it a try. Nevertheless, now we have much better touch for creating React front-end applications. 


## Comments about the project

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of the easiest/most difficults parts of the projects <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2:

Implementing RESTful server and client using hypermedia was the most challenging part during the course. Fortunately, the course material helped a lot.

The easiest part was to understand the whole client-server concept and requests and responses between them, because we already had some experience in web development, not Flask though. 



## Comments about the course

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Useful course feedback - what we should change, what we should keep: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---

:pencil2: 

The course was very comprehensive and the completion required a lot of hours. I would say, there could be more credits available for students that complete the course. Different technologies that were chosen for the course are not that popular in web development, (in my own experience.) It would have been nice to use those currently most popular technologies, (like node.js, django, vue, angular). However, I understand well why flask and jquery were chosen for the course. Maybe that is a good thing. Like I said, the course was very comprehensive even whitout those huge frameworks.

The possibility to complete this course online should always be one of the options.

Too much documenting for my taste. Server documentation is very useful for future, but in wiki, there are just too many questions.


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
||Teemu Varsala|1h| 
|||| 
|||| 
|||| 
|||| 
