After successful installation, browse to the "Manage Display" settings page,
for the entity (Node content type, for example) with a text field, text area
or text format, choose Advanced Text from the formatters list

## Options
* Trim length:  The maximum number of characters the a field can be. Set this to 0 if you don't want to cut the text. Otherwise, input a positive integer.
* Ellipsis: If checked, a "..." will be added if a field was trimmed.
* Word Boundary: If checked, this field be trimmed only on a word boundary. This is guaranteed to be the maximum characters stated or less. If there are no word boundaries this could trim a field to nothing.
* Token Replace: Run token replace on this field.
* Filter: Filter the value of this field.
  * None: No filter.
  * Selected Text Format: Use the format that is chosen by user when he inputs the value.
  * Limit allowed HTML tags: A list of HTML tags that can be used.
  * Drupal: Filter this field by using Drupal's filters.
* Allowed HTML tags (when Filter is Limit allowed HTML tags): Specify tags which should not be stripped.
* Format (when Filter is Drupal): Drupal's filters.
* Convert line breaks into HTML: Converts line breaks into P tag and BR tag in an intelligent fashion.

## Optional

If you want to display the list of available tokens, you just need to check the Manage Fields page, edit the field, and select the
"Show available tokens in field's description"