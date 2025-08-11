## test - Unit testing framework
### In Flutter, the primary tool for unit testing is also the [test](https://docs.flutter.dev/cookbook/testing/unit/introduction) package
The test package provides the core framework for writing unit tests

1. Add the test or flutter_test dependency.
2. Create a test file.
3. Create a class to test.
4. Write a test for our class.
5. Combine multiple tests in a group.
6. Run the tests.
### 1. Add the test dependency
The test package provides the core functionality for writing tests in Dart. This is the best approach when writing packages consumed by web, server, and Flutter apps.

To add the test package as a dev dependency, run flutter pub add: flutter pub add dev:test

### 2. Create a test file
In general, test files should reside inside a test folder located at the root of your Flutter application or package. Test files should always end with _test.dart, this is the convention used by the test runner when searching for tests.

### 3. Create a class to test
Next, you need a "unit" to test. Remember: "unit" is another name for a function, method, or class. For this example, create a Counter class inside the lib/counter.dart file. It is responsible for incrementing and decrementing a value starting at 0.
```
  int value = 0;

  void increment() => value++;

  void decrement() => value--;
} 
```
### 4. Write a test for our class
Inside the counter_test.dart file, write the first unit test. Tests are defined using the top-level test function, and you can check if the results are correct by using the top-level expect function. Both of these functions come from the test package.
```
// Import the test package and Counter class
import 'package:counter_app/counter.dart';
import 'package:test/test.dart';

void main() {
  test('Counter value should be incremented', () {
    final counter = Counter();

    counter.increment();

    expect(counter.value, 1);
  });
}
```
### 5. Combine multiple tests in a [group](https://api.flutter.dev/flutter/flutter_test/group.html)
If you want to run a series of related tests, use the flutter_test package group function to categorize the tests. Once put into a group, you can call flutter test on all tests in that group with one command.
```
import 'package:counter_app/counter.dart';
import 'package:test/test.dart';

void main() {
  group('Test start, increment, decrement', () {
    test('value should start at 0', () {
      expect(Counter().value, 0);
    });

    test('value should be incremented', () {
      final counter = Counter();

      counter.increment();

      expect(counter.value, 1);
    });

    test('value should be decremented', () {
      final counter = Counter();

      counter.decrement();

      expect(counter.value, -1);
    });
  });
}
```
### 6. Run the tests
Now that you have a Counter class with tests in place, you can run the tests.

Run tests using IntelliJ or VSCode The Flutter plugins for IntelliJ and VSCode support running tests. This is often the best option while writing tests because it provides the fastest feedback loop as well as the ability to set breakpoints.

* IntelliJ

Open the counter_test.dart file Go to Run > Run 'tests in counter_test.dart'. You can also press the appropriate keyboard shortcut for your platform.

* VSCode

Open the counter_test.dart file Go to Run > Start Debugging. You can also press the appropriate keyboard shortcut for your platform.