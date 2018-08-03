Manually Fixing Batches
===

**NOTE**: This is not doable currently without getting your hands dirty and
digging through the database via direct SQL.

Fixing issues
---

- Delete the METS file
- Clear batch ID
- Assign some kind of rejection_notes value
- Update workflow step to 'ReadyForMetadataEntry'
- Consider clearing out all workflow ownership data to avoid the issue appearing to be "lost" after save & queue actions

Fixing the batch
---

Do this *only after all incorrect issues are pulled off the batch*

- Update the batch to have the status 'failed_qc' in the database
- Delete the batch from disk
- Requeue the batch: `./bin/requeue-batch -c ./settings --batch-id <batch id>`
