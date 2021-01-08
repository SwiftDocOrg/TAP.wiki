# Types

  - [BailOut](./BailOut):
    An error that can be thrown from a test to stop the execution of further tests.
  - [Directive](./Directive):
    An error that can be thrown from a test to reinterpret its outcome.
  - [Outcome](./Outcome):
    The outcome of running a test.
  - [Reporter](./Reporter):
    A class that reports the progress and outcomes of tests
    according to the Test Anything Protocol (TAP).
  - [TAP](./TAP):
    A top-level namespace for the Test Anything Protocol (TAP).
  - [XCTestTAPObserver](./XCTestTAPObserver):
    A custom test reporter that conforms to `XCTestObservation`.

# Global Typealiases

  - [Test](./Test):
    A test that produces an outcome.

# Global Functions

  - [test(*:​*:​file:​line:​)](./test\(_:_:file:line:\)):
    Creates a test from an expression that returns a Boolean value.
  - [test(*:​*:​file:​line:​)](./test\(_:_:file:line:\)):
    Creates a test from a closure that returns a Boolean value.
  - [test(\_:​)](./test\(_:\)):
    Creates a test from a closure that produces an outcome.
