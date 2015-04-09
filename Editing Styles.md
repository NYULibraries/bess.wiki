# Editing Styles

- `div#bobcat_embed` -  the namespaced wrapper for the whole snippet
- `div#bobcat_embed_tabs_wrapper` -  the container for the tabs
- `div#bobcat_embed_tabs` -  the inside wrapper for the tabs, wraps directly
around the <ul>
- `li.bobcat_embed_tabs_selected` -  the class for a selected tab
- `div#bobcat_embed_searchbox` -  the wrapper for the whole search box
below the tabs
- `div.bobcat_embed_tab_content` -  the wrapper class for each tab's search
box
- `div#bobcat_embed_tab_content_{$ID}` -  the id for each tab's search
box; $ID is the name of the content tab, varies for all views
- `div.bobcat_embed_search_field` -  the wrapper class for the search input
field
- `input.bobcat_embed_searchbox_textfield` -  the class directly on the
search box input, can also be reached with the rule
  - div.bobcat_embed_tab_content input[type='text']
- `input.bobcat_embed_searchbox_submit` -  the class directly on the
submit button, can also be reach with the rule:
  - div.bobcat_embed_tab_content input[type='submit']
- `div.bobcat_embed_limit_to` -  the wrapper class for all the “Limit to”
options
- `div.bobcat_embed_media_types` -  the wrapper class for each media type
dropdown
- `div.bobcat_embed_search_types` -  the wrapper class for each tab's
search types dropdown
- `div.bobcat_embed_record_attributes` -  the wrapper class for each tab's
record attributes dropdown
- `div.bobcat_embed_scopes` -  the wrapper class for each tab's scopes, or "Look In," dropdown
