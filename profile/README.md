# NormLog — Automated Normative Reasoning

NormLog develops methods and open-source software for automated normative
reasoning. We apply techniques from automated theorem proving to the analysis
of normative systems, with a particular focus on input/output logic (I/O logic).

## Reasoners for input/output logic

Which obligations follow from a set of conditional norms in a given situation?
I/O logic is an approach to deontic logic in which the description of the
situation serves as *input* and the resulting obligations form the *output*.

All four systems support the standard propositional I/O operations
out<sub>1</sub>–out<sub>4</sub> and their throughput variants, as well as
credulous and skeptical reasoning under constraints.

| System | Reasoning method | Norm preferences | Primary aim |
|---|---|:---:|---|
| [I/O Logic Workbench](https://github.com/NormLog/iol-workbench) | Goal-directed decision procedures | Yes | [Explore examples in the browser](https://www.alexandersteen.de/iol/) and compare how the choice of output operation affects the obligations. |
| [RIO](https://github.com/NormLog/rio) | Reduction to SAT | Yes | Check conjectures or compute finite output bases from TPTP problems. |
| [IsaIOL](https://github.com/NormLog/IsaIOL) | SAT-based decision procedures verified in Isabelle/HOL | Yes | Inspect the correctness proofs or run the generated Standard ML code. |

## Other projects on I/O logic automation

Björn Lellmann’s [IOCondProver](https://github.com/blellmann/iocondprover)
is a Prolog implementation of sequent calculi for out<sub>1</sub> and
out<sub>3</sub>, their throughput variants and several aggregative I/O logics.
The LogiKEy Workbench provides Isabelle/HOL
[examples for basic output](https://github.com/cbenzmueller/LogiKEy/tree/master/Deontic-Logics/IOL)
and [algebraic formalizations](https://github.com/cbenzmueller/LogiKEy/tree/master/Deontic-Logics/IOL-algebraic)
of all four output operations with and without constraints.
