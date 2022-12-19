## Decision

> A Parthenon method should not allow exceptions that don't belong to Parthenon. It should catch all third-party exceptions and then throw a Parthenon owned exception with the third party exception passed to the new Parthenon exception.

