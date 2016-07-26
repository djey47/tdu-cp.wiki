## Releases
Tag is applied on last commit from master, with name following:

    [Patch major version]-[Category]-[Increment]

, where:
* **Patch major version** is >= 2.00A
* **Category** : ALPHA / BETA / STABLE
* **Increment** : indicates rank of release for given category.

e.g: _TDUF-2.00A-ALPHA-3_

### How to make a release ?
Use Linux shell script:

    cd tducp-scripts/src/main/shell/build
    ./release.sh <tag>

Then, files have to be processed and packaged to work on a TDU install, so please refer to [[this section|Deploy-changes-to-TDU]] for details.