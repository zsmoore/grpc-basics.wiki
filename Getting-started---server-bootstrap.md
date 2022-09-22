First we need to setup a server in order to start setting up our GRPC environment and defining our services.  
  
We will be working on the `bootstrap` branch for this exercise.
  
We will choose to do this in GO.  
  
To install go we must first head to the [install page](https://go.dev/doc/install) and download.  

First we install the simple go installer and step through the instructions.  
  
I like to use [VSCode](https://code.visualstudio.com/) with a go support plugin to write go code.  
In order to do so download the [GoLang extension within VSCode](https://code.visualstudio.com/docs/languages/go)  
  
We first need to init our GO module using a simple `go mod init example/grpc`.  
This is setting up our module's package name but since this is a sample use case we don't care to specify it properly since we won't be publishing.  
  
Next we will create a simple hello world file to make sure our environment is setup.  
  
Open up VSCode and create a file `hello.go`  
We add  
```go
package main

import "fmt"

func main() {
	fmt.Println("Hello World")
}
```  
  
As our starting code and in the terminal type `go run .` in order to run our file.  
  
This is not a GO tutorial so we will not touch on exactly what is going on here.  
  
Next, in order to start writing protocol buffers we need to install the following go packages by typing
```
go install google.golang.org/protobuf/cmd/protoc-gen-go@v1.28
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@v1.2
```  
  
Lastly, we need to get the protocol buffer compiler `protoc`.  
We install it from [these instructions](https://grpc.io/docs/protoc-installation/).  
We can simply do a `brew install protobuf` and verify with `protoc --version` to get this.  
Then we need to add go to our path by adding the line `export PATH="$PATH:$(go env GOPATH)/bin"` to our `~/.zshrc`.  
  
Next, let's setup our folder structure to split up between server and proto files.  
  
We add a folder in our project called `proto` and a folder called `server`.  
  
Next we will go into our proto files.