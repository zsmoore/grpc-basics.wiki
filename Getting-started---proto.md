Next we will start creating our proto for our service.  
  
We will be working on the proto branch for this.  
  
We want to define a service which echoes back input twice for the user.  
  
We will first create a file in our `/proto` folder called `hello.proto`  
  
The first thing we want to put in our file is the line `syntax = "proto3";` this indicates that we are using [proto version 3 syntax](https://developers.google.com/protocol-buffers/docs/proto3)  
  
Next we want to add an option to specify our go package.  
We choose `option go_package="example/grpc/hello"`.  
Proto allows you to add options which specific protoc plugins can use to modify the output.  
In this case we want to specify the go package for the purpose of importing our code gen'd code.  
  
We also want to specify our proto package by typing `package hello;`.  This allows for imports of proto data structs between files.  
  
For the purpose of GRPC there are 2 main concepts in protobuf.  
Services and Messages.  
Services can be thought of as our `Resources` in Rest.li.  They specify rpc functions with inputs and returns.  
Messages can be though of like our API models.  Which have fields within them and are used to specify inputs / outputs.  
  
Let's start with defining our input and output.  
We want to take in an input string and send back an input string.  
We can start with:
```proto
message InputRequest {
  string input = 1;
}
```

As per the proto spec there are various primitives we can use in our messages.  String being one of them.  
  
We also need to give an ordinal to each of our keys in protobuf.  
These are used by the protobuf serialization to map field names to binary.  
These must be unique and if one is removed, we cannot use the same number for the field or we will break our serialization over the wire.  
  
Next we want to define our output which is very similar.
```proto
message Output {
  string output = 1;
}
```

We are simply returning a string from this method in the service.  
  
Lastly, we want to define our service.  
  
We do so by creating a Hello service with a simple method called Echo which takes in our input and returns an output.  
  
```proto
service Hello {
  rpc Echo (Input) returns (Output) {}
}
```  
This is a simple example but GRPC is very powerful with the types of methods it can do.  
  
GRPC supports 
- unary rpcs (input output from server to client)
- server streaming (server gives data back as it chooses)
- client streaming (client sends a stream of data to server)
- bi-directional streaming (client sends a stream and server returns a stream as it wishes)  
  
Now that we have our proto code, we need to generate the output and implement our server.