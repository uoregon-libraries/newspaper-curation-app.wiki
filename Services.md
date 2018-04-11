Newspaper Curation App - Services
===

NCA has two key services which you'll have to run, in addition to the rest of
the external services (such as an IIIF server, MySQL / MariaDB, and Apach)

**Once again**, if you're doing a manual installation rather than
container-based, you are strongly advised to look at the docker files - they
make it clear precisely how the stack should be set up.

**Note**: If you do go manual, the repository contains working examples for
RHEL 7 systemd services to start the job runner as well as the workflow http
server: <https://github.com/uoregon-libraries/newspaper-curation-app/tree/master/rhel7>.
Consider looking at these to better understand how you might manage a
production installation.

server
---

This is the web server which exposes all of NCA's workflow UI.  Please
note that, at the moment, this requires Apache sitting in front of the server
for authentication.

### Usage

**NOTE**: The server builds a cache of issues and regularly rescans the
filesystem and the live site to keep its cache nearly real-time for almost
instant lookups of issue data.  However, building this cache requires the live
site to use the same JSON endpoints chronam uses.

ONI's JSON endpoints were rewritten to use IIIF, so out of the box, ONI isn't
compatible with this cache-building system.  The IIIF endpoints supply very
generic information, which didn't give us issue-level information without
performing thousands of additional HTTP requests, so we had to put the old JSON
responses back into our app.  If you wish to use this application with an ONI
install, you'll need to do something similar.

The relevant commit links follow:

- [Override IIIF JSON endpoints with previous JSON](https://github.com/uoregon-libraries/oregon-oni/commit/067ab17084d9015996932d2e001226aa18bbcdb6)
- [Fix batch JSON pagination](https://github.com/uoregon-libraries/oregon-oni/commit/0463435615b23058ca1bc2afd8017e7001dc0657)
- [Fix missing route name](https://github.com/uoregon-libraries/oregon-oni/commit/94f84a30abd6ad5a38c8bd932a95297e1a9b1989)

### Administrator First-Time Setup

Your first session should be started by running the server with the `--debug`
flag, then you can hit `/nca-legacy/user-list.php?debug_user=sysadmin` to log
in as a super admin.  You can then set up other users as necessary.  Once you
have Apache set up to do the authentication, you shouldn't need to enable
`--debug` again.

Note that due to my own incompetence, the legacy app `debug_user` flag doesn't
work for the new Go-based app, so you have to visit one of the non-legacy paths
with `debuguser=sysadmin`.  e.g., `/nca/workflow?debuguser=jechols`.  Dang it.

### IIIF Image Server

You must stand up an IIIF image server for metadata entry and review, as those
require visibility into the newspaper images.
[RAIS](https://github.com/uoregon-libraries/rais-image-server) is the
recommended image server due to its simplicity.

A simple invocation can be done by using the NCA settings file, since
it is compatible with bash, and has all the settings RAIS needs:

    source /path/to/nca/settings
    /path/to/rais-server --address ":12415" \
        --tile-path $WORKFLOW_PATH \
        --iiif-url "$IIIF_BASE_URL" \
        --log-level INFO

Job Runner
---

Queued jobs (such as SFTP issues manually reviewed and queued) will not be
processed until the job runner is executed.  You will want to ensure at least
one process is watching each type of job, and one process is watching the page
review folder for issues ready to be queued up for derivatives.

A simple approach to run everything needed is as follows:

    ./bin/run-jobs -c ./settings watchall

You can also run the various watchers in their own processes if you need more
granularity, but that's left as an exercise for the reader to avoid
documentation that no longer matches reality....

Batch Queue
---

The queue-batches tool is currently run manually.  Until more of the batch
ingest can be automated, it is safest to require somebody to manually watch the
process which tries to gather up issues into a batch.  This can of course be
set up to run on cron if so desired.

Execution is simple:

    ./bin/queue-batches -c ./settings

The job runner will do the rest of the work, eventually putting batches into
your configured `BATCH_OUTPUT_PATH`.  You'll know they're ready once batch
folders have been named "batch_*", as the names are always ".wip*" until the
batch is safe to load into a staging environment.

**Note** that even when batches are ready for staging, there is still a
potentially slow job to be done generating the bag manifest and other
[BagIt](https://en.wikipedia.org/wiki/BagIt) tag files.  These files aren't
necessary for ingest, and serve primarily to help detect data degradation, but
the batch should not be considered production-ready until that job is done.  At
the moment the only way to detect that job's completion is either looking at
the jobs table directly or else checking for a complete and valid
"tagmanifest-sha256.txt" in the batch root directory.

Bulk Upload Queue
---

The `bulk-issue-queue` tool allows you to push uploaded issues into the
workflow in bulk.  This should *only* be used when you have some other
validation step that happens to the issues of the given type (born digital or
scanned), otherwise you may find a lot of errors that require manual
intervention of issues in the workflow, which is always more costly than
catching problems prior to queueing.

Sample usage:

    ./bin/bulk-issue-queue -c ./settings --type scan --key sn12345678

Run without arguments for a more full description of options

Other Tools
---

You'll find a lot of other tools in `bin` after compiling NCA.  Most
have some kind of useful help, so feel free to give them a try, but they won't
be documented in depth.  Most are one-offs to help diagnose problems or test
features, and shouldn't be necessary for regular use of this software.
