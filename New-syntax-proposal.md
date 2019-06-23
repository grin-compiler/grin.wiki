New syntax proposal
===================

This document proposes new syntactic construct for the GRIN IR, as well as modifications to some of the already existing ones.

Motiviation
-----------

The current syntax of GRIN can pose some difficulties for analyses. As an example the created-by analysis requires each binding to have a variable pattern. That is, each binding must a have _name_. Also, analyzing programs where every intermediate value has an explicit name is much easier.

Furthermore, the current Haskell definition of the syntax allows certain erroneous programs. Currently, we rely on the linter to reject these programs, but a more rigid definition of the syntax could prevent errors statically.


Naming
------

These syntactic constraints mainly deal with naming of intermediate values. They make sure, that most of the currently available values can always be refered to by an explicit name. All of these constraints can be implemented trivially.

  - named case scrutinees
  - named node fields
  - name function arguments
  - named `store` argument

A notable exception is the pattern matching construct for bindings. We will deal with them seperately. Also, note that `fetch` and `update` already only accept variable names as arguments.

New
---

These syntactic constructs are completely new to the GRIN language.

### @patterns

As mentioned earlier, each binding should have a name, the variable it binds. Currently, the syntax allows for pattern bindings, which do not bind a variable to the left-hand side computation. This problem could be fixed by introducing @patterns.

```haskell
v@(CInt k) <- pure n
<both v and k can be referenced here>
```

@patterns combine the flexibility of value patterns with the rigidness of the naming convention. By removing value patterns from the language, and introducing @patterns, we could achieve the same expressive power as before, meanwhile making sure that everything can be referenced by an explicit name.

### Function application

Currently, normal functions and externals share the same syntactic node for application. Externals are stored together with GRIN programs, and they are differentiated from normal functions by looking up the applied function's name in the stored external list. This makes analyzing function applications quite inconvient.

We could introduce different syntactic nodes for normal functions and externals, but that would pose an unnecessary overhead on analyses and transformations in certain use cases. Instead, we will introduce different _types of names_ for functions and externals. The application node will differentiate functions from externals by wrapping teir names in different data constructors.

```
data FName
  = F { fName :: Name }
  | E { fname :: Name }

Exp = ... | SAApp FName [Name] | ...
```

Structural
----------

These modifications impose certain structural constraints on GRIN porgrams.

### Last return

Binding sequences should always end in a `return` (or `pure`). This will make the control flow a little bit more explicit. However, this change could be impacted by the introduction of basic blocks. It might be wiser to delay this change.

### Program, function, definition

The above mentioned notions should be different syntactic constructs. They should form a hierarchy, so it is always clear whether a transformantion/analysis works on an entire GRIN program, a single function, or only on an expression.

Currently available, but has to be more precise
-----------------------------------------------

These modifications would turn currently linter-checked properties into static constraints. For example, only _real_ expressions could appear on the left-hand side of a binding, or the alternatives of a case expression could really only be alternatives.

No longer needed
----------------

By introducing the above mentioned syntactic modifiaction, some currently available constraints become redundant: `LPat`, `SimpleVal`.

Future
------

As for the future, we plan to introduce basic blocks in to the language. This will bring its own syntactic modifications, but they will be mostly independent of the above discussed changes.
