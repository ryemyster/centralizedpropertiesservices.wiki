#Welcome to the Centralized Properties Services WiKi!#

## The goal of this project is: ##
To Create a Centralized Event-Driven customizable properties repository for any type of distributed application that can be embedded into any existing application stack as a service. (i.e. Properties as a Service)

The idea is to have a portal to dynamically enter properties values for applications and have those properties sent downstream to any application that requires an update so that changes are instant and prevent application restarts. 

This thought stems from years of working in industry as a consultant  and seeing how many shops still have app properties locally embedded despite trying to use technologies like JMX. Even when properties are stored in a database or a centralized service an application typically still requires a restart to obtain new data. The thought here is to have a hook for services to connect via a queue or web service and pull the changes via REST or receive instant updates in real time via a push (queue).  

The sky is the limit on this but help with the UI and architecting the interfaces to be more dynamic and less code specific would be great.

### THIS PROJECT IS IN DEVELOPMENT ONLY AT THIS TIME###
Currently this is a prototype for an idea to see if the community would be willing to help build this one out. 

###The current integrated technologies are as follows###

1. [REDIS](http://redis.io/)  
2. [Apache Active-MQ](http://activemq.apache.org/)

###To build and deploy###
$> gradle 

###Current Architecture###
Java/Spring Web Application 
Angular JS Web Portal


