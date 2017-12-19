Welcome to the spring-tech-features wiki!

## **Stand up a Eureka Service Registry**

- Use Spring Cloud’s @EnableEurekaServer to standup a registry that other applications can talk to. This is a regular Spring Boot application with one annotation added to enable the service registry.

- `spring-service-registry -> org.ssr.tech.premier.service.registry.ServiceRegistryApplication`

- By default, the registry will also attempt to register itself, so you’ll need to disable that, as well.
Add some properties to your **spring-service-registry** -> /src/main/resources/application.properties to handle all of these requirements.

               server.port=8761

               eureka.client.registerWithEureka=false
               eureka.client.fetchRegistry=false

## **Stand up a Config Server**

-  Use Spring Cloud’s @EnableConfigServer to standup a config server that other applications can talk to. This is a regular Spring Boot application with one annotation added to enable the config server.

- `spring-config-server -> org.ssr.tech.premier.config.server.ConfigServerApplication`

- Specify the "native" profile in the Config Server in spring-config-server -> src/main/resources/application.properties. 
  This loads the config files from the local classpath or file system

- Make sure to also specify a different server.port value to avoid port conflicts when you run both this server and another Spring Boot application on the same machine.

      spring.profiles.active=native
      server.port=8888
  
  
## **Talking to the Registry**

-  Let’s stand up a client that both registers itself with the registry and uses the Spring Cloud DiscoveryClient abstraction to interrogate the registry for it’s own host and port. The @EnableDiscoveryClient activates the Netflix Eureka DiscoveryClient implementation. 

- `customer-service -> org.ssr.tech.premier.customer.CustomerServiceApplication` 
- `address-service -> org.ssr.tech.premier.address.service.AddressServiceApplication`
-  `spring-zuul -> org.ssr.tech.premier.zuul.SpringZuulApplication`

- Add below properties to application's /src/main/resources/application.properties to registers itself with the registry and uses the Spring Cloud DiscoveryClient.

      eureka.client.serviceUrl.defaultZone=${EUREKA_URI:http://localhost:8761/eureka}
      eureka.client.instance.preferIpAddress=true

## **Reading Configuration from the Config Server using the Config Client**

-  Let’s stand up a new Spring Boot application that uses the Config Server to load its own configuration

- The properties to configure the Config Client must necessarily be read in before the rest of the application’s configuration is read from the Config Server, during the bootstrap phase. 

- Specify the client’s _spring.application.name_ and the location of the Config Server _spring.cloud.config.uri_ in _/src/main/resources/bootstrap.properties_

- _customer-service_

    `spring.application.name=customer-service`
    `spring.cloud.config.uri=http://localhost:8888`

- _address-service_

  `spring.application.name=address-service`
  `spring.cloud.config.uri=http://localhost:8888`

- Properties for customer-service and address-service are created in spring-config-server -> /src/main/resources/config as listed below

    * address-service.properties
    * customer-service-dev.properties
    * customer-service-uat.properties
    * customer-service-prod.properties
    * customer-service.properties

- Always property file name should match with application name. 
   * {application-name}.properties
   * {application-name}-{profile}.properties

- When  customer-service is run with specific profile as -Dspring.profiles.active=dev , then customer-service-dev.properties will be picked on application startup.

- For address-service application.properties is not created in address-service -> /src/main/resources/. When the application is starting it will pick up address-service.properties as default properties.

## **Routing and Filtering**

- Spring Cloud Netflix includes an embedded Zuul proxy, which we can enable with the @EnableZuulProxy annotation. This will turn the Gateway application into a reverse proxy that forwards relevant calls to other services

- spring-zuul -> org.ssr.tech.premier.zuul.SpringZuulApplication

- To forward requests from the Gateway application, we need to tell Zuul the routes that it should watch and the services to which to forward requests to those routes. We specify routes using properties under zuul.routes in src/main/resources/application.properties

- spring-zuul -> src/main/resources/application.properties

 `zuul.routes.customer.path=/customer/**`

 `zuul.routes.customer.serviceId=customer-service`

 `zuul.routes.address.path=/address/**`

 `zuul.routes.address.serviceId=address-service`

- spring-zuul is configured with port 9300

- Accessing  http://localhost:9300/customer/greeting will hit customer-service greeting api http://localhost:9100/greeting
- Accessing  http://localhost:9300/address/greeting will hit address-service greeting api http://localhost:9200/greeting 