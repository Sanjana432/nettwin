# Engineering walkthrough

## Reproduce the comparison

Use the [README setup](README.md) to start the bundled demo and run the checks.

Compare two synthetic topology snapshots and remove or alter a single route link. Trace the affected route and policy decision.

## Verify the result

A changed reachability result should follow from the changed links and stated policy. Inspect one unaffected route as a control.

## Explain the tradeoff

A bounded routing graph supports repeatable what-if analysis. Real routing protocols can also change adjacency, convergence time, and policy in ways absent from a static fixture.
