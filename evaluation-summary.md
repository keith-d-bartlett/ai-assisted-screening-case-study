# Evaluation summary

## Course methodology

The product owner established acceptance criteria before development, manually checked selected examples, and directed successive builds. The application exported recommendations and explanations; a separate instructor-provided scoring utility compared decisions with expected labels. The same practice set was available throughout development. The workbook also records matched-pair checks and a separate volume test.

## Recorded results

| Measure | Result |
| --- | --- |
| Practice applications | 120 |
| Correct decisions | 120 |
| Incorrect decisions | 0 |
| Incorrect rejections | 0 |
| Agreement | 100% |
| Matched pairs consistent | 5/5 (workbook) |
| Volume test | 500 applications; 0.08 seconds recorded, including file check and screening |

The final grading report confirms all 120 decisions matched the expected labels. The workbook records 100% agreement, zero incorrect rejections and five consistent matched pairs for each of versions 1–7. Timing is a recorded course observation, not a controlled benchmark.

## Limitations

- The practice set was reused during development; no independent held-out accuracy estimate is available.
- Five matched pairs are a narrow consistency check, not a comprehensive fairness or bias audit.
- Agreement with supplied labels is not evidence that those labels are legally or operationally appropriate.
- Performance at 1,000 applications was not verified.
- The product owner did not manually inspect source code; no independent security or production review was performed.
- Original records, expected labels and scoring utility are withheld. Readers cannot independently reproduce the original score from this repository.

A separate post-course demonstration used ten newly created fictional records. The aggregate screenshot in the README illustrates prototype behavior, not statistical validity. The demonstration inputs and individual outputs are withheld.
