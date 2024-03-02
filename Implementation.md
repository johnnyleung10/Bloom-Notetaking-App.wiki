# Software Development Practices

* Unit Testing and Integration Testing
  * We ensured to test code as much as possible and wrote a total of 59 test cases. 
  * We wrote tests to ensure we did not introduce regressions when adding substantial features or editing code written by another team member.

* Refactoring
  * After each sprint, we spent a few days refactoring our code. The goal was to reduce technical debt and position ourselves for a more efficient sprint by building on top of a cleaner foundation.

* Pair Programming
  * For large tasks such as setting up the Spring backend, we used pair programming. The goal of this practice was to overcome obstacles faster and ensure correctness when writing critical code such as database schemas.

* Code Reviews
  * We created merge requests for large branch merges and had one teammate who did not work on the branch read over the code before merging it. This allowed for a more objective review of the code as well as a fresh set of eyes to spot any bugs.

We found integration tests to be especially effective in our app development. For example, when one teammate edited a piece of code, the integration test for restoring a deleted note was suddenly failing. The two teammates then investigated why this was happening and resolved the issue. Without this integration test, the bug may not have been found.

We did not identify any software development practices that were not beneficial to our team. All practices mentioned above were useful in ensuring code quality and development speed.