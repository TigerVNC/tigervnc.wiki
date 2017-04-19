Quick guide to how we make releases. First we need to prepare a release branch:

 1. Update the translation template file:
    ```sh
    $ make translations_update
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

    If the release is 1.2.0 then the master branch should have 1.3.80 as the version number.

 1. Commit the version change:
    ```sh
    $ git commit -m "Change development version to 1.3.80" \
    CMakeLists.txt java/CMakeLists.txt unix/xserver/hw/vnc/xvnc.c
    ```

 1. Push the master branch to GitHub:
    ```sh
    $ git push --dry-run git@github.com:TigerVNC/tigervnc.git master
    
    (check that everything looks sane)
    
    $ git push git@github.com:TigerVNC/tigervnc.git master
    ```

The next steps are the same for the first release on a branch, and any subsequent bug fix releases:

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
    $ git commit -m "TigerVNC 1.2.3" \
    CMakeLists.txt java/CMakeLists.txt unix/xserver/hw/vnc/xvnc.c
    ```

 1. Tag the release:
    ```sh
    $ git tag -a -m "TigerVNC 1.2.3" v1.2.3 1.2-branch
    ```

 1. Push everything to GitHub:
    ```sh
    $ git push --dry-run git@github.com:TigerVNC/tigervnc.git v1.2.3 1.2-branch
    
    (check that everything looks sane)
    
    $ git push git@github.com:TigerVNC/tigervnc.git v1.2.3 1.2-branch
    ```

 1. Create a build (only Brian can do this right now)

 1. Update the HTML version of the man pages on the main web page. You can generate them using groff:
    ```sh
    $ groff -mandoc -Thtml -P-l Xvnc.man > Xvnc.html
    ```

 1. Create a release entry on bintray.com. Use `stable` for final releases and `unstable` for betas.

 1. Fill out the GitHub release using this template as a base:
    ```markdown
    TigerVNC 1.2.3 is now available. Lots of changes have been made since
    the last release, but the highlights are:

      - Something
      - Something else
      - Something more

    Binaries are available from bintray:

    https://bintray.com/tigervnc/stable/tigervnc/1.2.3

    Regards
    The TigerVNC Developers
    ```

 1. Use the same template as above and send an annoucement to the
    `tigervnc-announce` mailing list.
