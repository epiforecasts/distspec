## R CMD check results

0 errors | 0 warnings | 0 notes

## Submission timing

This update follows 0.3.1 by four weeks. It fixes a spurious message. `discretise()` checked for uncertain parameters by calling `sd()`. For such a distribution `sd()` prints a message telling the user to resolve the uncertainty with `fix_parameters()`. Calling `discretise()` on a distribution with uncertain parameters, whether directly or through another package, therefore printed this message about a function the user did not call, once per session and then at most every 8 hours.

## Reverse dependencies

The one reverse dependency, epidist, suggests distspec. The change removes a message and leaves every return value as it was.
