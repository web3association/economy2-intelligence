---
description: "How finding a solution differs from checking it, what a proof could establish and why useful methods and digital security need separate evidence."
---

# What would P = NP mean?

P = NP would mean that a computer could efficiently solve every yes-or-no problem whose yes answers it can efficiently check. Finding a workable design might then cost little more than checking one. It might also change nothing in practice, because a method can be efficient in the mathematical sense and still be too slow to use.

Give an engineer a proposed circuit and a list of tests. She can check that it passes all of them in an afternoon. It took a team a year to find that circuit. How much of the year could she save if finding a design became much closer in cost to checking one?

Now change her task. She must choose the tests that will tell her whether the circuit will last twenty years in a humid workshop. Even a perfect answer to her first question could leave the second one open.

## Which questions does the mathematics cover?

Start with a yes-or-no question about a factory. Can it fill every order by Friday with the machines and materials available? Specify the jobs, how long each takes, which machines can do it and which parts must arrive first. Assume these facts are known and the orders are listed individually.

A proposed schedule gives a short way to demonstrate a yes answer. A computer can check the timing, machine limits and deliveries. If the answer is no, every proposed schedule must fail at least one check. Trying a few schedules and finding none that work leaves the question open.

* **P** contains decision problems a computer can solve in polynomial time.
* **NP** contains decision problems where every yes answer has evidence of polynomial length that a computer can check in polynomial time. A correct check never accepts evidence for a false yes answer.

The length is measured against the size of the input. Polynomial time means that a fixed polynomial in that size bounds the work even in the worst case. A problem in P is also in NP. The computer can simply decide the answer. The open question is whether every problem in NP also belongs to P.

If P = NP, a computer could also find a suitable short schedule in polynomial time whenever one exists. That would change what can be guaranteed across a whole class of problems. Many particular factories already obtain excellent schedules. The prize there depends on how much better the result is than the best plan they can get today.

## Would a breakthrough in superintelligence settle the question?

Suppose a new system finds better schedules in every factory that tries it. That would be evidence about those factories. A proof must settle the question for all the relevant inputs, including cases nobody has yet encountered. Equally, a proof that settles the question could leave the factory using yesterday's method.

Ask for three different things. A mathematical claim needs independent checking of the argument. A claim of cheaper planning needs a comparison with the best available timetable on new orders, including the cost of computing and checking it. A decision to suspend payments needs evidence about the [particular assurances people rely on](what-happens-if-existing-digital-security-becomes-unreliable.md) and the harm that both suspension and continued service could cause.

## Four outcomes worth distinguishing

The [Clay Mathematics Institute](https://www.claymath.org/millennium/p-vs-np/) lists P versus NP as unsolved in December 2026. The first two rows concern the answer and its immediate use. The others ask how far useful methods might spread.

| Outcome | What follows | What would still need to be shown? |
| --- | --- | --- |
| P ≠ NP is established | Some questions with efficiently checkable yes answers lack a general polynomial-time solution | Whether the particular cases people face are difficult, and whether a good approximation is enough |
| P = NP is established but the method is impractical | P and NP contain the same decision problems | Whether anyone can use the result within a real deadline and budget |
| Practical benefits reach selected activities | Some costs and capabilities could change sharply | Whether gains transfer to other problems, firms and countries |
| Fast methods become widely affordable | Designing, planning and discovering further improvements could reinforce one another | Who can define the objective, check success, act on the answer and keep the benefit |

The last two rows describe practical reach if equality holds. Useful advances in individual fields could also arrive while the question stays open. Even a polynomial can grow very quickly. If a one-second calculation takes time proportional to the twentieth power of the input length, doubling that length takes 2²⁰ seconds, just over twelve days.

## Why could the same discovery make trade harder?

Much of modern cryptography would lose its usual theoretical foundation if P = NP. A practical change in what people can rely on could affect private messages, payments, software and the authority of machines to act. Establishing equality alone gives no date on which any particular service becomes unsafe. Establishing inequality would give no general guarantee about a particular service either. [Stephen Cook's account, sections 2 and 3](https://www.claymath.org/wp-content/uploads/2022/02/MPPc.pdf#page=91) explains the mathematical stakes and the practical qualification.

The factory may be able to schedule every order and still have no reliable evidence that a customer placed it. Measure [the time to produce something useful](how-much-faster-could-humanity-make-progress.md) and [the ability to trade safely](what-happens-if-existing-digital-security-becomes-unreliable.md) separately. The [four economic futures](what-if-abundance-and-financial-disruption-arrive-together.md) change one condition at a time, then change both.

## What would remain beyond the result?

A proposal may take too long to describe or check. The right test may be unknown. Future demand, the outcome of an experiment and what counts as fair treatment may resist precise specification. Other computational problems lie outside the scope of this result. Even a fast answer cannot decide whether a community should favour shorter waits, lower costs or more choice.

Superintelligence could help mathematicians establish either answer. Progress in proving a related statement is [evidence about what the researchers and their tools can do](../evidence-and-open-questions/what-the-evidence-establishes-and-what-remains-uncertain.md). It leaves the direction of the answer open.
