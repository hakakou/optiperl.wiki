With the standard find & replace dialog you can look and replace for simple text in the file being edited. While the dialog is open, you can also edit the script. Selecting the command at menu Search / Find again, will find the next match after the cursor position.

_Case sensitive_

Whether the case of the text to find will matter while matching

_Whole words only_

Whether the text to find will be a part of a word or must be a whole word

_Regular expression_

Enables very simple metacharacters for the find text, like

`$ ^ + ? .`

It also enables the replacement text to contain the metacharacters:

`\n` New line

`\t` Tab

Do not enter more complex regular expressions here. The [[Pattern search / replace dialog|Pattern-Search]] is better and has more functionality.

_Prompt on replace_

If you have enabled replace, then you will be prompted for each replacement.

_Direction_

Search text either in a forward direction or backwards.

_Scope_

Whether to confine the search in the selected block or the entire file

_Origin_

Begin the search from the cursor position or from either the selected block or the entire file (depending on scope)