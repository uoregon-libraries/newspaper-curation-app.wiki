Development in NCA
===

It is assumed developers will use Docker for the stack, other than the
relatively simple process of compiling binaries.

Requirements / Setup
---

### Local compilation (recommended)

- [Go](https://golang.org/dl/) 1.9 or later
- [golint](https://github.com/golang/lint): `go get -u golang.org/x/lint/golint`
- [gb](https://github.com/constabulary/gb): `go get -u github.com/constabulary/gb/...`
- Set up your `GOPATH`: https://golang.org/doc/code.html#GOPATH
  - Add `$GOPATH/bin` to your path, or else tools like gb and golint will need to be copied into your path

If you choose not to compile on your host machine, you will have a slightly
simpler install, but there are a few considerations: [[Not Compiling Locally]].

### Docker

Install [Docker CE](https://docs.docker.com/install/), which will give you the
`docker` and `docker-compose` commands.

As mentioned before, Docker is the preferred method for development.  Manual
setup instructions would be incredibly complicated to handle installing and
configuring RAIS, MariaDB, the legacy PHP suite, and Apache.  That doesn't even
get into the lower-level libraries you'll need, like a very specific version of
poppler-utils, openjpeg with PNG support, and so forth.

If you choose not to use Docker, you're on your own.  Look at the docker files
included in the repository, and the service/deploy files under `rhel7`.  These
are the *only* references for doing a manual installation.

### Application

#### Grab the NCA repository

    git clone git@github.com:uoregon-libraries/newspaper-curation-app.git nca
    cd nca

You don't have to specify "nca" as the destination; I just find it easier to
use than the full name.  When reading the documentation, if you don't call it
"nca", make sure you mentally replace references to that directory / app name.

#### Copy docker configuration

    cp docker-compose.override.yml-example docker-compose.override.yml

The override file specifies useful things like automatically mounting your
local binaries to speed up the edit+compile+test loop, mounting in your local
templates and static files, mapping the Apache port to your localhost, etc.

    cp env-example .env
    vim .env

`.env` sets up default environment variables which `docker-compose` commands
will use.  A sample file might look like this:

```bash
APP_URL="https://jechols.uoregon.edu"
NCA_NEWS_WEBROOT="https://oregonnews.uoregon.edu"
```

This would say that all app URLs should begin with
`https://jechols.uoregon.edu` (the default is `localhost`, which is usually
fine for simple dev work), and that the live issues are found on
`https://oregonnews.uoregon.edu`.  The live newspaper server is expected to
have the legacy chronam JSON handlers, as described in [[Services]].

#### Compile

    make

Binaries have to be built before starting up docker if you are mounting them
into the container.

#### Pull all pre-built images

    docker-compose pull

You can manually build the nca_app image, but pulling it from dockerhub will be
far faster.  The docker-compose.override.yml-example file mounts
locally-compiled binaries (as well as other mutable files like the html
templates) into the container, so you really only need the image for its
complex dependencies.

#### Keeping up-to-date

    # Grab the latest NCA code from github
    git pull --prune

    # Rebuild the apache image from scratch
    docker rmi nca_apache
    docker-compose build apache

**Note**: Rebuilding the apache image from scratch takes some time, and you can
skip this step most of the time, but bear in mind that this service runs the
legacy PHP application.  As pieces of that app migrate into the main NCA
codebase, they'll be removed from the legacy app, and if you don't rebuild the
apache container from time to time, NCA and the legacy code will get out of
sync.

#### Start the stack

Run `docker-compose up`, and the application will be available at
`$APP_URL/nca`.  Note that on the first run it will take a while to respond as
the system is caching all known issues - including those on the defined live
site.

### Test Data

You won't get far without setting up some test issues.  NCA has a rudimentary
setup for grabbing issues from a live server and turning them into testable
data for local use.

The process is detailed on the [[Testing]] page.

Coding
---

All source code lives under `src/` and is broken up by "local" packages (see
gb's description of this if you're unfamiliar).  Everything which compiles into
a standalone binary lives in `src/cmd/`.  Comprehensive documentation exists
only in the source code, but can be viewed with `gb doc`; e.g.:

    # Read the entire "issuefinder" package's documentation
    gb doc issuefinder

    # Read the Finder type's documentation
    gb doc issuefinder Finder

### Validation

`make` will do basic linting and then compile the code if there were no
compiliation / linter errors.

There are a few unit tests which can be executed via `gb test`.  Coverage is
spotty at best, but some level of sanity-checking does exist.  More
comprehensive end-to-end testing is explained in the [[Testing]] page.

### Edit + Compile + Test Loop

Here's a nice shortcut one can use to speed up the process since, unlike PHP,
this project requires compilation before it starts up:

    alias dc='docker-compose'
    make fast
    dc restart web proxy workers
    dc logs -f web proxy workers

The alias just makes it easier to work with docker in general, and can be put
into a `.bash_aliases` file or similar.

### General Development Notes

- If you make a database schema change (e.g., a new migration), or other major
  changes (e.g., changing your `docker-compose.override.yml` file), you should
  bring the whole stack down and back up
- If things seem "weird", bring the whole stack down and back up
- Only run `make fast` for quick test loops, as it skips static analysis
  validations like code formatting and linting
- Run `make clean` if you don't trust what you're seeing; it'll remove all
  cached compiler output
- Run `make cleanall` if you may have manually edited vendored code; it will
  force a re-fetching of all external dependencies
