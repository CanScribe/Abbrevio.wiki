# Definition

Variables are specially formatted text elements that can be placed in the substitution text of a combo. Every time Beeftext perform a combo substitution, the content of each variable is evaluated and the variable is replaced by the result of this evaluation.

# Format



# List of available variables

## #{clipboard}
The `#{clipboard}` variable is replaced by the text currently stored in the system clipboard. If the clipboard contains rich text, the formatting is lost. If the clipboard is empty or does contains anything other than text (for instance an image or any other form of binary data), the variable is simply ignored.

## #{date}
The `#{date}` variable is replaced by the current date. The format and language used depends on the system's region and language settings.

## #{time}
The `#{time}` variable is replaced by the current time. The format and language used depends on the system's region and language settings.

## #{dateTime}
The `#{dateTime}` variable is replaced by the current date and time. The format and language used depends on the system's region and language settings.

## #{dateTime:<format>}
The `#{dateTime:<format>}` variable is replaced by the current date and/or time in with a formatting specified by 
_\<format\>_ . For translatable portions (for instance the day of the week), the language used is the system language.

**todo**: document the format parameter.

## #{combo:}
The `#{combo:<comboText>}` variable is replace by the substitution text of the combo defined by the parameter _\<comboText\>_. For example, if you have a combo `xxfn` with the substitution text `John Fitzgerald`, and another combo `xxln` with the substitution text `Kennedy`, you can create a third combo `xxname` with the substitution text `#{combo:xxfn} #{combo:xxln}`, which will give you `John Fitzgerald Kennedy` as a result.

During the evaluation of a `#{combo:}`, variables within the sub-combos are also evaluated provided they do not create an endless loop. If an endless loop is detected, the #variable creating the loop is not evaluated.

## #{cursor}
The `#{cursor}` variable is a special variable. It is not evaluated. It is removed, but it determines the the position of the text cursor at the end of the substitution. If multiples occurrences of the `#{cursor}` are found, only the on first is used to determine the final position of the text cursor.
