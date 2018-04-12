Newspaper Curation App - User Setup
===

First-time Setup
---

Once the applications are installed and configured, set `DEBUG` to true in the
PHP application's settings.  This lets you fake a sysadmin login via
`http://your.site/nca-legacy/user-list.php?debug_user=sysadmin`.  You can then
set up other users as necessary.  Once you have Apache set up to do the
authentication, you can (and should) turn off `DEBUG`.

### Gotcha

Note that due to my own incompetence, the legacy app `debug_user` flag doesn't
work for the new Go-based app, so you have to visit one of the non-legacy paths
with `debuguser=sysadmin`.  e.g., `/nca/workflow?debuguser=jechols`.  Dang it.

However, this should only affect developers.  In production, you set up users
via the legacy app, not the new app.  If you use the defaults, you can identify
legacy vs. new paths from the URL (e.g., `/nca/...` vs. `/nca-legacy/...`).

### Double-Gotcha

*Note that we're still lacking one of the user roles due to the legacy PHP app
not yet being ported over*.  This means that you have to modify the database to
give users the ability to be a "workflow manager".  A workflow manager is one
who can push uploaded issues into the workflow from the "Uploads" section of
NCA.

If you need this role (as opposed to using the command-line approach to
queueing uploaded issues), it's easy to do just by adding ",workflow manager"
to somebody's roles list in the database:

    UPDATE users SET roles=concat(roles, ",workflow manager") WHERE id = X

(X must be the id of the user you wish to modify, though if you didn't realize
that, direct database manipulation should probably be avoided)

**Triple-gotcha**: If you edit a workflow manager using the web interface, this
role will be lost and you'll have to manually add it again.

Development
---

If you use Docker, you should be able to use the aforementioned `debuguser` and
`debug_user` query arguments without any modifications.  If you don't use
Docker, make sure you start NCA's `server` with `--debug` and make sure the PHP
app's `DEBUG` constant is true.

You can then set your fake user to a full admin or whomever you need in order
to test out permissions or workflow actions.
