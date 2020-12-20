Contract testing is a means of verifying that a [[TestDouble]] adheres to the same [[BehavioralContract]] as the [[UnitOfCode]] it stands in for.

The general principle of contract testing is that the same suite of tests ought to pass when run against the production implementation of a system *or* against the [[Fake]] implementation used in testing.

If you use [[TestDouble]]s but don't contract-test them or write [[IntegrationTest]]s, it's more likely that you'll find yourself in a situation where all your [[UnitTest]]s pass but the system as a whole doesn't work.

Contract tests have many of the same benefits as [[IntegrationTest]]s, since they can alert you to cases where the pieces of the system won't work together.

## Tools

RSpec's shared example groups let one easily run a suite of tests against two different subjects. This makes contract testing easier.