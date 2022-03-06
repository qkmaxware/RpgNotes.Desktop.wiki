Articles are markdown files that are used to represent entities within your world. These files can be identified by their extension such as *.md, *.markdown, and *.mkdown. They could represent characters, locations, vehicles, world events, or even session notes. 

# Viewing Articles
When you open an article, by double clicking it in the explorer, it will automatically open to a rendered view of the article. In this screen, the article's markdown content is automatically rendered to HTML and displayed on screen in a visually appealing way (as defined by markdown [syntax](https://www.markdownguide.org/)). 

<p align="center">
    <img src="https://github.com/qkmaxware/RpgNotes.Desktop/blob/root/docs/images/Editor.Rendered.PNG?raw=true">
</p>

## Changing to Edit Mode
Clicking the <img width=16 src="https://raw.githubusercontent.com/qkmaxware/RpgNotes.Desktop/root/wwwroot/static/images/edit.svg"> button will change the article mode to edit mode and allow you to see and edit the markdown contents. For information on editing articles see [here](#editing-articles).

## Viewing Metadata
Clicking the <img width=16 src="https://raw.githubusercontent.com/qkmaxware/RpgNotes.Desktop/root/wwwroot/static/images/info.svg"> button will bring up a side-panel that will show an article's metadata. Metadata is data about the article that has meaning, but is not necessarily a part of its content. Things like dates when events happened, or character stats could be examples of metadata. 

# Editing Articles
When editing articles, you have complete control over the content and the metadata.

<p align="center">
    <img src="https://github.com/qkmaxware/RpgNotes.Desktop/blob/root/docs/images/Editor.PNG?raw=true">
</p>

## Metadata
Article metadata is defined using [YAML syntax](https://yaml.org/) within the front-matter of an article's content. Front-matter is a special term used to describe a section of data surrounded by triple dashes (---) at the very start of the article. In the case of the above example, the article has 2 metadata fields, a date string as well as a list of tags. 

## Editing Tools
A toolbar is provided along the top of the editor in which options are provided to quickly insert markdown elements into the article contents. From left to right, the options are:
| Icon | Description |
|------|-------------|
| H<sub>1</sub> | Create a new first level header
| H<sub>2</sub> | Create a new second level header
| H<sub>3</sub> | Create a new third level header
| <strong>B</strong> | Bold selected text
| *i* | Italicize selected text
| <u>U</u> | Underline selected text
| <s>O</s> | Strikethrough selected text
| x<sup>2</sup> | Make selected text superscript
| x<sub>2</sub> | Make selected text subscript
| " | Make the selected text a blockquote
| <img width=16 src="https://raw.githubusercontent.com/qkmaxware/RpgNotes.Desktop/root/wwwroot/static/images/unorderedList.svg"> | Create an unordered list template at the cursor
| <img width=16 src="https://raw.githubusercontent.com/qkmaxware/RpgNotes.Desktop/root/wwwroot/static/images/orderedList.svg"> | Create an ordered list template at the cursor
| <img width=16 src="https://raw.githubusercontent.com/qkmaxware/RpgNotes.Desktop/root/wwwroot/static/images/link.svg"> | Create a connection between this article and another
| save | Save the article to disk

## Saving Articles
After any changes, it is wise to save the contents of the article. Pressing the **Save** button in the toolbar will allow the file to be safely closed without any loss of changes. At the moment, there is no autosave feature and all articles will have to be manually saved after chagnes.

## Changing to View Mode
Clicking the <img width=16 src="https://raw.githubusercontent.com/qkmaxware/RpgNotes.Desktop/root/wwwroot/static/images/view.svg"> button at the far right of the toolbar will change the article mode to view mode and allow you to see the rendered contents. For information on viewing articles see [here](#viewing-articles).

## Connection Syntax
RpgNotes.Desktop uses a special syntax to create connections between articles. When using the <img width=16 src="https://raw.githubusercontent.com/qkmaxware/RpgNotes.Desktop/root/wwwroot/static/images/link.svg"> button in the toolbar, the creation of these links are automated. However, they can also be created manually using the following syntax:

[ [ Path To Article From World Root&#124;Optional Alternative Text ] ] (Optional Relationship Identifier)

Given the above syntax, all of the following are valid connections:
| Example | Result |
|---------|--------|
| [ [ Path/To/MyArticle.md ] ] | Creates a link with the text "MyArticle" |
| [ [ Path/To/MyArticle.md&#124;My Cool Article ] ] | Creates a link to the same article as previous, but with the text "My Cool Article" |
| [ [ Path/To/MyArticle.md ] ] (Father Of) | Creates a link to the same article as previous, but describes the relationship as "This article is the father of MyArticle" |
| [ [ Path/To/MyArticle.md&#124;My Cool Article ] ] (Father Of) | Creates a link to the same article as previous, but with the text "My Cool Article" and describing the relationship as "This article is the father of MyArticle" |
