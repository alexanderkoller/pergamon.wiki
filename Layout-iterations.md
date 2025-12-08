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
