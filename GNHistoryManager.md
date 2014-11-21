GNHistoryManager helps in storing and retrieving the History of the State of a class. You can use it to switch back and forth from History or to step through it. The History will also persist across sessions.

###Usage
Mark the fields of your class representing it's State with the @GNState annotation.
```java
public class HistoryActivity extends Activity {

    @GNState
    String name;
```
Initialize GNHistoryManagerFactory and get an instance of GNHistoryManager.
```java
GNHistoryManagerFactory.init(this);
GNHistoryManager gnHistoryManager = GNHistoryManagerFactory.get();
```
Somewhere in the class when the current State of the class makes sense to be captured as a part of it's History, add the current object to the History manager.
```java
gnHistoryManager.addHistory(this);
```
Somewhere in the future where the previously saved State needs to be retrieved, retrieve it as follows. The position in history will range from 1 to as many States that have been added to the History till then.
```java
gnHistoryManager.stepIntoHistory(positionInHistory, this);
```
The current State of the class will be captured temporarily and the State of the class switched to the corresponding State in History.

The history can be stepped through backwards,
```java
gnHistoryManager.stepBackInHistory(this);
```
and forward.
```java
gnHistoryManager.stepForwardInHistory(this);
```

Finally the history can be stepped out of.
```java
gnHistoryManager.stepOutOfHistory(this);
```
The temporarily stored State before stepping into the History will be applied back to the class. 




