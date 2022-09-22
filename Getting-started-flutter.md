Next we will start working on the flutter portion of our app.  
  
We will be working on the `flutter` branch for this.  
  
First we need to follow the instructions to install flutter.  
  
We can use `brew install flutter` to do so.  
We then run `flutter doctor` in order to bootstrap flutter and install / accept any tools needed.  
  
Once we have flutter bootstrapped we can run `flutter create example_grpc` in our root directory.  
  
For this example we will use android studio to develop.  
Open up the folder in android studio.  
  
And then install any plugins you are prompted with.  
  
Once we have that up and running, simply create or open one and run `flutter run` in the app folder to see our sample app.  
  
Let's rip out most of the sample code and have a simple page that says has a textInput and button
  
We can have our code look as follows:
```dart
import 'package:flutter/material.dart';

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
      home: Scaffold(
          body: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              crossAxisAlignment: CrossAxisAlignment.center,
              children: [
                TextField(
                  decoration: InputDecoration(
                  suffixIcon: IconButton(onPressed: (){
                    print('nothing');
                  }, icon: const Icon(Icons.send))
        ),
      )],
    )));
  }
}
```

Next we need to pull the grpc client into our flutter app.