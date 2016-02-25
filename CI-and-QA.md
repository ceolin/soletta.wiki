Continuous Integration and Quality Assurance are important development practices and we take them very seriously on Soletta development.

To help us to keep code quality we're using a few processes, tools and web services

### Code review

Every single commit should be reviewed before integration to Soletta's 'master' branch.

It's done on github, following [these instructions](https://github.com/solettaproject/soletta/wiki/Contributing#contributions-flow).

### Semaphore

For each pull request a [semaphoreci](https://semaphoreci.com/solettaproject/soletta) build will be done, check if Soletta is building fine for 3 different build configurations:
  * alldefconfig
  * modconfig
  * allyesconfig

For each of this builds many automated tests will be done:
  * check - run numerous unit tests to make sure Soletta internals are in good shape (tests at src/tests/)
  * check-fbp - to guarantee all flow tests are correctly parsed by **sol-fbp-runner** and behave as expected (tests at src/tests-fbp/)
  * check-fbp-bin - binaries are generated for all previous tests and executed to guarantee code generated with **sol-fbp-generator** work as expected.
  * samples - test if all samples build correctly (samples at src/samples/)
  * check-stub - check if our tool that create stub for node types wasn't broken

Some extra checks are done on submitted code:
 * check-style - make sure new code is following the project's code style
 * doxygen - see if no error is raised when creating C API documentation with doxygen - it should follow [some standards](https://github.com/solettaproject/soletta/wiki/Doxygen-standards)
 * doxy-coverage - see if no exposed C API is lacking documentation

Also every time a PR lands on master branch, it's built and all the previous steps are done, but not only 64bits architecture, also on 32bits.

If any issue is detected on PRs, it must be fixed before integration to 'master' branch.

If any issue is found on 'master' branch, what should be a rare situation given all PRs are tested first, Soletta developers should fix it immediately.

### Coverity

Even with many flags to show errors in the compiler, running hundreds of tests and doing manual code review, some issues may pass and end up on 'master' branch.

Once a day 'master' branch is scanned by [Coverity](https://scan.coverity.com/projects/5517), a static analysis tool.
When issues are found this service notify Soletta developers, that promptly fix them. 

If you need access to it, please let us know.

### Bug reporting

We ask to any QA person, developer or user that finds any issue or behavior that doesn't seem correct to fill an issue on github.

There are [some steps](https://github.com/solettaproject/soletta/wiki/How-to-report-an-issue) that may be taken to help Soletta's team to solve them as fast as possible.

### Fuzzing

Some engineers run fuzz tests to guarantee Soletta's inputs are well validated.

We're working on making them more open to public, so stay tuned for more about this subject in a near future.