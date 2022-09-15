[GRPC](https://grpc.io/) is a technology which allows the usage of calling APIs as if they were calling a simple function.  
  
GRPC servers define multiple services which specify methods with returns and parameters.  
The server will define these interfaces, and implement them.  
Then the client will receive code-gen'd 'stubs' which can then be callable without any wiring on the client side.  
  
These stubs have multi language support where we can define our service and generate the implementation in say C++.  
Then consume them in say java in an android client.  
  
GRPC uses [protocol buffers](https://developers.google.com/protocol-buffers/docs/overview) for the purpose of defining services and models.  
A parallel in Rest.li would be our [PDL for models](https://linkedin.github.io/rest.li/pdl_schema) and [Resources for endpoints](https://linkedin.github.io/rest.li/modeling/modeling).  
GRPC uses protocol buffer schemas for both of these.  
  
For this exercise we will boot up a simple GRPC server using [GO](https://go.dev/).  We will then integrate this into a simple [flutter](https://flutter.dev/) app.

Next we will talk about bootstrapping our GO server as well as protocol buffers.
