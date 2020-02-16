Optiperl takes searching and replacing very seriously. It has many powerful tools to search and / or replace text in your project or entire folders, with or without prompting.
Pattern-Search
Optiperl has the following tools to search and replace:

*   [[Standard find dialog|Standard-search-and-replace]] at menu Search / Find
*   Search again (for the next match after the cursor position) using the last pattern in the above dialog at menu Search / Find again
*   [[Regular expression search / replace|Pattern-Search]] at menu Search / Advanced Search & Replace
*   [[Regular expression search / replace|Pattern-Search]] in the project at menu Project / Search & Replace
*   [[Regular expression search / replace|Pattern-Search]] in the [[File Explorer]] that can search in selected files or folders by pressing the "Find" button.

**Examples using Regular expression search / replace**

_Adding a comment before each subroutine containing the subroutines name and normalizing the spacing between subroutines._

Find: `}[\n\s\t]+sub +(\w+)`

Replace: `}\n\n#####\n# Subroutine: \1\n#####\nsub \1`

_After changing what a heavily used subroutine parameters should be, you need to add the parameter "1" on all the instances of calling the subroutine (the subroutine is called "mysub"):_

Find: `([\s\t]*mysub\s*\([^)]+)\)`

Replace: `\1,"1")`