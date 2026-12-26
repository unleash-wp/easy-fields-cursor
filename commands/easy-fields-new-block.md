---
name: easy-fields-new-block
description: Build one new WordPress block with Easy Fields in the theme or plugin of this project
---

# Build a new block with Easy Fields

The user describes a section, for example "team section with photo, name, role and a link".

1. Read the skill `easy-fields-blocks` and its page `references/conventions.md`. For anything visible read `references/design.md` of the skill `easy-fields-website` too.
2. Look at the blocks the project already has. Follow their names, folders and styles.
3. If the description leaves open what editors should change, ask once, with all questions in one message.
4. Say in a few lines which fields the block gets and which files you create. Overwrite no file that exists without a yes.
5. Write `block.php`, `render.php` and `style.css` in a new folder of `blocks/`, unless the project registers its blocks another way.
6. Run the check that the command `easy-fields-check` describes and fix what it finds.
7. Tell the user the name of the block, where to find it in the editor, and what you could not check.

Work on a local or staging copy. Put nothing on a live site without a yes for this change.
