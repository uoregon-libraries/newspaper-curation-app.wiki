Newspaper Curation App - Installation
===

Preliminary Setup
---

You'll need:

- Go and some dependencies (see below)
- Poppler Utils for PDF processing
- OpenJPEG 2 for JP2 generation
- MariaDB
- An IIIF server capable of handling tiled JP2 files
- Apache for authentication as well as proxying to NCA and the IIIF server

**Please note**: The easiest way to get up and running with NCA is via
our Docker configuration / setup.

- <https://github.com/uoregon-libraries/newspaper-curation-app/blob/master/docker-compose.yml>
- <https://github.com/uoregon-libraries/newspaper-curation-app/tree/master/docker>

It's not difficult to set up the stack manually, but if you go that route, it's
going to be a lot easier if you look at the docker setup in order to see every
piece of the stack that's needed.

Compile
---

Compilation requires [Go](https://golang.org/dl/) 1.9 or later, golint, and
[gb](https://getgb.io/).

The easiest way to compile is simply running `make` in the source directory.
This will grab various Go packages the application requires, validate the
current code (for development purposes), and build all the binaries.

Once you've compiled, the two key binaries are going to be `bin/server` for the
HTTP listener, and `bin/run-jobs`, the job queue processor.

Database Setup
---

Creating / migrating the database can be done manually by
executing the "up" sections of the various migration files, but it's *far*
easier to just use [goose](https://bitbucket.org/liamstask/goose):

    goose up

If you use docker:

    docker-compose run --rm db-migrate goose up

(Note that if you are using docker, you shouldn't have to migrate manually unless something went wrong, such as can happen during development)