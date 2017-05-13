This project is to create a general interface for programming problems, and also to help me learn how to build Spring Boot applications. The documentation here is a random notes that I am taking down about Spring Boot.


# Spring Applications (Boot)

## Static Contant

Referencing https://spring.io/blog/2013/12/19/serving-static-web-content-with-spring-boot static content looks like it can exist in three locations:

/META-INF/resources/
/resources/
/static/
/public/

I have chosen to use 'public' and hope that just giving a page HTML content is enough to get things going.  The end goal is to use a AJAX object to submit things to a RESTful interface on the server.

The initial index.html page was based on HTML5 and largely borrowed content from https://www.sitepoint.com/a-basic-html5-template/