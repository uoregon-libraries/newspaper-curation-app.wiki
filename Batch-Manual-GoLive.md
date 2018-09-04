Once a batch has been approved in staging, the following steps must be taken,
at least for the UO workflow:

- Make sure the batch has a valid `tagmanifest-sha256.txt` file
- Copy the batch (sans TIFFs) to the newspaper batch network store
  - e.g.: ` `
- Load the batch into production via the chronam / ONI `load_batch` admin command
- Remove the batch from staging via the chronam / ONI `purge_batch` admin command
  - If your staging system mirrors production data, reload the batch from its live location
- Update the batch in the database so its status is "live"
- Update the batch in the database so its `went_live_at` date is valid (this is
  optional but can be useful to help track on the gap between prepping a batch
  and actually loading it)
- Update the batch's issues in the database to be ignored by setting their `ignored` field to 1
  - If you consistently set the batch status to "live" when you load batches
    into production, this is fairly easy in a single SQL statement:
    - `UPDATE issues SET ignored=1, workflow_step = 'InProduction' WHERE batch_id IN (SELECT id FROM batches WHERE status = 'live')`

If you have a dark archive process, you'll want to move the batches (the
original batches in the "outgoing" folder, not the batches in production which
don't have TIFFs) to the dark archive location.  After this, you can delete the
batches from the "outgoing" folder.  You should update the `location` field on
the batches to be empty since they'll no longer be local.

Once all this is done, you should update the batch status to `live_done` to
indicate there is nothing else to do, and set the `archived_at` date so you can
roughly guess at when the workflow folders are no longer needed.

Once you're reasonably confident the batches are live, safely archived, backed
up, etc., you can *remove the workflow folders*.  This isn't automated
currently, so you'll have to get an export from the database of the `location`
field for all issues you wish to remove from the filesystem.  You should delete
these as well as updating the database so that the issue location is empty, as
a way to indicate the issue described in the database no longer exists.  It's
on the live site, and therefore NCA, as a workflow processor, should no longer
consider it a local issue.

The UO dark archive process is a bit different, deferring the move to the dark archive:

- Move batches to the "holding tank" (a location where we put items that are
  ready for transfer to the dark archive)
- In the database, set batch `location` to empty, set `status` to `live_done`
- When enough batches are moved, run the script that handles the move to the
  dark archive (this script does things like checksumming files to be extra
  sure the dark archive gets what we expect)
- Update the batch's `archived_at` date
- About four weeks after the `archived_at` date, delete workflow folders

However, don't remove the database records if you don't have a really good
reason to do so.  If the batch turns out to be bad, it'll be a lot easier to
fix if you have the metadata for all the issues.  It will likely be tedious to
pull the batch and move all the issues into the workflow again, but a lot less
tedious than fixing the batch without the data in the database.

A simple way to export all locations which are safe to remove would be
something like this (after updating batches to be `live_done`):

    SELECT i.location
      FROM issues i
      JOIN batches b ON (i.batch_id = b.id)
    WHERE
      i.ignored = 1 AND b.status = 'live_done' AND i.location <> ''

Then update the same data to remove the location:

    UPDATE issues SET location = ''
    WHERE ignored = 1 AND location <> '' AND batch_id IN (
      SELECT id FROM batches WHERE status = 'live_done'
    )
