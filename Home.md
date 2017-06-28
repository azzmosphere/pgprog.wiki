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

buttons are currently getting build using the http://unicorn-ui.com/buttons/builder/

## Build System

The build system I am using is Gradle because MAVEN and others in general require too much testing.  I have build a few of these now, some that even work.  However have not really taken notes on any of them.  The one here is based upon the following: https://spring.io/guides/gs/actuator-service/

This to note is that most of the spring boot stuff likes you to install the 'org.springframework.boot' plugin but to do that you need to use a build script that has to be at the top.  Groovy is something that is still a mystery to me so taking the advice of the reference literally.

## Main Class

Because a Spring Boot project does not use a Servlet Container to run the a WAR file, it needs a main class.  It is stand alone.  From memory it uses a Jetty Server which implements some TomCat libraries but I am not going to worry too much about what is happening beneath the hood, unless I need too.

For controllers and other components, the @ComponentScan must be used or they just won't appear in the application and nothing will run. Take a look at the Application class for example.

## Views

The views are written in HTML5, I am using the spec https://www.w3schools.com/html/html_form_elements.asp to write the HTML5. The views communicate back to the backend using Ajax.  The first Ajax example that I am using is from http://stackoverflow.com/questions/5289078/parse-json-from-jquery-ajax-success-data this is pretty simple stuff but should create a general idea of how the communication should work.

The AJAX load() method is meant to import a external page. Using this in the main view.

CSS has been developed using SASS.  The reason for this is because it is easier for larger website.  This is a small project but it does not hurt to learn a little bit of common technology.  

Reference: http://sass-lang.com/guide

Most of the configuration has been stolen from https://github.com/fgiannesini/LibSassGradlePlugin I have added a couple of minor changes, to modify the build component.

To compile the CSS the following gradle command can be used:

     gradle compileLibSass

To make life a little easier I am adding compass to the project. This should allow for better formatting of the index page. The reference is https://github.com/robfletcher/gradle-compass, to compile this use the following command

     gradle compassCompile

Other tasks are:
* compassWatch
* compassVersion
* compassConfig

## Challenge Sources

Programming challenges to be solved are currently getting sourced from http://www.ideserve.co.in/learn/shortest-palindrome but more sources will be added.

## Controllers

Currently there is a base controller and each controller is a sub class of ControllerBase.  By doing this code grows as each new challenge is added that offers little value in actually solving the challenge. A better strategy is to have a generic controller that can configure the view depending on a request:


`     @RequestMapping(value = "/challenges/{id}", method = RequestMethod.POST)`
     `@PathVariable("id") long id) {`
     `public @RequestBody HashMap process(
     `   @RequestParam(value="inputJson"))

The ID variable represents the challenge that is to be solved. A factory will be used to implement the actual challenge concrete class.

The inputJson is converted to a HashMap that can be used to supply the challenge's 'putInput()' method. The controller can be ignorant to what the actual arguments in the JSON object are, hence encouraging loose coupling.

reference: http://www.baeldung.com/spring-requestmapping

A second controller should be introduced at some stage that will configure the views. This way the amount of HTML5 can be reduced.

## JVM Configuration

The bigger maths problems are causing the JVM to have a heart attack when it comes to memory.  It may be necessary to allow more memory.  Because I have all ready forgotten this, the reference is http://www.journaldev.com/4098/java-heap-space-vs-stack-memory

Stack memory can be increased in InteliJ by providing the following options:

    -Xms<size>

heap memory is configured using
    -Xmx<size>

## Configuration

Configuration is derived from two sources the __application.properties__ file that is located in the __resources__/__properties__ directory.  This points to XML files that use JAXB, see reference: http://www.oracle.com/technetwork/articles/javase/index-140168.html#xmp1 

Each challenge is configured using the challenges.xml file which is pointed to by the applications.properties file.

see reference: https://en.wikipedia.org/wiki/Java_Architecture_for_XML_Binding

Practical reference: https://www.mkyong.com/java/jaxb-hello-world-example/

Example of using JAXB for creating multiple objects in a array:

http://stackoverflow.com/questions/13178824/unmarshal-xml-into-arrays

This site can be used to convert XML into XSD files, very handy
https://www.freeformatter.com/xsd-generator.html#ad-output

Dynamically loading classes can be performed like follows:

http://tutorials.jenkov.com/java-reflection/dynamic-class-loading-reloading.html