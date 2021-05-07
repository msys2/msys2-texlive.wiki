These packages need to updated only once a year, usually in the month of April, watch https://tug.org/texlive/doc/texlive-en/texlive-en.html for finding out the update.

## Pre-requisites

- Have maintainer access to this Repository. (Ask msys2org members [@lazka](https://github.com/lazka))
- Have Python 3.7+ installed (works in any OS but tested on Windows). This guide assumes you have installed Python from https://python.org and on cmd.
- GPG and Git

## Steps

1. First, go to [Actions page](https://github.com/msys2/msys2-texlive/actions/workflows/build.yml) and run the Workflow. If the checks passed you can go to the next step or else stop and fix the error.
2. Second, [Create a new release](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/managing-releases-in-a-repository#creating-a-release) with the tag in the format of `YYYYMMDD` see how it is done previously [here](https://github.com/msys2/msys2-texlive/tags). This should trigger an Action and it should upload quite a lot of assets to Release section and it should update the Release body with checksums.
3. Check whether the previously created Action worked as expected with no failures. If there are failures, you should [delete the release](https://docs.github.com/en/github/administering-a-repository/managing-releases-in-a-repository#deleting-a-release) and follow step 2 again.
4. Now, if everything works as expected, git clone `https://github.com/msys2/MINGW-packages/` in a folder say, `C:\MINGW-packages` and checkout to a branch called `texlive-YYYY`(say.).
5. Next create a [Python Virtual Environment(venv)](https://docs.python.org/3/library/venv.html), like
   
   ```cmd
   python -m venv testvenv
   ```
6. Activate the previously created environment and install this project.

   ```cmd
   .\testvenv\Scripts\activate
   pip install https://github.com/msys2/msys2-texlive/archive/refs/heads/main.zip
   ```
7. Verify, whether the previous steps worked by checking whether the command `msys2-texlive` works.
   ```cmd
   > msys2-texlive
   usage: msys2-texlive [-h] {build,makepkgbuild} ...

   Prepare texlive archives.

   positional arguments:
      {build,makepkgbuild}

   optional arguments:
      -h, --help            show this help message and exit
   ```
8. Now run, these commands to update the `texlive-*` other than `texlive-bin` that is in `C:\MINGW-packages`(you previously cloned them) repository.
   ```cmd
   msys2-texlive makepkgbuild C:\MINGW-packages
   ```
   ```cmd
   > msys2-texlive makepkgbuild C:\MINGW-packages
    Getting https://mirror.ctan.org.
    Try: 1/10
    Downloading texlive.tlpdb
    Downloading https://mirror.unpad.ac.id/ctan/systems/texlive/tlnet/tlpkg/texlive.tlpdb to C:\Users\msys2\AppData\Local\Temp\tmpcwfatyfi\texlive.tlpdb
    Try: 1/10
    Downloaded texlive.tlpdb
    Downloading https://mirror.unpad.ac.id/ctan/systems/texlive/tlnet/tlpkg/texlive.tlpdb.sha512 to C:\Users\msys2\AppData\Local\Temp\tmpcwfatyfi\texlive.tlpdb.sha512
    Try: 1/10
    Downloading https://mirror.unpad.ac.id/ctan/systems/texlive/tlnet/tlpkg/texlive.tlpdb.sha512.asc to C:\Users\msys2\AppData\Local\Temp\tmpcwfatyfi\texlive.tlpdb.sha512.asc
    Try: 1/10
    gpg: key 0D5E5D9106BAB6BC: 2 signatures not checked due to missing keys
    gpg: key 0D5E5D9106BAB6BC: "TeX Live Distribution <tex-live@tug.org>" not changed
    gpg: Total number processed: 1
    gpg:              unchanged: 1
    gpg: Signature made Thu May  6 05:22:56 2021 JST
    gpg:                using RSA key 4CE1877E19438C70
    gpg: Good signature from "TeX Live Distribution <tex-live@tug.org>" [unknown]
    gpg: WARNING: This key is not certified with a trusted signature!
    gpg:          There is no indication that the signature belongs to the owner.
    Primary key fingerprint: C78B 82D8 C795 12F7 9CC0  D7C8 0D5E 5D91 06BA B6BC
        Subkey fingerprint: D8F2 F860 57A8 57E4 2A88  106A 4CE1 877E 1943 8C70
    Parsing texlive.tlpdb
    ```
9. Now you can see it changed things in `C:\MINGW-packages`, and it's time to update the binary package `texlive-bin`(requires some more work :wink:).

10. First go to, https://github.com/TeX-Live/texlive-source and find the commit message like `tardate 2021` or something and copy the commit id.
11. Then run this, (remember to replace `<the commit you copied>` with the commit you copied in the previous step :wink:)
    ```cmd
    > msys2-texlive makepkgbuild C:\MINGW-packages --texlive-bin --source-commit="<the commit you copied>"
    ```
    This will update the `texlive-bin` package in `C:\MINGW-packages`.
12. Now, time for patching(usually no work is needed), check whether the previous patches there are needed. If not needed remove. Try [building the package](https://www.msys2.org/wiki/Creating-Packages/#building) and check if things compile properly without any error.
13. If everything works as expected without any error, go to `C:\MINGW-packages` and commit and push the package to your fork and make a PR. See [this guide](https://www.msys2.org/wiki/Creating-Packages/#commit) for help.
14. Someone from the MSYS2 team, will review and merge the PR. You should make sure the Pacman hooks don't fail there. Also, try and test the built binaries from CI locally by compiling a simple document.

Great you have updated the texlive package for MSYS2.
