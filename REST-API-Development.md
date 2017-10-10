## Overview
* REST == Representational State Transfer 
* Resource based
* Representations
* Six Constraints: 
1. Uniform interface
2. Stateless
3. Client server
4. Cacheable
5. Layered system
6. Code on demand

## Resource Based 
* Things vs actions
* Nouns vs verbs 
* Versus SOAP-RPC
* Identified by UIRs 
1. Multiple UIRs may refer to same 
* Separate from their representation(s)

## Representations
* How resources get manipulated 
* Part of the resource state 
1. Transferred between client and server 
* Typically JSON or XML 
* Example: 
1. Resource: person (Todd)
2. Service: contact information (GET)
3. Representation: 
3.1 name, address, phone number
3.2 JSON or XML format

## Uniform Interface 
* Defines the interface between client and server 
* Simplifies and decouples the architecture 
* Fundamental to RESTful design 
* For us this means: 
1. HTTP verbs (GET, PUT, POST, DELETE)
2. URIs (resource name)
3. HTTP response (status, body)

## Stateless 
* Server contains no client state 
* Each request contains enough context to process the message 
1. Self-descriptive messages 
* Any session state is held on the client 

## Cacheable 
* Server responses (representations) are cahcheable
1. Implicitly
2. Explicitly 
3. Negotiated

## Client-Server 
* Assume a disconnected system
* Separation of concerns
* Uniform interface is the link between the two 

## Layered System
* Client can't assume direct connection to server 
* Software or hardware intermediaries between client and server
* Improves scalability

## Code on Demand (Optional)
* Server can temporarily extend client
* Transfer logic to client 
* Client executes logic 
* For examples:
1. Java applets
2. JavaScript snippets e.g. JSfiddle, codepen
* The only optional constraint

## Summary
* Violating any constraints other than Code on Demand means service is not strictly RESTful
* Example: three legged OAUTH2
* Compliance with REST constraints allows:
1. Scalability 
2. Simplicity 
3. Modifiability
4. Visibility 
5. Portability
6. Reliability

### Reference link - http://www.restapitutorial.com/lessons/whatisrest.html