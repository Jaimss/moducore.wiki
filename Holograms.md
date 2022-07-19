Page Updated `v0.8.0`
## Holograms
<p align="center">
<img src="https://github.com/Jaimss/moducore/blob/master/assets/hologram-example.png?raw=true" />
</p>

For the commands below, note that all line/page numbers are 0 indexed, meaning the counting starts from 0. 

Also note, in situations where the argument is `[lines]`, you can provide multiple by using `\n`. All changes to lines are applied to the page you can see.

- `/holo create <name> [lines]`
  - Create a new hologram. This will show for all players upon creation.
- `/holo delete <name>`
  - Delete a hologram. **This is not reversible!**
- `/holo addline <name> <line>`
  - Add a line to an existing hologram. It will add to the page you currently are viewing.
- `/holo setline <name> <line number> <content>`
  - Set a specific line of an existing hologram. It will add to the page you are currently viewing.
- `/holo insertline <name> <line number> <content>`
  - Insert a line between two. It will add to the page you are currently viewing.
- `/holo deleteline <name> <line number>`
  - Delete a line from the page you are currently viewing.
- `/holo addpage <name> [lines]`
  - Add a new page to the hologram.
- `/holo setpage <name> <page number> [lines]`
  - Set an existing page to a new set of lines.
- `/holo insertpage <name> <page number> [lines]`
  - Insert a page in between two others.
- `/holo deletepage <name> <page number>`
  - Delete a page.
- `/holo nextpage <name> [target]`
  - Move to the next page for a specific person. This will hide the hologram if you execute this while the player is looking at the last page.
- `/holo previouspage <name> [target]`
  - Move to the previous page for a specific person. This will allow you to hide the hologram if you execute this while the player is looking at the last page.

### Placeholders
Placeholders will update every second.

### Formatting
All colors and formats are allowed in your hologram lines. Legacy and [MiniMessage](https://github.com/Jaimss/moducore/wiki/MiniMessage) formats will work.

### Pagination
Holograms support pages. If you have pages, a bottom line will appear with instructions on how to move left and right. A left click moves back one page, and a right click moves forward one page.
