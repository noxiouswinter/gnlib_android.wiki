## Prerequisites 
Include the following to the deoendencies section of the Gradle build file of your app's module.
    a. "compile 'com.jinais.android:gnlib-android:1.0.1+@jar'"
    b. "compile 'com.google.code.gson:gson:1.7.2'"
Or alternatively include the binaries to the libs folder of your app's module
    a. [gnlib-android-vX.X.X.jar](https://github.com/noxiouswinter/gnlib_android/releases)
    b. [gson-1.7.2.jar](http://central.maven.org/maven2/com/google/code/gson/gson/1.7.2/gson-1.7.2.jar)

## GNLauncher
GNLauncher makes sending objects/data to an Activity from another Activity etc as easy as calling a function in the Activity with the required data as parameters. It introduces type safety and removes all the hassles of having to serialize, attaching to the intent using string keys and undoing the same at the other end. 

You can also trigger different functionalities in the Activity directly by choosing which method to launch into with the data.

### Usage
Define an interface with the methods you want to call on the Activity to launch.
```java
public interface IPayload {
    public void sayHello(String name, int age);
}
```

Implement the above interface on the Activity to launch into. Also in onCreate, notify GNLauncher when the Activity is ready to be called into.
```java
public class Activity_1 extends Activity implements IPayload {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        //Notify GNLauncher when the Activity is ready. 
        GNLauncher.get().ping(this);
    }

    @Override
    public void sayHello(String name, int age) {
        Log.d("gnlib_test", "Hello " + name + "! \nYour age is: " + age);
    }
}
```

In the other Activity(or anywhere outside Activity_1 and with a context), get a proxy to the above Activity and call any method with the desired parameters.
```java
public class Activity_2 extends Activity {
    public void onClick(View v) {
        ((IPayload)GNLauncher.get().getProxy(this, IPayload.class, Activity_1.class)).sayHello(name, age);
    }
}
```

The first Activity will be launched and the method called into with the required parameters.

## GNStateManager
GNStateManager makes saving and retrieving the state/fields of an Activity etc as easy as just annotating the required fields and adding a call to the GNStateManager in the OnCreate and OnPause methods. Custom objects are supported and their fields can be selectively saved/retrieved too.

### Usage
In your Activity, annotate the fields you need to persist with the '@GNState' annotation.
```java
public class TestActivity extends Activity {

    @GNState
    private StudentInfo studentInfo;
```
Also annotate the **class definition and the required fields** of any custom object.
```java
@GNState
public class StudentInfo {

    @GNState
    public String name;

    @GNState
    public int age = 0;
}
```
In the onCreate method of the Activity, initialize GNStateManagerFactory(you need to do this only once anywhere) and pass in the Activity object to the retrieve function. 
```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    //Required only once.
    GNStateManagerFactory.init(this);
    //Populate this object with the state field objects.
    GNStateManagerFactory.get().retrieve(this);
}
```
Also in the onPause function, call the store function with the Activity object.
```java
@Override
protected void onPause() {
    GNStateManagerFactory.get().store(this);
    super.onPause();
}
```
### Limitations
GNStateManager will work **only with SINGLE_TOP Activities** or classes that are singletons. The state objects like the StudentInfo in above example does not need to be singletons. 