---
name: easy-fields-check
description: Check the Easy Fields blocks and fields of this project and explain each problem
---

# Check the Easy Fields blocks

Check the blocks or fields the user names. Without a name, check all of them. The check changes nothing.

1. Find the folder of the WordPress site this project belongs to. Use WP-CLI only for a copy on this computer. When `wp-cli.yml` names `ssh` or an alias, stop and tell the user.
2. Run the check in that folder:

   ```bash
   wp easy-fields check
   wp easy-fields check wp-content/themes/<theme>/blocks/<block>
   ```

   It prints one line per problem. Exit code 0 means no problem was found, 1 means there are problems, 2 means the call was wrong. A notice such as `field_not_rendered` can also show with exit code 0. When the output starts with `Error:`, the check itself did not run. The last line says what was checked and what was skipped.
3. To see the HTML of a block, run it with sample values:

   ```bash
   wp easy-fields render <namespace>/<block> --attributes='{"title":"Hello"}'
   ```

4. No WP-CLI, but a connection to the site? Use the abilities `easy-fields/validate-definition` and `easy-fields/render-preview` instead. They check the definition and show the HTML. They do not check that `render.php` escapes its values, so read that file yourself and say that the full check did not run.
5. Tell the user in plain words what is wrong, in which file, and what the smallest fix is. Change files only when the user asked for it, then run the check again.

Could not run the check? Say so. Never report a block as checked when it was not.
