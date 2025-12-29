Here's what Pergamon does in the individual layout iterations, for future reference.

The key insight is that state changes in iteration $t$ only become available to `get` operations in iteration $t+1$.

1. Reference keys are collected in `reference-collection`. Refsection IDs are generated and stored in `refsection-id`. Citation formatters for each refsection are stored in `current-citation-formatter`.

   Bibliographies are empty (`reference-collection.get` returns empty dictionaries). Citations are typeset as "CITATION" (`current-citation-formatter` still has default value).

2. Bibliographies now contain the right entries. `label`s for the individual references become defined. 

   Reference counts are stored in `rendered-citation-counts`. `resume-after: 7` numbers the references correctly. `resume-after: auto` starts the numbering of the bibliography at 1.

   Citations are typeset as `?key?`: the `cite` function uses the correct citation formatter, but all the labels are undefined.

3. Citations are now rendered correctly and point to the right labels. In most cases, the layout is finished.

   If the user uses `resume-after: auto`, the references now have the correct numbers (in the numeric citation style), but the `cite` calls still use the old numbers from iteration 2.

4. Citations into bibliographies with `resume-after: auto` are now correct.

Note: The expansion and contraction of rendered citations can push references across page breaks. This will change the location of the associated label, requiring a fourth layout iteration.



### References after print-bibliography

In an early version of work on [#139](https://github.com/alexanderkoller/pergamon/issues/139), refsections with `auto` identifiers in which a citation occurred for the first time after the bibliography triggered another layout iteration as well. This was cumulative with the resume-after iteration, bringing the total up to five.

This scenario now longer requires another layout iteration. The key was to replace explicit refsection identifiers with a calculation based on the `reference-collection`, an idea proposed in [this forum thread](https://forum.typst.app/t/how-do-i-create-unique-identifiers-and-access-them-immediately) by bluss and SillyFreak. The shape of the new state management method is [sketched here](https://github.com/alexanderkoller/pergamon/blob/main/internal/new-state-management.typ).

