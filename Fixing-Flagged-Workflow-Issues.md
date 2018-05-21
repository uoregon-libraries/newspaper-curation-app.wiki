Fixing Flagged Workflow Issues
===

This refers to issues which were already queued from their uploaded location,
had derivatives generated, and were ready for metadata entry.

The metadata entry person flags errors to say essentially, "NCA's UI cannot fix
the problems on this issue".  We have seen a variety of problems like this:

- The PDF or JP2 image derivatives are corrupt in some way, even though the
  tools which generated them seemed to run without errors
- The pages are out of order - somebody reordered pages incorrectly, and the
  issue now has to be manually pulled, fixed, and re-inserted into the workflow
- The issue is incorrect in some other way, and wasn't caught when queueing
  from the uploads area (e.g., a publisher uploaded two issues in the same
  location, pages were missing from an upload, etc.)

Most errors can be caught prior to queueing an issue for processing, so it is
very important that users be aware of the additional cost of having to fix
issues that are incorrect after they've gotten into the workflow.

Identifying bad issues
---

On the backend, identifying issues with errors is fairly simple so long as you
have database access:

    SELECT * FROM issues WHERE error <> '' AND ignored = 0

Fixing bad issues
---

This is a much more difficult problem to solve.  We have a command-line tool
which can automate the process of pulling bad issues out of the workflow, but
fixing them will almost always require manually examining them one by one to
determine what to do.  There are cases where the only option is to delete the
issue entirely and accept that it will not be able to be a part of your
archive.  This can happen if the publisher uploaded the wrong issue and no
longer has access to the original files, or if scanned papers' TIFFs were
corrupt and the original paper is no longer available.

To move issues out of the application, use the tool `move-errored-issues`.
This will:

- Identify all issues with errors
- Move their entire issue directory to a chosen destination
  - This includes all derivative files, such as XML and JP2 files, in order to
    assist debugging (e.g., is the PDF good but the JP2 bad?)
- Move the source PDF file(s) in the case of born-digital uploads
- Update the database to ignore the issues for good, by setting `ignored` to 1
- Write out the reported error into `error.txt` so a non-admin can read the
  reported problem

This application offers a blind, brute-force approach, and it's worth noting
that in rare cases a fix may be easier via raw SQL and filesystem manipulation.
For example, if it's obviously a duplicate upload, the workflow directory can
be deleted and then the record flagged for ignore:

    UPDATE issues SET ignored = 1 , location = '' WHERE id = ...

It is *extremely important* that the dev/admin be **very** comfortable with the
database, command-line filesystem hacking, and the NCA process as a whole.

Putting issues back into the workflow
---

After running `move-errored-issues`, if an issue can be fixed and put back into
the workflow, there are typically two options:

- Pretend it's a new upload and start right at the beginning.  Derivative files
  must be removed, and the uploads must conform to the file and folder specs as
  defined in [[Uploads-Folder-and-File-Specs]].
- Just delete the issue folder and get it re-scanned or re-uploaded from the
  publisher.  In this case, the normal procedures are followed and the issue
  will be completely new for all intents and purposes.

Database manipulation is almost never the right approach once issues have been
moved out of the workflow.  If you believe that you need to manipulate the
database to get an issue back into the workflow, you need to be **100%
certain** you understand the application as well as *the precise meaning of
every field in every table*.

Generally speaking, if database manipulation *is* the correct approach, it
should have been done *instead of* running `move-errored-issues`, not after
running that tool.
