# In many to many added
	@Fetch(value = org.hibernate.annotations.FetchMode.SUBSELECT)

# All the fetch type are now 
    FetchType.EAGER
Not Lazy

# If you want to remove some specific field from the json response then You can achieve it by this
   https://stackoverflow.com/questions/23101260/ignore-fields-from-java-object-dynamically-while-sending-as-json -from-spring-mvc


# Springboot Notes
* 1. * https://www.youtube.com/playlist?list=PLzS3AYzXBoj8UcLsBN3UXd7Nf1T4ZyJa0
* 1. * https://stackoverflow.com/questions/3297048/403-forbidden-vs-401-unauthorized-http-responses 

# Architecture

UI:  user controller.    =====> Req and Response Model
Business :   User Service and user service implementation ====> UserDto
Db:                UserRepository. ====> EntityClass


ReqModel  <—> Dto <—> Entity
RespModel

@component 
Custom java class like util


@Autowired
Used to add other file in another class or file

# spring boot security starter
After adding security, u can’t contact end point
Using generated security password: 7b3b11d8-f30f-4cf0-886c-86af42015880

# only one method will be public
  Example Create Method

# Path variable vs path param



# using bean like this, you can access Any class like this
		UserService userService = (UserService) SpringApplicationContext.getBean("userServiceImpl");


==> mvn clean => to remove generated jar/war files from target folder
#Run from Terminal
   cd /Users/baps/SpringSTSWorkspace/mobile-app-ws
   mvn install
   mvn spring-boot:run 
               
#Run application as Java application
   cd /Users/baps/SpringSTSWorkspace/mobile-app-wfd
   mvn install
   mvn spring-boot:run 
   cd target
   cp mobile-app-ws-0.0.1-SNAPSHOT.jar /Users/baps/Desktop
   cd /Users/baps/Desktop
   java -jar mobile-app-ws-0.0.1-SNAPSHOT.jar

# Create WAR , web application archive file, to deploy in apache Tomcat

STOMP

https://www.youtube.com/playlist?list=PLzS3AYzXBoj8UcLsBN3UXd7Nf1T4ZyJa0
https://www.callicoder.com/spring-boot-rest-api-tutorial-with-mysql-jpa-hibernate/


CORS = > Cross origin Resource sharing


JPQL  QUERY are platform independent.  => so it will work even u change environment, like oracle, mysql, mussel

# Set custom header

@RequestMapping(value="/car/{carId}", method = RequestMethod.Get)
@ResponseBody
public Car getCarById(@PathVariable("carId") String Id, HttpServletResponse response) {

    response.setHeader("X-Special-Header", myCar.getEcoLabel());
    //get the car
    return myCar;
}



  