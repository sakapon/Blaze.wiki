Provides classes for propositional logic.

## Formula

- VariableFormula&lt;TStatement&gt;
- ConstantFormula
- Connectives
  - NegationFormula (!)
  - AndFormula (&)
  - OrFormula (|)
  - ImplicationFormula
  - EquivalenceFormula
  - XorFormula (^)

## Usage
The truth value of a propositional variable is nullable, that is `bool?`.
A formula can determine the truth value of a particular propositional variable.

```c#
var p = Variable("P");
var q = Variable("Q");

// p & (p => q) => q
(p & Imply(p, q)).Determine(q);
// q.Value: true
```
