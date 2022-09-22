In order to call our grpc server on the client we now need to generate client bindings for our flutter app.  
  
We will be working on the branch `grpc-flutter` to do so.  
  
Just like we did for GO, we need to generate our models and server, but this time in DART for flutter.  
  
To do this we can do a similar command we did with go.
  
Let's make a dart out folder.  
`mkdir dart_out`  
  

We can run: 
```
protoc --dart_out=grpc:dart_out -Iproto proto/hello.proto 
```  
  
Now we have binding classes for dart.  
  
Let's copy and paste them into our app 
`cp -r dart_out example_grpc/lib`  
Then we need some packages for flutter so we add  
`flutter pub add grpc`  
and run 
`flutter packages get`  
  
Inside of our flutter app we now need to connect to the server, call the service, and display the result.  
  
To do this we need to create a `StatefulWidget`.  
  
In flutter a StatefulWidget allows your render to change based on state changes.  
  
We want to display text so we make a `Controller` StatefulWidget which in it has a `TextState` class
```dart
class Controller extends StatefulWidget {
  const Controller({Key? key}) : super(key: key);

  @override
  TextState createState() => TextState();
}
```

In our TextState class we add a variable for the `textToDisplay` as well as a function to change the state, which calls the `setState` function.  
  
```dart
class TextState extends State {
  String textToDisplay = "None";
  changeText(String text) {
    setState(() {
      textToDisplay = text;
    });
  }
```  
  
Now, we can shift our UI pieces into this Widget's build function.  
  
```dart
@override
  Widget build(BuildContext context) {
    return Scaffold(
        body: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          crossAxisAlignment: CrossAxisAlignment.center,
          children: [
            TextField(
              decoration: InputDecoration(
                  suffixIcon: IconButton(onPressed: () {
                    print("nothing");
                  },
                      icon: const Icon(Icons.send))
              ),
            )],
        ));
  }
```  
  
In order to listen to the text input's text we need a `TextEditingController` which we create as a variable inside the widget.  
`var controller = TextEditingController();`  
  
Then we pass this to the textField  
```dart
TextField(
              controller: controller,
```  
  
This allows us to get the text input via `controller.text`.  
  
Lastly, we need to fill out our onPressed function.  
To do this we first need to get a connection to our GRPC server.  
The Dart GRPC library provides us with a `ClientChannel` class which we configure with our local IP and server port.  
To get the IP run `ifconfig` locally and search for your `en0` value. 
```dart
ClientChannel channel = ClientChannel(
                        "XXXX",
                        port: 50051,
                        options: const ChannelOptions(
                            credentials: ChannelCredentials.insecure(),
                            idleTimeout: Duration(minutes: 1)
                        ));
```

Then we create our `HelloClient` interface by passing in that channel.  
  
`var service = HelloClient(channel);`  
  
In order to call the service, we need to create our input message object, using the generated bindings and the text from our controller.  
  
```dart
Input input = Input.create();
input.input = controller.text;
```  
  
Then we simply call our service, leveraging the await functionality in DART.  
  
`await service.echo(input)`  
and get the output field by doing  
`(await service.echo(input)).output`  
  
We want to update our state with this value so we can wrap the await in the `changeText` function call.  
`changeText((await service.echo(input)).output);`  
  
And lastly, we want to display the text.  
To do so we add a simple Text field which reads from our state.  
`Text(textToDisplay)`  
  
Now, when we try it out we can enter text into the text box, press our button, and see the change!  
  
Just like that we are hitting a server just like if we were calling any function!  
  
Full completed app looks as so  
```dart
import 'package:example_grpc/hello.pbgrpc.dart';
import 'package:flutter/material.dart';
import 'package:grpc/grpc.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Flutter Demo',
      theme: ThemeData(
        primarySwatch: Colors.blue,
      ),
      home: const Controller());
  }
}

class Controller extends StatefulWidget {
  const Controller({Key? key}) : super(key: key);

  @override
  TextState createState() => TextState();
}

class TextState extends State {
  String textToDisplay = "None";
  changeText(String text) {
    setState(() {
      textToDisplay = text;
    });
  }

  var controller = TextEditingController();
  @override
  Widget build(BuildContext context) {
    return Scaffold(
        body: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          crossAxisAlignment: CrossAxisAlignment.center,
          children: [
            TextField(
              controller: controller,
              decoration: InputDecoration(
                  suffixIcon: IconButton(onPressed: () async {
                    ClientChannel channel = ClientChannel(
                        "XXX",
                        port: 50051,
                        options: const ChannelOptions(
                            credentials: ChannelCredentials.insecure(),
                            idleTimeout: Duration(minutes: 1)
                        ));
                    var service = HelloClient(channel);
                    Input input = Input.create();
                    input.input = controller.text;
                    changeText((await service.echo(input)).output);
                  },
                      icon: const Icon(Icons.send))
              ),
            ),
            Text(textToDisplay)],
        ));
  }
}
```