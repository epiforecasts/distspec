## R CMD check results

0 errors | 0 warnings | 0 notes

## Submission timing

This update follows 0.3.1 by four weeks. It fixes `discretise()`, which showed users a wrong message whenever it was given a distribution with uncertain parameters.

## Reverse dependencies

The one reverse dependency, epidist, suggests distspec. The change removes a message and leaves every return value as it was.
