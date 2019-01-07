Manually Fixing Batches
===

**NOTE**: This is not doable currently without getting your hands dirty and
digging through the database via direct SQL.  It is ***highly*** recommended
that you instead use the command-line tool for handling bad batches.

A batch that has failed quality control typically fails due to one or more
invalid issues on the batch.  Fixing this isn't automated yet, but this guide
should help with the manual effort required.

This guide is using an example batch to make the process feel more real.  For
the sake of completeness, we're going to assume that, like in real life, you
don't have all the details you'd like and you're too lazy to check your email
again.  All you have is the information that a batch in QC has a bad issue:

- The issue in the batch is dated January 12th, 1917, but should have been Jan. 12th, *1916*
- The issue is for an in-house MARC Org Code, "hoodriverlibrary"
- The issue is for the Mosier bulletin - its LCCN is "sn97071072"

Here's how we fix it:

Gathering information
---

Find the pertinent issue data:

```sql
SELECT id, location, batch_id FROM issues
WHERE lccn = 'sn97071072' AND workflow_step = 'ReadyForBatching' AND
      marc_org_code = 'hoodriverlibrary' AND date = '1917-01-12';
```

Output:

```
+------+-----------------------------------------+----------+
| id   | location                                | batch_id |
+------+-----------------------------------------+----------+
| 5788 | .../workflow/sn97071072-1917011201-5788 |       29 |
+------+-----------------------------------------+----------+
```

Get the batch information:

```sql
SELECT id, name, location FROM batches WHERE id = 29;
```

Output:

```
+----+--------------------------------+-------------------------------------------------------------------------+
| id | name                           | location                                                                |
+----+--------------------------------+-------------------------------------------------------------------------+
| 29 | OakPenanggalanHarvestingShrubs | .../batch_hoodriverlibrary_20180918OakPenanggalanHarvestingShrubs_ver01 |
+----+--------------------------------+-------------------------------------------------------------------------+
```

Fixing the batch / issue
---

### Mark the batch and issue as unfit for production

Update the batch status to 'failed_qc' in the database.  I add *lots* of
qualifiers to the update statement to be sure I'm not accidentally typing in
the wrong ID (or typed it in incorrectly previously):

```sql
UPDATE batches SET status = 'failed_qc' WHERE
  id = 29 AND
  name = 'OakPenanggalanHarvestingShrubs' AND
  status = 'qc_ready' AND
  marc_org_code = 'hoodriverlibrary';
```

Update the issue so it doesn't get rebatched.  Again, you're going to see a lot
of defensive SQLing here:

```sql
  UPDATE issues SET
    batch_id = 0,
    workflow_step = 'ReadyForMetadataEntry',
    rejection_notes = 'Incorrect date: it should be 1916, not 1917',
    workflow_owner_id = 0
  WHERE
    id = 5788 AND
    marc_org_code = 'hoodriverlibrary' AND
    batch_id = 29 AND
    workflow_step = 'ReadyForBatching' AND
    date = '1917-01-12';
```

**Note**: In some cases you want to remove the issue entirely, rather than
putting it back into the metadata queue.  This could happen if the pages are
out of order, an image is corrupt, the issue's LCCN is incorrect, or any other
problem that can't be fixed in the metadata entry form.  In those situations,
you should set `error` instead of `rejection_notes`, and don't change
`workflow_step` at all:

```sql
  UPDATE issues SET
    batch_id = 0,
    error = 'Pages 1 and 2 need to be reordered',
    workflow_owner_id = 0
  -- Fill in the same WHERE clause as above
  WHERE ...
```

This will flag the issue as being an error so that it can be dealt with the
same way as curator flagged issues (see [[Fixing Flagged Workflow Issues]])

### Pull the batch from staging

If you're using a staging environment (and you really should be), you want to
remove the batch:

```bash
### [On the ONI staging server] ###

# We have a special docker setup for staging
cd /opt/oni-wrapper/open-oni
alias stage='docker-compose -f docker-compose.staging.yml -f docker-compose.override.yml'
stage exec web manage purge_batch batch_hoodriverlibrary_20180918OakPenanggalanHarvestingShrubs_ver01

# Not using docker?  Do something like this
cd /opt/openoni
source ENV/bin/activate
./manage.py purge_batch batch_hoodriverlibrary_20180918OakPenanggalanHarvestingShrubs_ver01
```

### Remove the batch

The majority of batch files are hard-linked, so deleting them should be
completely safe.  You can always run `stat` to verify a few.  The files which
aren't hard-linked are metadata which has to be regenerated after changing the
batch contents anyway.

Delete the METS file for the bad issue(s), then remove the batch entirely:

```bash
### [On the NCA server] ###

# This is the issue location pulled in the SQL command - double-check this
cd .../workflow/sn97071072-1917011201-5788

# The METS XML file is always the issue date + edition code
rm 1917011201.xml

# This is the location of the batch pulled in the SQL command - make
# *absolutely* sure that this is correct!
rm -rf .../batch_hoodriverlibrary_20180918OakPenanggalanHarvestingShrubs_ver01
```

### Requeue the batch

You'll want to requeue the batch so the rest of the issues can go live:

```bash
### [On the NCA server] ###

cd /usr/local/nca
./requeue-batch -c ./settings --batch-id 29
```

### Load into staging / production / wherever

Reload into staging if you want to double-check the batch, or if you're
confident the first round of quality control caught all issues, load to
production.  This document won't cover that process.  See
[[Batch Manual GoLive]] for details of loading a batch into production.
