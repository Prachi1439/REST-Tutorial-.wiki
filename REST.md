REST For Beginners

Table of content

1.  [What is REST ](#What-is-REST)

1. # What is REST

**REST** stands for **RE**presentational **S**tate **T**ransfer. It is an architectural style for **Distributed Hypermedia System** and not a standard or protocol. Hence, it can be implemented in a variety of ways. 

A **REST API** or **RESTful** is an application programming interface

REST has its own guiding principle and constraints that must be satisfied if a service interface needs to be referred to as **RESTful**. 

![Rest API](https://github.com/Prachi1439/REST-Tutorial-/blob/main/What-is-Rest-API-02-1.jpg)e. 


## 1. **Guiding principles of REST**

Six guiding principles of REST :

### 1.1 Uniform Interface

Uniform interface simplifies overall system architecture and improves visibility. It can be achieved by,

* Identification of resources
* Manipulation of resources through representation.
* Self-descriptive messages
* Hypermedia as the engine of application state

### 1.2 Client-server

The client-server design pattern enforces the separation of concerns. This helps the client and the server components evolve independently. 

### 1.3 Stateless

Statelessness ensures that each request from the client to the server contains all of the necessary information that can help to understand and complete the request.

### 1.4 Cacheable 

The cacheable response gives the client application the right to reuse the response data later for equivalent requests for a specified period.

### 1.5 Layered system

The layered system style allows an architecture to be composed of hierarchical layers by constraining component behavior.

### 1.6 Code on demand 

REST allows client functionality to extend by downloading and executing applets or scripts. 


***


# 2. What is Resource

A **Resource** is a key **abstraction of information** in REST. It can be a document or image, a temporal service, a collection of other resources, or a non-virtual object. The state of the resource, at any given point, is knowns as resource representation.

![Concept Resource](https://github.com/Prachi1439/REST-Tutorial-/blob/main/conceptsresource.png)

## Resource representation

The resource representations are consist of **DATA**, a **METADATA** that describes the Data, and **hypermedia links**. It is similar to an object instance in an object-oriented programming language.

The resource is first identified using Resource Identifiers. Once identified it can be represented in any standard format such as Text, JSON, or XML. This will help the server send the resource in a given format that can be easily understood by the client.

For e.g here user is a resource that is represented in XML format

 <user>
   <id>1</id> 
   <name>Mahesh</name>
   <profession>Teacher</profession>
</user>  

However in JSON it will be represented as 

{ 
   "id":1, 
   "name":"Mahesh", 
   "profession":"Teacher" 
}


***

# 3. REST Request

Developers follow certain rules while working with REST API. One such rule is that a piece of data ( resource) can be obtained when they are linked to a specified URL. Each URL is known as a **Request** and data that is sent back is known as **Response**.

A Request is made up of four things. 

1. The Endpoint
1. The Methods
1. The Headers
1. The Body

**1. The Endpoint**

The Endpoint is the requested URL by the user and is written as 

root-endpoint/?

e.g The root-endpoint of Github API is https://api.github.com while 

    The root-endpoint of Twitter API is https://api.twitter.com

**Query Parameter**

The final part of the endpoint is **query parameters(QP)**. QP allows users to modify the request with key-value pairs such as (?) and (&). QP alwayd begins with (?) and ends with (&.

e.g ?query1=value1&query2=value2

The following link to GITHUB will fetch all the repositories created by me.

https://github.com/Prachi1439?tab=repositories

Here the **endpoint** is https://github.com/Prachi1439 with /Prachi1439 is a **path** to get the repositories.

**2. The Method**






    




  




