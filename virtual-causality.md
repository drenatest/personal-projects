# Virtual causality

**Computational research** · Consistency constraints in feedback models

Can a model yield one consistent history and still allow an observer to read an earlier value that depends on an independently chosen later input?

## The experiment

I study discrete systems with one or more coupled registers. For each choice of the later input, I enumerate candidate states and test which histories satisfy the model’s consistency rules.

One exploration considered a register with **100 symbols**. Another examined a state space of **one million states**. The size of the search space describes the computation. It says nothing by itself about the amount of information an observer can recover.

## Three separate checks

1. **Uniqueness.** How many histories satisfy all constraints for a given input?
2. **Distinguishability.** Can different inputs yield earlier states that an observer can tell apart?
3. **Independent access.** Can the observer actually read the earlier state before the later input is supplied, without the model already encoding that input?

The third check is the open problem. Finding a unique mathematical solution after specifying both boundary conditions does not demonstrate a physical channel for sending information into the past.
