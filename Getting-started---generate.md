Now that we have our proto files we need to generate our go code based off of them.  
  
For this we will work in the branch `gen`.  
  
In order to generate bindings based off our proto files we leverage the `protoc` compiler we downloaded earlier.  
  
In our root package we can run 
```
protoc --go_out=. --go_opt=paths=source_relative --go-grpc_out=. --go-grpc_opt=paths=source_relative proto/hello.proto
```
This is a command which will generate our server, models, and bindings for all of our proto files.  Typically this will be pulled into a build system automatically.  
  
After running this commands we can `cd proto/` and see our generated files.  
  
These files provide us interfaces for our GRPC server as well as wiring and serialization.  
  
Let's go wire these up into a go server.  

First we need to do something a little hacky to wire up our go classes.
First inside the `proto` folder do a `go init mod example/grpc/hello`
Then a `go mod tidy`
Next inside of our `go.mod` at the top level paste
`require example/grpc/hello v1.0.0`
and
`replace example/grpc/hello v1.0.0 => ./proto`  
  
This is pointing our go module to our local folder.

Inside `server/` create a file called `server.go`.  
  
Let's do a little of copy and paste.
First add
```go
package main

import (
	"context"
	"flag"
	"fmt"
	"log"
	"net"

	pb "example/grpc/hello"

	"google.golang.org/grpc"
)

var (
	port = flag.Int("port", 50051, "The server port")
)

type server struct {
	pb.UnimplementedHelloServer
}
```

Then a main as follows
```go

func main() {
	flag.Parse()
	lis, err := net.Listen("tcp", fmt.Sprintf(":%d", *port))
	if err != nil {
		log.Fatalf("failed to listen: %v", err)
	}
	s := grpc.NewServer()
	pb.RegisterHelloServer(s, &server{})
	log.Printf("server listening at %v", lis.Addr())
	if err := s.Serve(lis); err != nil {
		log.Fatalf("failed to serve: %v", err)
	}
}
```

This is just doing some bootstrapping of setting up a server which listens on our ports locally, and registers our Hello server given our code gen'd code.  
  
The main part is now to add our function to our server.  
  
Next let's add a stub for our service's function
```go
func (s *server) Echo(ctx context.Context, in *pb.Input) (*pb.Output, error) {

}
```

Essentially here we are specifying our function, on the server struct called Echo, which takes in our input object from our pb import, and produces an Output object and an error.  
  
To implement this let's build out the function by simply returning an Output object with the output field's value being the input message twice.

We can simply do `return &pb.Output{Output: in.GetInput() + in.GetInput()}, nil`  
  
This is essentially creating and returning the Output object which was code-gen'd with the Output value being the input doubled.  
  
We can also add a log here for when this function is called  
`log.Printf("Received: %v", in.GetInput())`  
  
Next, let's call the server.  
We can setup a simple go client in order to do so.  
  
We can do a simple copy paste here.  
  
```go
package main

import (
	"context"
	"flag"
	"log"
	"time"

	pb "example/grpc/hello"

	"google.golang.org/grpc"
	"google.golang.org/grpc/credentials/insecure"
)

const (
	defaultInput = "example"
)

var (
	addr  = flag.String("addr", "localhost:50051", "the address to connect to")
	input = flag.String("input", defaultInput, "input to server")
)

func main() {
	flag.Parse()
	// Set up a connection to the server.
	conn, err := grpc.Dial(*addr, grpc.WithTransportCredentials(insecure.NewCredentials()))
	if err != nil {
		log.Fatalf("did not connect: %v", err)
	}
	defer conn.Close()
	c := pb.NewHelloClient(conn)

	// Contact the server and print out its response.
	ctx, cancel := context.WithTimeout(context.Background(), time.Second)
	defer cancel()
	r, err := c.Echo(ctx, &pb.Input{Input: *input})
	if err != nil {
		log.Fatalf("could not greet: %v", err)
	}
	log.Printf("Received: %s", r.GetOutput())
}
```

This is essentially reading from command line, connecting to our server, and calling the GRPC service.  
  
We can see that we create a client and call the Echo function with an input.  
  
Just like this we are calling a function but we are actually talking over a server.  
  
To test this out, in one terminal we do a `go run server/server.go` and see our server booting up.  
  
In another we run `go run client/client.go --input=Test!`  
  
We should see in our server logs
```
2022/09/15 15:29:08 server listening at [::]:50051
2022/09/15 15:29:11 Received: Test!
```

And in our client logs
```
2022/09/15 15:29:48 Received: Test!Test!
```
  
Now we have a basic server client up and running!
