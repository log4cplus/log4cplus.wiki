# Release Procedure

This describes log4cplus release procedure:

 1. Update `ChangeLog` file with worthy changes.

 2. Make sure that version information in `version.h` and `configure.ac` is up
to date. Run `scripts/propagate-version.sh` followed by
`scripts/doautoreconf.sh`. _Do not forget to commit the changes._

 3. Run `scripts/prepare_dist_from_git.sh` to prepare tarballs. _Do not tag the
revision, yet._

 4. [Upload tarballs][4] to SourceForge.

 5. Send announcement to <log4cplus-devel@lists.sourceforge.net>.

 6. Tag revision on branch.

 7. Add release to [log4cplus GitHub releases][3] with attached tarballs.

[3]: https://github.com/log4cplus/log4cplus/releases/
[4]: https://sourceforge.net/projects/log4cplus/files/
