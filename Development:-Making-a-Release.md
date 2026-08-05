Quick guide to how we make releases.

# Creating a new branch

 1. Update the translation template file:
    ```sh
    $ make translations_update
    ```

 1. Go through the changes, and see if there is anything that looks strange, or should be adjusted:
    ```sh
    $ git diff -I '^#' po/tigervnc.pot
    ```

 1. Commit the new template file:
    ```sh
    $ git commit -m "Update translation template file" po/tigervnc.pot
    ```

 1. Create the release branch:
    ```sh
    $ git branch 1.2-branch master
    ```

 1. Check out the master branch:
    ```sh
    $ git checkout master
    ```

 1. Update the version number in these files:
    - `CMakeLists.txt`
    - `java/CMakeLists.txt`
    - `unix/xserver/hw/vnc/xvnc.c`

    If the release is 1.2.0 then the master branch should have 1.2.80 as the version number.

 1. Commit the version change:
    ```sh
    $ git commit -m "Change development version to 1.2.80" \
    CMakeLists.txt java/CMakeLists.txt unix/xserver/hw/vnc/xvnc.c
    ```

 1. Push the master branch to GitHub:
    ```sh
    $ git push --dry-run git@github.com:TigerVNC/tigervnc.git master
    
    (check that everything looks sane)
    
    $ git push git@github.com:TigerVNC/tigervnc.git master
    ```

# Beta

 1. Check out the release branch:
    ```sh
    $ git checkout 1.2-branch
    ```

 1. Update the version number in these files:
    - `CMakeLists.txt`
    - `java/CMakeLists.txt`
    - `unix/xserver/hw/vnc/xvnc.c`

 1. Commit the version change:
    ```sh
    $ git commit -m "TigerVNC 1.1.90 (1.2.0 beta)" \
    CMakeLists.txt java/CMakeLists.txt unix/xserver/hw/vnc/xvnc.c
    ```

 1. Tag the beta:
    ```sh
    $ git tag -a -m "TigerVNC 1.1.90 (1.2.0 beta)" v1.1.90 1.2-branch
    ```

 1. Push everything to GitHub:
    ```sh
    $ git push --dry-run git@github.com:TigerVNC/tigervnc.git v1.1.90 1.2-branch
    
    (check that everything looks sane)
    
    $ git push git@github.com:TigerVNC/tigervnc.git v1.1.90 1.2-branch
    ```

 1. Create a build (only Brian can do this right now)

 1. Create a release entry on SourceForge. Use the `beta` folder.

 1. Upload all the built files.

 1. Grab `README.rst` from a previous release and upload an adjusted version for this new release.

 1. Fill out the GitHub release using this template as a base:
    ```markdown
    A beta of TigerVNC 1.2.0 is now available. Lots of changes have been made since
    the last release, but the highlights are:

      - Something
      - Something else
      - Something more


    Binaries are available from SourceForge:

    https://sourceforge.net/projects/tigervnc/files/beta/1.2beta

    Regards
    The TigerVNC Developers
    ```

    ⚠️ Security issues should probably not be included in the beta announcement

 1. Use the same template as above and send an annoucement to the `tigervnc-announce` mailing list.

 1. Inform the translation project that a new release needs translation.

# Proper release

This follows the same steps as the beta, except for these changes:

 * Update `vncviewer/org.tigervnc.vncviewer.metainfo.xml.in` with the new release **before tagging**

 * Don't inform the translation project about the new release.

 * Use the simple "TigerVNC 1.2.0" as the version commit and tag message.

 * Update the HTML version of the man pages on the main web page. You can generate them using groff:
    ```sh
    $ groff -mandoc -Thtml -P-l Xvnc.man > Xvnc.html
    ```

 * Use the `stable` folder on SourceForge.

 * Mark the binaries as the default downloads for each platform

 * Include any security fixes in the release announcement

 * Publish any pending draft [security advisories](https://github.com/TigerVNC/tigervnc/security/advisories)

# Bug fix releases

No beta is done for bug fix releases, and commits should be added to the already existing release branch (e.g. 1.14-branch when creating bug fix release 1.14.1). See instructions below:

 1. Check out the release branch:
    ```sh
    $ git checkout 1.14-branch
    ```
 1. Cherry-pick the commits that should be included in the new release. Remember to use `git cherry-pick -x` to get a reference to the original commit.
    * A tip is to push a small number of commits at a time, to simplify troubleshooting if the GitHub checks do not pass.

 1. Update the version number in these files:
    - `CMakeLists.txt`
    - `java/CMakeLists.txt`
    - `unix/xserver/hw/vnc/xvnc.c`

 1. Commit the version change:
    ```sh
    $ git commit -m "TigerVNC 1.14.1" \
    CMakeLists.txt java/CMakeLists.txt unix/xserver/hw/vnc/xvnc.c
    ```

 1. Tag the beta:
    ```sh
    $ git tag -a -m "TigerVNC 1.14.1" v1.14.1 1.14-branch
    ```

 1. Push everything to GitHub:
    ```sh
    $ git push --dry-run git@github.com:TigerVNC/tigervnc.git v1.14.1 1.14-branch
    
    (check that everything looks sane)
    
    $ git push git@github.com:TigerVNC/tigervnc.git v1.14.1 1.14-branch
    ```

 1. Create a build (only Brian can do this right now)

 1. Create a release entry on SourceForge. Use the `stable` folder.

 1. Upload all the built files.

 1. Grab `README.rst` from a previous release and upload an adjusted version for this new release.

 1. Update the HTML version of the man pages on the main web page. You can generate them using groff:
    ```sh
    $ groff -mandoc -Thtml -P-l Xvnc.man > Xvnc.html
    ```

 1. Fill out the GitHub release using this template as a base:
    ```markdown
    The bugfix release TigerVNC 1.14.1 is now available. This release fixes a number
    of regressions, the most prominent being:

      - Something
      - Something else
      - Something more


    Binaries are available from SourceForge:

    https://sourceforge.net/projects/tigervnc/files/stable/1.14.1

    Regards
    The TigerVNC Developers
    ```

 1. Use the same template as above and send an announcement to the `tigervnc-announce` mailing list.