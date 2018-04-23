Development in NCA
===

It is assumed developers will use Docker for the stack, other than the
relatively simple process of compiling binaries.

Prerequisites
---

### Local compilation (recommended)

- [Go](https://golang.org/dl/) 1.9 or later
- [golint](https://github.com/golang/lint): `go get -u golang.org/x/lint/golint`
- [gb](https://github.com/constabulary/gb): `go get -u github.com/constabulary/gb/...`

If you choose not to compile on your host machine, you will have a slightly
simpler install, but there are a few considerations:

- Go is not Ruby / Python / PHP / node.  You aren't installing a systemwide
  runtime or futzing with things like rbenv, nvm, virtualenv, composer, ....
- Go doesn't even really require an install per se; you can just download the
  binary distribution, set up some environment variables, and use it.  No sudo,
  no /usr/bin polluting, no complex compiling from sources.
- Same with go's dependencies - `go get ...` will install files in a space
  that's local to your user path, and everything "just works"
- Vim (and other editors / IDEs) usually require Go tools to be installed
  locally for code analysis, autocomplete, etc.
- This repository doesn't have a deploy system for use inside containers; if
  you want to compile inside the containers, it can be a little tricky:
  - Mount your code into `/usr/local/src/nca`
  - Within the container, go to the `/usr/local/src/nca` directory for all commands like make, gofmt, etc.
  - Copy binary files into `/usr/local/nca`

It's just a lot easier to use Go locally.  That said, PRs which make it easier
to set up a "build box" type of container certainly would be appreciated.
Better yet, it would be lovely to get a tool like `gin` integrated - except not
a dead project, and something more customizable.  We'd want to validate code
(possibly just to report as opposed to refusing to start the services), run
`gb` rather than Go, recompile only when *.go or *.html files change, etc.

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

Grab the NCA repository: 

    git clone git@github.com:uoregon-libraries/newspaper-curation-app.git nca
    cd nca

You don't have to specify "nca" as the destination; I just find it easier to
use than the full name.  When reading the documentation, if you don't call it
"nca", make sure you mentally replace references to that directory / app name.

Copy some docker configuration:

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

Next, pull all pre-built images:

    docker-compose pull

You can manually build the nca_app image, but pulling it from dockerhub will be
far faster.  The docker-compose.override.yml-example file mounts
locally-compiled binaries (as well as other mutable files like the html
templates) into the container, so you really only need the image for its
complex dependencies.

Finally, run `docker-compose up`, and the application will be available at
`$APP_URL/nca`.  Note that on the first run it will take a while to respond as
the system is caching all known issues - including those on the defined live
site.

### Test Data

You won't get far without setting up some test issues.  NCA has a rudimentary
setup for grabbing issues from a live server and turning them into testable
data for local use.

The process is detailed on the [[Testing]] page.
