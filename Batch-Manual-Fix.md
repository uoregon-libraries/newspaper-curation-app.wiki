Manually Fixing Batches
===

**NOTE**: This is not doable currently without a lot of work.  A command-line
app will be built soon and this page will disappear.

Fixing issues
---

- Delete the METS file
- Clear batch ID
- Assign some kind of rejection_notes value
- Update workflow step to NeedsMetadata

Fixing the batch
---

Do this *only after all incorrect issues are pulled off the batch*

### The easy way

Until we have a simpler command-line application, it's probably easiest (and
safest) to rebuild the batch from scratch:

- Delete the batch from the database
- Change all batched issues' batch_id values to 0
- Re-run the queue-batches command-line application

The downside here is that the new batch isn't guaranteed to have the same
issues as the old one, making the quality-control step much more difficult.

### The hard way

- Remove the batch from outgoing/ dir entirely just to make it very clear it's
  not to be loaded / inspected / etc.
- Requeue all batch jobs (jobs.QueueMakeBatch) - this is tough to get right
  just via manual database manipulation.

If you have the fortitude and confidence to do this, the benefit is that the
batch will be regenerated exactly as it was, with the same name, only the bad
issues won't exist.  Unfortunately it's a very error-prone process.
