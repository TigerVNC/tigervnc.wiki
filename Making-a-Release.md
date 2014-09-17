Quick guide to how we make releases:

 1. Create a release branch (unless a bug fix release):
    ```sh
    $ git branch 1.2-branch master
    ```

 1. Check out the release branch and update the version number in these files:
    - `CMakeLists.txt`
    - `java/CMakeLists.txt`
    - `unix/xserver/hw/vnc/xvnc.cc`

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
