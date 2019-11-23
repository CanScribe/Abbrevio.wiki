# Introduction

Beeftext v6.0 introduces rich text. It is now possible to use formatted text in combos (i.e. text with specific font family, color, size).



# Limitations

- **At the moment Beeftext offers no suitable editor for rich text combos**. It will be implemented in a future version. For now, the best way to create a rich text combos is to author them in a capable editor (Word, LibreOffice/OpenOffice, Outlook...), and to paste the snippet in the combo creation dialog (do not forget to change the type of combo to 'Rich Text' before pasting.
- Beeftext does not store images. If you want to use an image, make sure it is linked, an not embedded. Embedded images may work for a while because some applications place a copy of the image in the user's temporary folder, but it will be erased by the system at some point, and the combo will stop functioning properly.
- Beeftext is built upon the Qt framework, which uses HTML for rich text. Some applications, like Wordpad, apparently do not support HTML formatted text, and as a consequence, will not properly work with Beeftext.
- Variables in rich text snippets do not work properly at the moment.