# Introduction
This project utilizes FDC APIs to provide barcode scan and personal recipe service.

Main functions:

* food search by barcode
* food nutrients detail
* personal recipe
* recipe reccomendation
* recipe total calories indication

# Objective

We aim to help users to have a healthy life style by providing detailed food information, including energy and nutrients. This helps track their daily calories intake and manage diets better.

# Video Instruction

Video instruction of the app can be accessd [here](https://drive.google.com/file/d/1J9sSbZeLXpz5ErUVwDuqORIe2ygHU9-B/view?usp=sharing) (This can only access by bu account)

# Learning Process

Wangyi: I've experienced some JAVA development before, but that's on someone else's work. It is new for me to fresh -start a whole springboot project. I figured it out by its official instructions. 

Setting up a server on AWS and a MySQL database was easy. It took time but it was not diffcult. Most of my obstacles came from parsing json and making and receive http requests. I used two differnt ways of parsing json by Gson, parsing json object into a java object or parsing it to a json element. Both works in differnt senarios. Dealing with http requests is a hard one. I tried differnt dependencies including JAVA's http connection, Apache's httpclient and Spring's web client. The one I chose was okhttp. It was the most intuitive to work with and makes the least bugs in this project.  

Siyang: I did some app development with Flutter in the past, but I work in a team, so this is the first time I start a project from design to implementation. There are many things I didn't do myself in my previous projects. One of them is handling API responses. I use a very brutal way: build an entity for each kind of response, but if I have more time, I will try to build a handler to deal with all kinds of responses, and build a separate class so that I can extract all API actions code from the frontend codes. In addition, this is my first to use a null-safety version of Flutter SDK, so some grammars are different and some packages are different. They caused some problems at the beginning of the project. The most annoying problem for me is the lack of design. Developing functions and structures are relatively easy for me in this project, but it's very hard for me to come up with a beautiful UI. Maybe I need to look up more UI format and see what other apps do in the next project.

# Project Technologies

The app is separated by frontend and backend. Frontend is powered by cross-platform framework flutter. Backend is powered by JAVA and springboot framework. 

Server technologies:

* Amazon web service
* MySQL database
  
JAVA technologies:

* Springboot
* Okhttp
* Gson

Frontend technologies:

* json_serializable: ^4.1.0
* json_annotation: ^4.0.0
* image_picker: ^0.8.4
* dio: ^4.0.0
* flutter_barcode_scanner: ^2.0.0
* carousel_slider: ^1.3.1
* flutter_staggered_grid_view: ^0.4.0
* flutter_swiper_null_safety: ^1.0.2
* pie chart structure [source code](https://www.jianshu.com/p/df33f4595ce6)

# Problems and Future Improvement

1. Food detail search is slow and prone to fail. This can be improved by a better search mechanism and a more tolerant response time. 
2. Current food information are all from FDC API, which may slows down the experience. If food informations are cached in our database, user experience can be improved a lot.
3. UI can be updated to a more user-friendly one.
4. User settings need to be finished for user actions.
5. 