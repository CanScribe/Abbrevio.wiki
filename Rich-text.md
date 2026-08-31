# Abbrevio v8.0 dropped support for rich text.

v6.x and v7.x of the original Beeftext codebase had basic support for rich text combos (i.e. combos containing text with custom fonts and colors, hyperlinks, etc...).
Starting with v8.0, Abbrevio does not support rich text anymore. Emojis are considered plain text, so they will still be supported.

# Motivation.

The main goal of Abbrevio is to work with 99% of the applications. The rich text feature is provided by the [Qt framework](https://www.qt.io/). It works perfectly fine for Qt applications, and can be converted to HTML. However, ensuring that the result looks as expected in every application is extremely difficult. 

The amount of time required to deal with issues related to rich text was impacting development to a point where there had been no new feature in more than 6 months on the original codebase.

As a consequence, the developer decided to drop support for rich text. This decision led to the availability of new exciting features: server-less synchronization across multiple computers, insertion of keystrokes such as Tab or Enter, and more.

# Transition.

If you have at least one rich text combo in you library:

- Beeftext v7.2 (the last release before the Abbrevio rebrand) displayed a message informing you of the change.
- v8.0 offers you the following options: 
   - Convert your rich text combos to plain text.
   - Delete them.
   - Exit the application. This option will give you the opportunity to revert to v7.2.

# What to do if you absolutely need rich text.

- Keep v7 and disable automatic updates.
- Switch to a professional product from a software company that has enough resources to correctly support rich text, such as [Phrase Express](https://www.phraseexpress.com/) and [TextExpander](https://textexpander.com/).
