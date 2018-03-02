Newspaper Curation App - Workflow (Technical)
===

Jobs and the Job Queue
---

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

Uploads
---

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

Derivative Processing
---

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

Post-Metadata / Batch Generation
---

After metadata has been entered and approved, the issue is considered "done".
An issue XML will be generated (using the METS template defined by the setting
`XML_TEMPLATE_PATH`), then the issue will be marked ready for batching.

The batch generator blah blah blah **TODO** fill this in when it's built
