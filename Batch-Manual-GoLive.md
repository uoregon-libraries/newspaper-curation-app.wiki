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

We also have a dark archive process.  We move issues to a dark archive "holding
tank" until we have enough data to warrant a transfer:

- Move batches to the "holding tank" (original batches with the TIFFs, from the
  "ready for ingest" location, e.g., `/mnt/news/outgoing`)
- In the database, set batches' `location` to empty ('')
- When enough batches are in the holding tank, run the script that handles the
  move to the dark archive
- Update the batch's `archived_at` date
- About four weeks after the `archived_at` date, we expect the dark archive is
  safe and backed up:
  - Delete workflow folders (see below)
  - Set the batch status to `live_done`
  - Clear the issues' locations (see below)
  - We *do not* remove the database records.  They take up very little space
    and act as a nice paper trail or even a way to rebuild a batch's metadata
    in an emergency.

There is no automated way to delete the workflow folders.  You can export a
list of locations which are safe to delete via SQL like this:

    SELECT i.location
      FROM issues i
      JOIN batches b ON (i.batch_id = b.id)
    WHERE
      i.ignored = 1 AND i.location <> '' AND
			b.status = 'live' AND b.archived_at < DATE_SUB(NOW(), INTERVAL 4 WEEK);

Clearing purged issues' locations is fairly simple:

    UPDATE issues SET location = ''
    WHERE ignored = 1 AND location <> '' AND batch_id IN (
      SELECT id FROM batches WHERE status = 'live_done' AND archived_at < DATE_SUB(NOW(), INTERVAL 4 WEEK)
    )
