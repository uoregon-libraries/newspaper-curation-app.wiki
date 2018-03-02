Newspaper Curation App - Workflow
===

Human Requirements
---

Unfortunately, this process is still technical enough that you will need a
devops person to at least get the system set up for processing.  You'll also
need people who can reorder PDF pages (if necessary) as well as people who can
enter and review newspaper issue metadata.

Somebody will want to monitor the output from the various automated processes,
such as QCing generated batches on a staging server prior to loading in
production, as there is still a great deal of room for human error.

Preliminary setup
---

Before anything can be done, the following setup has to happen:

1. Super-admin sets up the list of newspaper titles using the
   "Manage Newspaper Titles" functionality.  Nothing works if titles aren't set
   up!  Titles need all data except the username and password, which are
   primarily there to help keep the information central.
1. Somebody has to set up at least one MARC Org Code in the admin app's "MARC
   Org Codes" area.  This should match the code set up in the app's settings.
   If in-house scanning is done, and awardees will differ from your primary
   awardee's code, you would set up those awardees before putting their scanned
   images into the scan folder.
1. Somebody symlinks or otherwise sets up the sftp folder root so that each
   title has its own location directly off said root.  e.g.,
   `/mnt/news/sftp/foo` should contain one title's issues, and
   `/mnt/news/sftp/bar` should contain a different title's issues.
1. Somebody sets up the full swath of folders, mounting to network storage
   as it makes sense.
   - `MASTER_PDF_UPLOAD_PATH` (`/mnt/news/sftp`): One subfolder should be set up per title
   - `MASTER_SCAN_UPLOAD_PATH` (`/mnt/news/scans`): This is where in-house scans would be uploaded.
   - `MASTER_PDF_BACKUP_PATH` (`/mnt/news/backup/master`): Short-term storage
     where master PDFs will be moved after being split.  They may need to be
     held a few months for embargoed issues, but they're auto-purged once the
     issue has been put into a batch.
   - `PDF_PAGE_REVIEW_PATH` (`/mnt/news/page-review`): Issues which came from
     born-digital SFTP uploads and are ready for manual page reordering - this
     should be exposed to whomever will manually review and reorder the
     born-digital uploads prior to them entering the rest of the workflow.
   - `BATCH_OUTPUT_PATH` (`/mnt/news/outgoing`): Batches here are ready for
     ingest into staging and eventually production
   - `WORKFLOW_PATH` (`/mnt/news/workflow`): Issues are moved here for
     processing, and once here should never be accessible to anybody to
     manually modify them.  They will live here until all workflow tasks are
     complete and they're put into a batch for ingest.
   - `ISSUE_CACHE_PATH` (`/var/local/news/nca/cache`): This just needs to be
     created.  The app will use this to speed up issue lookups.
1. Permissions have to be set up such that:
   - Humans can rename PDFs in the page review path
   - Humans can drop off scanned PDF/TIFF pairs in the scans path
   - Humans can upload born-digital PDFs into the sftp path
   - The processing binaries (`server` and `run-jobs`) are run as a user who
     can read and write to all paths
   - Apache can read the scans path
   - The system which ingests batches into ONI can read from the batch
     output path

### Job Runner and HTTP Server

The job runner must be run to process all queued up jobs as well as looking for
born-digital issues which are ready to re-enter the workflow application (more
information on this below).

The HTTP server must be run for users to log into the site and perform workflow
tasks such as queueing issues for processing, entering metadata, etc.

See the [[Services]] document for setting these up.

Folder structures
---

Publishers (or in-house scanners) who upload issues must adhere to very strict
structures for issue organization.

### Born-digital uploads

The folder structure tells us the newspaper title and issue date.
Currently NCA puts all born-digital issues into a single MARC Org Code when
generating batches, and doesn't support having multiple editions of a single
date.  e.g., `/mnt/news/sftp/sn12345678/2018-01-02` would mean the January 2nd,
2018 edition of title `sn12345678`.  Also note that the "sftp directory" can be
used instead of the LCCN if they differ (for historical reasons - the legacy
app's born-digital and scan processors were very separated).

The issue should contain PDFs and nothing else.  Publishers should never upload
tertiary files.  Ideally, publishers should upload one PDF for the entire
issue, with pages in the order they wish to see on the ONI site, as that
reduces (or eliminates) the need to have anybody reviewing these issues' pages.

Some publishers may be unable (or unwilling) to comply with the aforementioned
folder structure.  It may be necessary to build a custom pre-processor that
takes uploaded files and restructures them for the application.  In some cases,
there may even need to be human intervention to determine the right issue
folder name.

### Scans

The folder structure tells us the same information as with born-digital
uploads, but also includes a MARC Org Code.  e.g.,
`/mnt/news/scans/oru/sn12345678/2018-01-02` would be the January 2nd, 2018
issue of title `sn12345678`, and would be assigned the `oru` awardee when
batched.

Additionally, issues can have multiple editions by adding `_dd` to the issue
folder name; e.g., `.../2018-01-02_03` would designate the third edition
for January 2nd, 2018.

These issues should contain one TIFF per page and one PDF per page.  The PDF
should contain the TIFF's image with OCR information as an application like
Abbyy produces.

To conform closely to the NDNP spec, the TIFF files should be at least 300dpi
and the PDFs should contain a 150dpi JPEG image encoded at about a quality of
40 (or "medium").

Technical Workflow Description
---

### Jobs and the Job Queue

The job runner regularly scans the database looking for jobs to run.  The
default setup splits jobs up to ensure quick jobs, like moving an issue from
one location to another on the filesystem, are run separately from slow jobs
like generating JP2 files.  This ensures that slow jobs don't hold up the
faster jobs, but could be confusing if you're expecting to see jobs run in the
order they are queued.

The job runner also looks for issues in the page review area that have been
renamed and are ready to enter the workflow.

All jobs store logs in the database, but these are currently not exposed to end
users (not even admins).  To help mitigate this, the job runner also logs to
STDERR, so those can be captured and reviewed.

### Uploads

Whenever issues are uploaded into the folder structures described above, the
application's "Uploaded Issues" pages will display these issues along with any
obvious errors the application was able to detect.  After a reasonable amount
of time (to ensure uploading is completed; some publishers slowly upload issue
pages throughout the day), issues may be queued up for processing.  The issues
will be displayed, but queueing will be disabled.

Born-digital issues, when queued, are preprocessed (in order to ensure
derivatives can be generated, forcing one-pdf-per-page, etc.), then moved into
the page review area.  The pages will be named sequentially in the format
`seq-dddd.pdf`, starting with `seq-0001.pdf`, then `seq-0002.pdf`, etc.  These
PDFs might already be ordered correctly, but we've found the need to manually
reorder them many times, and have decided an out-of-band process for reviewing
and reordering is necessary.  An easy approach is to have somebody use
something like Adobe Bridge to review and rename in batch.  Once complete, an
issue's filenames should be in the format `dddd.pdf`; e.g., `0001.pdf`,
`0002.pdf`, etc.

For scanned issues, since are in-house for us, it is assumed they're already
going to be properly named (`dddd.tif` and `dddd.pdf`) and ordered, so after
being queued, they get moved and processed for derivatives, then they're
available in the workflow for metadata entry.

### Derivative Processing

Once issues are ready for derivatives (born-digital issues have been queued,
pre-processed, and renamed; scanned issues have been queued and moved), a job
is queued for derivative processing.  This creates JP2 images from either the
PDFs (born-digital) or TIFFs (scanned), and the ALTO-compatible OCR XML based
on the test in the PDF.

The derivative generation process is probably the slowest job in the system.
As such, it is particularly susceptible to things like server power outage.  In
the event that a job is canceled mid-operation, somebody will have to modify
the database to change the job's status from `in_process` to `pending`.

The derivative jobs are very fault-tolerant:

- Derivatives are generated in a temporary location, and only moved into the
  issue folder after the derivative has been generated successfully
- Derivatives which were already created are not rebuilt

These two factors make it easy to re-kickoff a derivative process without
worrying about data corruption.

Additionally, if derivatives do need to be forcibly regenerated, it's possible
(though annoying as it requires database manipulation) to delete `dddd.jp2` and
`dddd.xml`, and manually create a new derivative job.  This kind of low-level
manipulation should never be necessary, but it is an option if something very
unexpected happens.

### Post-Metadata / Batch Generation

After metadata has been entered and approved, the issue is considered "done".
An issue XML will be generated (using the METS template defined by the setting
`XML_TEMPLATE_PATH`), then the issue will be marked ready for batching.

The batch generator blah blah blah **TODO** fill this in when it's built
