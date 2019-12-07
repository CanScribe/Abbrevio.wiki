# Introduction

This document describes how to translate Beeftext in a new unsupported language. This process does not require any developer skills.

# Qt Linguist

Beeftext is build upon [Qt](https://www.qt.io/), a popular multi-platform programming framework. Qt offers a powerful translation mechanism, and a dedicated program, Qt Linguist.

[[/assets/images/QtLinguistScreenshot.png|Qt Linguist]]

Qt Linguist is distributed within the Qt framework, which is quite a huge download, and can be frightening for non-developers because of the many choices offered by the installer. Fortunately, Standalone installation programs have been made available by [Thierry Lelegard](https://github.com/lelegard). The release are listed [here](https://github.com/lelegard/qtlinguist-installers/releases). Here is a direct link to the installer for the latest release at the time of writing of this 
page:

- [Download Qt Linguist](https://github.com/lelegard/qtlinguist-installers/releases/download/v5.12.0/QtLinguist-5.12.0.exe).



# Procedure

1. Contact the [developer](mailto://info@beeftext.org). He will generate and send you the two translation files (beeftext_XX.ts, and xmilib_XX.ts), setup for your language.
2. Using Qt Linguist, translate the sentences in your language.
3. Send the completed translation files back to the developer.

Your translation file will then be integrated in the Beeftext and XMiLib repositories, and the compiled translation files will be published on the [[User provided translations|User-provided-translations]] page.

