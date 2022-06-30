Testing

## What was your testing strategy?

Our testing strategy was to test core functionality to ensure tha we don't make breaking changes when we are collaborating. We tried to use Test Driven Development as much as possible. We also reran the tests whenever we refactored our code.

## Identify the different tests that you were able to perform.
This included unit tests for both the server and client, and integration tests for the UI.

## What testing framework did you use? Did it support your strategy adequately?

The unit testing framework was nice to support the strategy shown in class. All of our unit test follow this method.

Arrange: bring the system under test (SUT) to the starting state.
Act: call the method or methods that you want to test.
Assert: verify the outcome of the above action. This can be based on return values, or some other conditions that you can check.

The TestFx Framework was really nice as it allows us to test JavaFX UI elements with a automated bot called FxRobot. This ensured that our application worked from a user's perspective.

