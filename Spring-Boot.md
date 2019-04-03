**Spring MVC** is a complete HTTP oriented MVC framework managed by the Spring Framework and based in Servlets. It would be equivalent to JSF in the JavaEE stack. The most popular elements in it are classes annotated with @Controller, where you implement methods you can access using different HTTP requests. It has an equivalent @RestController to implement REST based APIs.

**Spring boot** is a utility for setting up applications quickly, offering an out of the box configuration in order to build Spring powered applications. As you may know, Spring integrates a wide range of different modules in its umbrella, as spring-core, spring-data, spring-web (which includes Spring MVC, by the way) and so on. With this tool you can tell Spring how many of them to use and you'll get a fast setup for them (you are allowed to change it by yourself later on).

If you want to do web application development using Spring, you would use Spring MVC anyway.

**Spring Initializer:**

Three ways

1. From Website start.sprint.io
2. Using curl command
3. Spring initializer plugin for intellij

SPRING_PROFILES_ACTIVE=test mvn spring-boot:run
server.port = 7070 in application.properties file


**SessionStorage**: 

Data stored using sessionStorage do not persist across browser tabs, even if two tabs both contain webpages from the same domain origin. In other words, data inside sessionStorage is confined to not just the domain and directory of the invoking page, but the browser tab in which the page is contained in. Contrast that to session cookies, which do persist data from tab to tab.