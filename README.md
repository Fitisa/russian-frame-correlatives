# russian-frame-correlatives
Data accompanying the article “Frame correlative constructions in the history of Russian”
## Section 4. Frame correlatives vs. regular correlatives

The dataset contains 127 annotated examples of Old East Slavic correlative constructions, with one construction per row. Section 4 uses these data to test whether properties associated with frame correlatives tend to co-occur. The sample includes all correlative constructions identified in the selected non-bookish texts and in the Kyivan Chronicle and the Novgorod First Chronicle, excluding clearly Church Slavonic passages. Section 2 describes the corpus and the sampling procedure. Anna A. Fitiskina collected and annotated the examples.

[section-4-annotated-examples.csv](section-4-annotated-examples.csv)

### Columns

| Column | Description |
| --- | --- |
| `id` | Example identifier within the dataset. |
| `cyrillic` | Example in Cyrillic. |
| `romanized` | Romanized version of the example.|
| `source` | Source of the example. |
| `date` | Dating information, including the dates of the original text and the surviving copy where available. |
| `intervening_clause` | Presence of an intervening clause as defined in Section 4 (`yes`, `no`). |
| `connective_to` | Presence of the main-clause connective *to* ‘then’ (`yes`, `no`, `ambiguous`). |
| `correlate_position` | Position of the correlate in the main clause (`initial`, `non-initial`). `N/A` indicates that no position was assigned. |
| `correlate_type` | Form of the main-clause correlate. `Ø` indicates a zero-coded correlate. A slash separates alternative analyses. |
| `correlate_present` | Whether the relativized participant has a role in the main clause (`yes`, `no`). Zero-coded correlates are coded as `yes`. |
| `correlate_role` | Syntactic role of the correlate in the main clause (`Su` = subject, `Dat Su` = dative subject, `Non-Su` = non-subject, `N/A` = not applicable). |

When *to* can be read either as a connective or as a demonstrative correlate, `connective_to` is coded as `ambiguous`. The paired values `tъ/Ø` and `tъ/vьsь` record the corresponding alternative analyses of the correlate.
