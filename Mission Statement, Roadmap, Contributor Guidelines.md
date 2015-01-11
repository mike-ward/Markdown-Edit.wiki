## Mission Statement

Markdown Edit is a low distraction Windows desktop editor for authoring Markdown documents based on the [CommonMark](http://commonmark.org) standard. The aim is to provide a helpful but not overly friendly environment. The user is assumed to be competent at using text editors. As such, an emphasis is placed on keyboard shortcuts. Dialogs, status indicators and menus are minimal or removed to promote focus on editing tasks. 

Markdown Edit will not support other dialects of Markdown but will support CommonMark extensions as they become available. Other *Markdown-like* languages may be supported depending on applicability and community feedback.

The Markdown Edit project is open to all and your participation at any level is encouraged.

## Roadmap

### Version 1.2

- Add common symbols to default snippets - implemented
- Snippet parameters - implemented
- Remember cursor position in recent files - implemented
- List continuation (when typing) - implemented

### Version 1.3

- Settings dialog (for more common stuff)
  * Single modal dialog (in-frame?)
  * Activated from icon on the toolbar
- Review mode (could just be keyboard shortcuts to open next/previous file in folder)
- Hanging indent for word wrapped lists and blockquotes only (not sure this is possible in Avalon Edit)

### Version 1.4

- Multiple Document Interface
  * No tabs
  * Numbered buttons in the title bar for navigation plus keyboard shortcuts
  * Keep the single document interface feel
  * Opt-in. Ctrl+Shift+N to open new slot
  * Remember open documents in this mode

### Version 1.5

- Provide for localization

## Contributor Guidelines

There are a number of ways to contribute:

- Bug Reports: Yep, they happen and it's important catalog them for further investigation. Please use the Issues feature here in Github to report problems.
- Feature Requests: Got an idea for a feature. Open an issue. That way we can all see and comment on it.
- Pull Requests: Please check with me before you write something. I may already be working on that feature. Don't be surprised if I extensively edit your pull request. I'm anal that way. (I'm also a ReSharper freak).
- Fix My Prose: Dammit Jim, I'm a programmer, not an English major.
- Snippets, Templates, and Themes: Got a cool theme or some killer snippets? Send them to me. Better yet, open an issue and put them there so we can all see and comment on them.
- Logo - Something that incorporates the current icon with the name. [insert Dammit Jim comment here]
- Write a review (a nice one I hope)

## Tools Required to Build

- [Visual Studio 2015](http://msdn.microsoft.com/en-us/vstudio/aa718325.aspx) (uses C# 6.0 features)
- [WiX](http://wixtoolset.org/)
- [Chocolatey](https://chocolatey.org/)