Manually Flagging Batches as Live
===

command-line utility XYZZY, which will update the batch to state that it's
considered "gold".  The batch and its issues will be flagged as being in
production, as it is assumed there wouldn't be any reason they won't be loaded
shortly.  Copy or move the batches to your production ingest location, archive
them, or whatever process you need.  (TODO: another utility could handle this
more nicely)

Once the batch has been approved in staging, the following steps must be taken,
at least for the UO workflow:

- Make sure the batch has a valid `tagmanifest-sha256.txt` file
- Copy the batch (sans TIFFs) to the newspaper batch network store
- Load the batch into production via the chronam / ONI `load_batch` admin command
- Remove the batch from staging via the chronam / ONI `purge_batch` admin command
  - If your staging system mirrors production data, reload the batch from its live location
- Update the batch in the database so its status is "live"
- Update the batch's issues in the database to be ignored by setting their `ignored` field to 1
  - If you consistently set the batch status to "live" when you load batches
    into production, this is fairly easy in a single SQL statement:
    - `UPDATE issues SET ignored=1 WHERE batch_id IN (SELECT id FROM batches WHERE status = 'live')`

If you have a dark archive process, you'll want to move the batches (the
original batches in the "outgoing" folder, not the batches in production which
don't have TIFFs) to the dark archive location.  After this, you can delete the
batches from the "outgoing" folder.

Once you're reasonably confident the batches are live, safely archived, backed
up, etc., you can *remove the workflow folders*.  This isn't automated
currently, so you'll have to get an export from the database of the `location`
field for all issues you wish to remove from the filesystem.  You should delete
these as well as updating the database so that the issue location is empty, as
a way to indicate the issue described in the database no longer exists.

Once all this is done, you should update the batch status to `live_done` to
indicate there is nothing else to do.
