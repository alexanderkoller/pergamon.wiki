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


### References after print-bibliography

Refsections with `auto` IDs are a tricky case when papers are cited for the first time after the call to print-bibliography (cf. [#139](https://github.com/alexanderkoller/pergamon/issues/139)). This because accessing the auto-generated refsection ID requires another `get` call in the `refsection` function, which only happens in iteration 2.

In this case, the labels for the refsection ends only become defined in layout iteration 2. The bibliography contains the right entries in iteration 3. Numeric labels with `resume-after: auto` in the bibliography become correct in iteration 4. Citations to these references become correct in interation 5.

Thus, the general rule is:

- The simplest case terminates after three layout iterations.

- `resume-after: auto` adds one iteration.

- Citing papers after the bibliography in `auto` refsections adds one iteration.

The increase for resume-after and late citations are cumulative.
