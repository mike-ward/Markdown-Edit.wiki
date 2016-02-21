Snippets
========

Snippets allow the quick insertion of words or phrases by typing a
trigger word and then the `TAB` key. This can improve the speed and
proficiency of writing documents. Snippets are stored in a text file
that can be edited by pressing `F6`.

Snippets are activated by typing the trigger word and pressing `TAB`.

Snippets consist of a single line starting with:

-   a single trigger word (can include non alpha-numerics)
-   one or more spaces
-   text that will replace the word

Example

    mde  [Markdown Edit](http://markdownedit.com)

With this snippet defined, open Markdown Edit and type

    mde[TAB]

Where `[TAB]` is the tab key.

The `mde` text is replaced by

    [Markdown Edit](http://markdownedit.com)

Snippet Substitution Parameters
-------------------------------

-   $CLIPBOARD$ - is replaced with clipboard contents (text only)

-   $END$ - Positions the cursor after insertion. For instance

    mde [Markdown $END$ Edit](http://markdownedit.com)

    positions the cursor between *Markdown* and *Edit*

-   $DATE$ - is replaced with the current date and time

-   $DATE("format")$ - format is any valid .NET date format
    (<http://www.dotnetperls.com/datetime-format>)

-   $NAME$ - Where `NAME` can be any word including underscores. When
    the snippet is triggered, the parameter will be highlighted waiting
    for input. There can be multiple substitution parameters in
    a snippet. Here's how the *link* snippet is defined:

    link [$link\_text$]($link_url$) $END$

When triggered, the snippet will expand as `[link_text](link_url)`, with
`link_text`, highlighted. Type the link text and press `TAB`. Now the
`link_url` text is highlighted. Enter the link URL and press `Enter`.
The cursor moves one space past the closing parenthesis.

The description sounds more complicated than it is. Try it and you'll
see that it's an easy and natural work flow.

-   `\n` - insert a new line

If you delete this file, Markdown Edit will restore it with the default
snippets.

Multiline Snippets
------------------

This makes writing/updating snippets that are several lines long easier.
Example:

    signed::
    Mike Ward
    Developer

    Living somewhere in the USA
    ::

Simply add two semicolons after the snippet name, type your text and
then end the snippet with two semicolons (on a new line)
