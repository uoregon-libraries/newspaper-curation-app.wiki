# Creating a new publisher

Creating a publisher for UO is trickier than it might be for everybody, so this is probably internal-only documentation.

For NCA to get a new publisher on-boarded, several things have to happen manually:

- Add a title to NCA with sftp credential information.
- If necessary, import the title to oregonnews.uoregon.edu's: see [[Adding Titles]].
- Add a user to the sftp server.  This is handled via our internal sftp server's script at `/usr/local/scripts/addsftpuser.sh`.
  - e.g., `/usr/local/scripts/addsftpuser.sh "newpublisher" "Pas$w0rd"`
- Symlink the sftp server's location so NCA can see it.  NCA's server has a helper script at `/usr/local/scripts/add-sftp-symlinks.sh` which lists which publishers' directories may need links.