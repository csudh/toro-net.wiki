
# Non-Functional Requirements

## Analysis & Comparison of Development Environment

### Scoring
Each team of our Software Processes course rated seven qualities of each web development stack 
on a scale of 0 to 5, where 0 is worst and 5 is best.  

### Requirements Team

#### Abstract

The following is the requirement team evaluation criteria that used to find the a perfect framework for building toro-net system. The evaluation has a score range between 0 (the lowest) to 5 (the highest). The team has chosen MEAN as the most supported framework with an average score of (4.2). Clojure has the lowest average score with only (2.5).

Technology | MEAN | Java Spring Boot | Python Django | MERN | Clojure
--- | --- | --- | --- | --- | ---|
Skills | 3.8 | 3.8 | 1.8 | 3.8 | 1.5
Features | 4.4 | 3.8 | 3.3 | 4.8 | 3.0
Constraints | 4.5 | 3.3 | 3.0 | 4.5 | 2.5
Usability | 4.3 | 3.0 | 3.0 | 4.0 | 1.3
Support | 4.5 | 3.0 | 4.0 | 3.3 | 2.5
Security | 4.0 | 3.5 | 3.8 | 4.0 | 2.8
Complexity | 3.6 | 4.0 | 4.8 | 3.4 | 4.0
Average | 4.2 | 3.5 | 3.4 | 4.0 | 2.5

#### Framework Evaluation

MEAN is the best choice for our team depending on the evaluation. There are several advantages for MEAN: most used one than the others; based on components; large community; easy code integration; more powerful framework to build single-page app. Our team have less skills on Python Django and Clojure than on MEAN and MERN. Spring Boot has less usability and support than MEAN and MERN. We support using MongodDB to store the data in the backend. Node.js is supported to implement our application back-end in JS. ExpressJS is back-end web application framework running on top of Node.js. React is easier to use due to its powerful library, but it can not create a powerful application with full-featured server side.

#### Hands-on Evaluation of MEAN

We followed a tutorial on YouTube step by step to build our first MEAN login page. What we found out it's based on Angular components, and when we had problems, it was easy for us to go to the community page and find similar problems, and learned from them. We also found a useful tool Robo 3T to check data in MongoDB instead of using command line. We successfully built a MEAN login page in the end. The good thing of using MEAN is that there are a lot of sources and tutorials online that we used when we built the MEAN login page.

#### Documentation Evaluation

Our team prefers using Markdown for documentation, because it is so intuitive, and also easy to learn. The syntax is simple and straightforward. We expect that other people in the class can get started writing in Markdown in one sitting. 

#### Summary

It can be clearly seen that MEAN has to most support and score in our team. This support is due to some features that MEAN has. Features such as usability and community support are two of the reasons for choosing MEAN as the most preferable framework.

### Architecture Team
Technology | MEAN | Java Spring Boot | Python Django | MERN | Clojure 
---------- | ---- | ---------------- | ------------- | ---- | -------
Skills     | 3.3  | 3.3              | 1.8           | 3.8  | 0.8
Features   | 4.5  | 2.5              | 2.5           | 5.0  | 1.8 
Constraints| 4.3  | 2.3              | 2.3           | 4.3  | 1.5 
Usability  | 4.0  | 2.8              | 2.3           | 4.0  | 1.5 
Support    | 4.3  | 2.5              | 2.5           | 5.0  | 1.8 
Security   | 3.5  | 2.8              | 2.8           | 3.5  | 2.3 
Complexity | 3.3  | 2.3              | 2.0           | 3.8  | 3.0 
Average    | 3.9  | 2.6              | 2.3           | 4.2  | 1.8

#### Comments
Technology       | Comment
---------------- | -------
MEAN  | Popular stack, lots of support, 100% JS, AngularJS is hard to learn, for that reason the stack is complex, and JS security is simply par
Java Spring Boot | Compatible with engineering talent, less features than JS stacks bc less popular, makes the fundamentals as easy to build as a JS framework, security is better than JS, more enterprise, less support bc less popular.  Better for RDBMSs rather than NoSQL.
Python Django    | Waning in popularity, fairly mature, Python is not immediately compatible with engineering talent but it’s easy to learn, features are extensive but nowhere near the JS and Java offerings. 
MERN               | Most popular, considering React’s dominance in the current industry, provides most features, least constraints, best usability, and moderate relative complexity. Security is okay.
Clojure            | Least popular by a long shot, requires engineers to learn a completely new paradigm, though it’s likely a wise investment over time. As such, constraints are greatest with Clojure, support is worst. Complexity is actually low once engineers learn the paradigm. Security is probably best considering code is written purely. 

#### Hands-on Evaluation of MERN
As a team we attempted to construct a login page following tutorials for MERN, and MEN.  Our initial attempt was to construct a login page based upon the mern.io starter project found on GitHub.  Our attempt to adapt this project by adding a login page was difficult.  The initial learning curve in understanding the pre-built React frontend framework was steep, and we ultimately failed to create a login feature with this starting project.  For our second attempt, we utilized a starter project using only Mongo, Express, and Node.  This project was more developed than our first project, and was simpler to adapt to our needs.  With this starting project, we were able to set up 3rd party login support for Facebook, Google, GitHub, and LinkedIn within 2 hours.

#### Document/Code Management Evaluation
Since everyone in class is an engineer, we propose using source-controlled documentation within our main Git project because it makes management and organization much simpler and easier for everyone. 

### Testing Team

Technology	|	MEAN	|	JAVA Spring	|	Python Flask	|	Python Django	|	MERN	|	Clojure
--- | --- | --- | --- | --- | --- | ---| 
Skills	        |	3.00	|	3.00	|	3.10	|	2.00	|	2.00	|	2.00
Features   	|	4.00	|	4.00	|	3.80	|	4.00	|	5.00	|	4.00
Constraints	|	2.00	|	5.00	|	3.10	|	3.00	|	4.00	|	4.00
Usability   	|	3.00	|	0.00	|	2.50	|	2.00	|	4.00	|	4.00
Support/Comm.   |       3.00	|	5.00	|	4.00	|	3.00	|	5.00	|	4.00
Security    	|	2.00	|	3.00	|	3.00	|	3.00	|	5.00	|	3.00
Complexity	|	3.00	|	0.00	|	3.00	|	3.00	|	4.00	|	2.00
Average	        |       2.86	|	2.86	|	3.21	|	2.86	|	4.14	|	3.29

Summary: MERN is the best choice for the single page application feature, however some effort will have to be expended to learn the MERN framework.

### Frontend Team
Technology | MEAN | Java Spring Boot | Python Django | MERN | Clojure
--- | --- | --- | --- | --- | --- 
Skills | 2.67 | 3.50 | 2.67 | 2.50 | 1.00
Features | 3.80 | 3.80 | 3.00 | 4.30 | 3.00
Constraints | 4.00 | 3.00 | 3.30 | 4.00 | 3.30
Usability | 3.80 | 3.60 | 3.30 | 4.60 | 2.00
Support / Community | 4.20 | 3.70 | 3.50 | 4.50 | 2.80 
Security | 4.50 | 3.30 | 3.30 | 4.30 | 3.00
Complexity | 3.80 | 2.80 | 3.70 | 4.20 | 2.20
Average | 3.82 | 3.39 | 3.25 | 4.06 | 2.47

#### Framework Evaluation
We are most familiar with Java, which explains the higher skill average for Java Spring Boot, but the MEAN and MERN stacks are the most popular for creating single page applications. Their popularity, as well as their large support communities, contributed to their relatively high averages, as we consider support availability to be an important non-functional requirement. Both MEAN and MERN allow for scaffolding, but MERN's performance is more efficient due to its smaller library. One distinct advantage that both MEAN and MERN have over other frameworks is that both backend and frontend frameworks are javascript-based, which may lower the learning curve and facilitate communication between the frontend and backend.

#### Documentation Evaluation
Because we will primarily be using GitHub to store our documentation, we feel that Markdown (.md) or text (.txt) are the best formats to use. Due to ease of learning, the text formatting features of Markdown, as well as its popularity on GitHub, we think that Markdown is a better format to use than text.

### Backend Team

Technology | MEAN | Java Spring Boot | Python Django | MERN | Clojure | Play Framework | Python Flask
--- | --- | --- | --- | --- | --- | --- | ---
Skills | 4.00 | 3.60 | 4.00 | 4.00 | 2.00 | 3.00 | 4.00
Features | 4.50 | 3.60 | 4.00 | 4.50 | 4.00 | 3.50 | 4.00
Constraints | 4.30 | 4.00 | 4.00 | 4.30 | 3.00 | 3.50 | 4.00
Usability | 4.50 | 4.00 | 4.00 | 4.30 | 3.00 | 3.00 | 4.00
Support / Community | 5.00 | 4.00 | 5.00 | 4.00 | 3.00 | 4.50 | 5.00
Security | 3.00 | 5.00 | 3.50 | 3.50 | 4.00 | 4.50 | 3.00
Complexity | 3.00 | 2.00 | 3.00 | 3.00 | 4.00 | 3.00 | 3.00
Average | 4.00 | 3.70 | 3.90 | 3.90 | 3.30 | 3.60 | 3.90

#### Framework Evaluation
After evaluating each framework we feel that the MEAN Stack would be best suited for development. In our experience with MEAN we have found that it is highly portable and highly scalable. Javascript is a familiar language that offers great flexibility in terms of its applications and there exists a rich community full of support.							

#### Documentation Evaluation
Our team prefers markdown(.md) for documentation purposes. Markdown has a simple syntax and is quite intuitive. It is well-formatted and portable too. It is relatively fast to load and edit.							

#### Hands-on Evaluation
We tried creating the login app with node.js and python django. Both are interesting and rich in libraries. Yet, we as a team, would like to work with nodejs due to the advantages mentioned earlier.							

### DevOps Team

### Frontend Selection

The class voted to make a section between the three frontend tools: (a) Angular, (b) VueJS, and (c) ReactJS.  

Technology | 1st | 2nd | 3rd | Total |
--- | --- | --- | --- | --- |
Angular | 9 | 13 | 5 | 58 |
VueJS   | 15 | 8 | 6 | 67 |
ReactJS | 5 | 6 | 16 | 43 |

Total is counted as 1st place gets 3 points, 2nd place gets 2 points, and 3rd place gets 1 point.

## Conclusion

After analysis of the various development platforms and tools, we've arrived at the following tools:

- Backend:
- Frontend: 
- Middleware:

## Code Management (SCM)

We've unanimously decided that `Github` is to tool of choice for configuration manage (CM) and also for project management (PM). 