# HawkerSense — process improvement case study

**Retrospective portfolio analysis of a hackathon project**  
**Peter's contribution:** Team lead in a five-person team; task allocation, contribution review and application delivery.  
**Tools:** React, TypeScript, Python/FastAPI, Firebase/Firestore and Google Cloud.

[Project overview](hawkersense.md) · [Peter's portfolio](https://github.com/Ginnnyyyy)

## Business problem

Handwritten sales notebooks make it difficult to turn daily records into comparable history for reporting and preparation planning. Manually re-entering rows introduces another opportunity for transcription mistakes.

## Current and proposed processes

| Stage | Notebook-based process | Application workflow |
| --- | --- | --- |
| Capture | Record dish quantities in a notebook | Keep the notebook and photograph the page |
| Structure | Re-enter individual records | AI proposes editable date, dish and quantity rows |
| Check | Find mistakes through manual inspection | Compare the original image, edited rows and contextual warnings |
| Decide | Decide whether the entry is usable | The owner corrects, removes or explains unusual entries and explicitly confirms |
| Store | Maintain a separate digital history | Save reviewed records to the account's sales history |
| Use | Recalculate summaries separately | Use the same records for reports and demand estimates |

The proposed workflow reduces repeated typing by design. No measured time saving or real-world waste reduction is claimed.

## Requirements demonstrated by the workflow

| Requirement | Intended behavior |
| --- | --- |
| Preserve uncertainty | Unknown prepared counts remain unknown; missing information is not invented |
| Keep the owner in control | Extracted rows are editable and need explicit confirmation |
| Validate core fields | Check dates, counts and duplicate dish/date records |
| Review contextual anomalies | A second AI assessment flags unusual quantities; the owner can explain a valid unusual day |
| Avoid stale approval | Editing rows invalidates the previous review |
| Prevent duplicate saves | Retries of the same reviewed import must not duplicate sales |
| Handle failure clearly | Provider failures remain errors rather than successful imports |

## Example acceptance scenarios

These are review scenarios derived from documented behavior, not a newly executed UAT session.

| Scenario | Expected result |
| --- | --- |
| A photo does not identify portions prepared | Preserve an unknown value; do not calculate leftovers from invented data |
| A dish/date already exists in sales history | Block replacement through this import flow |
| A user changes a reviewed quantity | Require a new review before saving |
| A valid unusual sales figure triggers a warning | Let the owner verify it and provide a reason |
| The same reviewed save is retried | Return the same outcome without creating duplicate sales |
| The AI provider fails | Report the error and leave the sales unsaved |

## Evidence and limitations

This case study was assembled from the project's implemented-workflow documentation and README. It describes a student hackathon application, not a client consulting engagement. The public overview provides a fuller product summary.

The demonstration and benchmark data are generated. They do not establish business impact or handwriting accuracy. Forecasts remain uncertain, and supplier ordering is not automated. Private source code, account records and credentials are not included in this portfolio.

## What I would measure next

- Time taken to enter a page manually versus the photo-review workflow.
- Field-level extraction accuracy across clear, unclear and multilingual handwriting.
- Correction frequency and duplicate-prevention outcomes.
- Whether users understand warnings and the distinction between missing and zero quantities.
