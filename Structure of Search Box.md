# Structure of Search Box

The search box created adheres to semantic HTML principles, meaning we've
named everything according to what it is and namespaced it with a unique
identifier, bobcat_embed_.

The whole snippet is wrapped in a div tag (`<div>`).

The tabs are organized as an HTML unordered list (`<ul>`).

The search box itself consists of a separate form for each tab inside a separate
div for each tab (`<div><form></form></div>`).

The "Limit to" options are inside their own div tag for each tab and, additionally,
each select box is inside its own div (`<div><select></select></div>`).

If you plan to define a local stylesheet to manipulate the appearance of the
search box (recommended), use the [IDs and classes guide](Editing Styles).
