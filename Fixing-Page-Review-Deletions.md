Any time issues are deleted from the "page review" location, manual cleanup is required.  Sometimes this is the best way to deal with issues that were uploaded with critical errors, but it is better to avoid letting bad issues get into the app in the first place by carefully reviewing uploads before queueing them.

Manual remediation is ugly because in the 3+ years we've been doing this, this situation has occurred exactly once.  We may work on a tool to fix this, but it's so rare a problem that it could be a while.

Identify the deleted issues
---

If you don't know offhand what's been deleted, but you've seen log errors about the page review location, this might help.

```bash
cat /var/log/nca-* | grep " - ERROR - " | \
    grep -v "Job is successful, but master files" | \
    sed 's|^.* - ERROR - ||' | \
    sed 's|^.* \(/mnt/news/.*\): no such file or directory$|\1|' | \
    sort | uniq -c | sort -n
```

This will find all error logs that are due to file or directory being missing.  It will likely catch other problems than just page-review deletions, but those can be useful as well.  Just note that things like NFS drop can result in occasional one-offs.  You really want to look for systemic, repetitive errors.  In our case, we saw almost 400 errors per issue because NCA scans the filesystem every few minutes.

(If you're using a smart logging system like logstash, you can probably identify logs more easily, but you'll likely need to split logs up to strip off the changing bits so the unique issues can be aggregated and counted)

The database ids are the last number in an issue's path.  e.g., `/mnt/news/page-review/sn99063854-1925122501-9971` has a database id of 9971.

Fix the data
---

First, **verify** that the issues are in fact not on the filesystem.  If you see errors about database id 9971, you can query its location:

```sql
SELECT location FROM issues WHERE id=9971;
```

If that location exists, the problem you have is *not* what is described here.

Assuming the locations are indeed deleted, gather up all your database ids.  If you had errors with ids 9971, 9975, and 9990:

```sql
UPDATE issues SET
    error = 'manually deleted from page-review step',
    workflow_step = 'UnfixableMetadataError',
    location='',
    ignored=1
WHERE id in (9971, 9975, 9990);
```

The database is fixed!

Delete master backups?
---

If the issues are completely ruined and the master backups are known to be bad, you should delete them.  Get their locations from the database:

```sql
SELECT master_backup_location FROM issues WHERE id IN (9241,9750,9971,9091,8529,9342);
```

Remove these locations from disk.