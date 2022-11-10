

# ToDo

block style settings
* table cell text align
* block text align
* code block line numbers

table cell composition

list item align (in edit mode)

data definition

setting heanders


# Tapir's Markdown Format (`.tmd`)

## Goals

Main goals:

1. make every details specified
2. make unrendered texts readable enough (the readibility is surely a bit lower than non-markup texts)
3. make rendering implementation efficient enough (may be not extreme efficient) and simple
4. less error prone
5. simple to learn
6. extensible for custom style and custom data

For 2, punctuations (instead of letters) are used as marks.
And, considering language differences, punctuations `"'$` are not used as marks:

If a SHOULD is broken, the render output is implementation dependent.
If nothing are broken, then all qualified implementation should output the eqivalent HTML code.

Some features and user needs:

* Syntax checker may insert some comment text in a `.tmd` file to show errors abd warnings, such as
  * sup and sub format signs both present
  * + and - format signs both present
  * code span in code span
  * warning: http://abc is defined as https://xyz
* block attributes
  * id
  * class
* custom span style
* code block
  * show code line number (core optional render extensions)
  * set starting line number (core optional render extensions)
  * emphasize some lines (through custom render extensions)
* table block
  * rowspan and colspan
  * easy to composite complex tables
* custom data saved as pages
  * render a `.tmd` page as a presentation, and embed the presentation in another `.tmd` page as a custom block.
  * painter
* custom data blocks
* easy to do block nesting
  * ex. blockquote nests code block
* custom style, even for lines in code blocks
  * at least support setting classes

Thoughts:

* embedding custom data should be read-only.
  Edit-able custom data should be saved in external files.
* there are so many embedding tags in HTML now: https://developer.mozilla.org/en-US/docs/Learn/HTML/Multimedia_and_embedding/Other_embedding_technologies
  Maybe most custom data should be rendered in canvas or html.

## Rendering

Levels of renders

* built-in render
* core optional render extensions
* custom render extensions

## Data Definition

```
<def name 1>: bla bla

<myBlock>:
block text ...
block text ...
block text ...

<myCodeBlock>: [[
    data data ....
    data data ....
    data data ....
    data data ....
]]

<blockDataWithoutSyntax>: @[[
    data data ....
    data data ....
    data data ....
    data data ....
]]
```

A definition with a blank name make the following block invisible.
```
<>:
block text ...
block text ...
block text ...
```

Then we can use the defined data by using `@<data name>` later.

The from `<...>` must not cross lines to be valid, either in definitions or uses.

Data definition names must not contain punctuations.

Each data definitions must be within a seperated block.

## Character Escaping

A `\` char escapes the next (punctuation) character, to make the next character behave as a normal character.
A `\` character is rendered as the normal `\` character when it is followed by a non-punctuation character.
The sequence `\\` is also rendered as one normal `\` character.

## Inline Elements

### Built-in text styling

`{...}` marks a text span.

```
{text text}/ italic (emphasis)
{text text}* bold (strong)
{text text}^ sup
{text text}& sub
{text text}_ underline
{text text}~ cross line
{text text}` inline code
{text text}+ larger size
{text text}- smaller size

{text text}`/*_~
```

* The format signs may be composited.
* Format signs are only meaningful when they closely follow a `{...}`.
* A format sign composition ends when a non-format sign is encountered.
* `{...}` without a following format sign composition is viewed as be following by `` ` `` (inline code).

### URIs

remote URLs:

```
http://sss
https://example.com/fav.png
```

local paths:

```
page.tmd
./page.tmd
../project/page.tmd
/root/project/page.tmd
cover.png
```

### Links and Link Definitions

```
{link text}[link def]
[both link text and def]

&[link def]: http://abc
[both ... def]: https://abc
[... and def]: https://abc
[both link ...]: https://abc
```

URIs are not needed to be defined (or they define themselves):

```
{link text}[http://abc]
[http://abc]
```

`[...]` may be followed by format signs if it denotes a link.

Notes:

* bare `http://abc` will not be rendered as a link.
* `&[link def]: http...` means creating a reference item in the end of the page.
* The `[link def]` must follow closely `{link text}`.
  There must not be other characters between them.
* The leading and ending spaces of link definition text are ignored.
* In a valid link definition, `]: ` (3 characters) must present.

### Media Asset Embedding


```
!{}(media uri def)
!(media uri def)

(media uri def): media-path
```

If `media uri def` is a remote URL, then it doesn't need to be defined.
Otherwise, if the definition `(media uri def)` is not found,
then `media uri def` will be viewed as local file path.

A media asset may be used to link elsewhere.

```
!{alt-text}(media uri def)[link def]
!{alt-text}(media uri def)[media uri def]
```

The latter one links to itself.

## Heading

```
# Head 1 #####################################

## Head 2 ####################

### {Head 3}/ ###
```

A head line must follow a blank line and and be following by another blank line.

Tailing `#` character groups which are lead by spaces are ignored in rendering.
They are only for visual effects in editing mode.
A line contains only tailing a `#` character group is not viewed as a blank line.

A tailing `#` character group also means a force line break in multiple text block context.

## Horizontal lines

3+ `-` characters.

```
---
```


## Blocks

### Comment Bloks

A text block starting with `//` forms a comment block.

```
// comment line

// not recommended
comment block

// recommended
// comment block
```


All blocks are contained in the top block.

Some blocks are enclosed in speciall marks, some are natually formed.
Blocks are seperated by blank lines.
A blank line is line which doesn't contain non-space characters.

Some blocks are leaf-only blocks, such as comment blocks and code blocks.


### (Optional) block headers

```
(( attribute header ))
block data
block data
```

An attribute header contains several key-value pairs,
which may be used for custom stylying.

Each block may also have a format header line at the start.

```
< left-aligned
> right-aligned
| center-aligned
~ cross-lined
_ underlined
/ italic
* bold
+ larger text
- smaller text
` code text
```

For exampll:

```
|~
this text block will
be cross lined and centered.
```

### Pre blocks


Pre block:

```
[[
package main

func main() {
}
]]
```

A code block may not nest other blocks.

A code block may be nested in another block.
Implementation node: in HTML,
`<pre>` is a block-level element and `<p>` is not.
It's not possible to put block-level elements inside `<p>`.

### Bullet list blocks


```
. aaa
... text text
... text text
. bbb
... aaa bbb
  
  
Unordered list:

* aaa
..* text text
..* text text
* bbb
..* aaa bbb
```

```
Ordered list:

+ aaa
--= text text
-- text text
+ bbb
--+ aaa bbb
```


```
define list:

: dt 1
  : dd 1
: dt 2
: dt 2 b
  : dd 2
```

		

```
Hybrid signs:

: aaa
  * bbb
: ccc
  - ddd
    : eee
```

Notes:

* an item in a list must starts with several indent spaces and sign which is followed by exactly one space.
* the indent (relative its parent list) of a nested list is exactly 2 spaces.
* the signs for the items in the same nested block must be identical.

Maybe, using TAB to ident is not a bad idea.

### Quoting blocks

```
> > > ref 1 ref 1
ref 1 ref 1
> > 
> > * list item 1
> > * list item 12
```

Not good, it is verbosely to nest code block, we must do

```
> quote quote
quote
> > ```
> > code code
> > ```
> quote
> quote
```

Or use data references:

```
> quote quote
quote
> > @<code data>
> quote
> quote
```

### Table blocks


```
table 1:

==
  # {head 1}*
  # {head 2}*
  # {head 3}*
==
  # {name 1}*
  < row 1 col 2
  | row 1 col 3
==
  # {name 2}*
  > row 2 col 2
  < row 2 col 3

table 2:

||
  # header 1
  | row 2 col 1
  | row 3 col 1
||
  # header 1
  - row 2 col 2
  - row 3 col 2
```

Only toppest and leftest cells may start with `#`, which means starting a header cell.
Top header cell texts are always bottom+center and left header cell texts are always right+middle.
Ohter cell texts are always middle aligned vertially,
and we can use `<|>` characters to specify the horizotal text alignments in those cells.

Use data references:

```
<list1>:
* cell 1
* cell 2
* cell 3

<list2>:
* cell 1
* cell 2
* cell 3

<list3>:
* cell 1
* cell 2
* cell 3

table 1:

==
  @<list1>
==
  @<list2>
==
  @<list3>

table 2:

||
  @<list1>
||
  @<list2>
||
  @<list3>
```


## Golang Implementation

