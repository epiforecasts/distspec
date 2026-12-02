## R CMD check results

0 errors | 0 warnings | 0 notes

## Submission timing

This update follows 0.3.1 by four weeks. It fixes a spurious message. `discretise()` checked for uncertain parameters by calling `sd()`. For such a distribution `sd()` prints a message telling the user to resolve the uncertainty with `fix_parameters()`. EpiNow2 calls `discretise()` on every delay and generation time it is given. Its users therefore see this message, about a function they did not call, on any model fit with an uncertain delay or generation time.

## Reverse dependencies

The one reverse dependency, epidist, suggests distspec. The change removes a message and leaves every return value as it was.
