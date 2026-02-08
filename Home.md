
# ArchivioMD v1.1 - 
## What's New in Version 1.1

Version 1.1 adds **HTML rendering support** for all Markdown (.md) files while keeping the original workflow completely intact.

### Key Features Added

#### 1. **Automatic HTML Generation**
- When you save any .md file, the plugin automatically generates a corresponding .html file
- Example: Saving `readme.md` creates `readme.html` with beautiful styling
- HTML files are stored in the same location as the original .md files and special page for files w/ 
  additional shortcode support

#### 2. **Dual Link Access**
Each active .md file now shows:
- **Copy MD Link** - Get the direct link to the raw Markdown file
- **Copy HTML Link** - Get the link to the beautifully rendered HTML version
- Both links work independently and don't interfere with each other

#### 3. **Manual HTML Generation**
- If an HTML file doesn't exist, you'll see a "Generate HTML" button
- Click it to create the HTML version on demand
- Useful for regenerating HTML after template changes

#### 4. **Smart HTML Management**
- HTML files automatically update when you save the corresponding .md file
- When deleting a .md file, the plugin asks if you want to delete the associated HTML file too
- You can choose to keep the HTML file even if the .md is deleted (useful for archiving)

#### 5. **Beautiful HTML Rendering**
The HTML output includes:
- Professional gradient header with site branding
- Clean, readable typography
- Syntax-highlighted code blocks
- Responsive design for mobile devices
- Support for:
  - Headings (H1-H6)
  - Bold and italic text
  - Links and images
  - Ordered and unordered lists
  - Code blocks with language highlighting
  - Blockquotes
  - Horizontal rules

## How to Use

### Automatic Mode (Recommended)
1. Edit any .md file in the admin interface
2. Click "Save File"
3. The HTML version is automatically generated
4. Copy the HTML link using the "Copy HTML Link" button

### Manual Mode
1. For existing .md files without HTML versions
2. Click the "Generate HTML" button
3. The HTML file is created instantly
4. Links appear for both MD and HTML versions

### Viewing Files
- **Markdown**: Visit `yoursite.com/filename.md` - Shows raw Markdown
- **HTML**: Visit `yoursite.com/filename.html` - Shows rendered HTML with styling

### Managing Files
- **Updating**: Just save the .md file - HTML auto-updates
- **Deleting**: When you delete a .md file:
  - Plugin checks if an HTML version exists
  - Prompts you to choose: delete HTML or keep it
  - Your choice is remembered for that operation

## Technical Details

### File Locations
HTML files are stored in the same directory as their .md counterparts:
- If .md is in `/.well-known/meta-docs/` → HTML goes there too
- If .md is in site root → HTML goes there too
- If .md is in `/wp-content/uploads/meta-docs/` → HTML goes there too

### URL Structure
- MD File: `https://yoursite.com/readme.md`
- HTML File: `https://yoursite.com/readme.html`

Both URLs work via WordPress rewrite rules - no physical files needed in the web root.

### Supported Markdown Syntax
- **Headings**: `# H1` through `###### H6`
- **Bold**: `**text**` or `__text__`
- **Italic**: `*text*` or `_text_`
- **Links**: `[text](url)`
- **Images**: `![alt](url)`
- **Code**: `` `inline` `` or ``` code blocks ```
- **Lists**: `- item` or `1. item`
- **Quotes**: `> quote`
- **Dividers**: `---` or `***`

### Styling
The HTML renderer uses the same beautiful gradient styling as the admin interface:
- Purple gradient header
- Clean white content area
- Professional typography
- Mobile-responsive design
- Dark code blocks for syntax

## Compatibility

### Backward Compatibility
  **100% backward compatible** with ArchivioMD v1.0
- All existing .md files work exactly as before
- No changes to the original MD workflow
- Existing links to .md files remain functional
- No database changes required

### Requirements
- WordPress 6.0 or higher
- PHP 7.2 or higher
- Write permissions in .well-known/meta-docs/ or site root or wp-content/uploads/

## Installation

### New Installation
1. Upload the plugin folder to `/wp-content/plugins/`
2. Activate the plugin through WordPress admin
3. Go to Settings → Permalinks and click "Save Changes"
4. Navigate to "Meta Docs & SEO" in the admin menu

### Upgrade from v1.0
1. Deactivate the old version
2. Upload the new version
3. Activate the plugin
4. Go to Settings → Permalinks and click "Save Changes"
5. All existing .md files remain intact
6. Click "Generate HTML" on any existing .md file to create HTML versions

## FAQ

### Q: Will this break my existing .md files?
**A:** No! The original .md files and their URLs work exactly as before. HTML is an additional feature.

### Q: What happens if I delete a .md file?
**A:** The plugin asks if you want to delete the associated HTML file. You can choose to keep it or delete it.

### Q: Can I customize the HTML styling?
**A:** Currently, the styling is built into the renderer. Custom styling support is planned for future versions.

### Q: Do HTML files update when I change the .md file?
**A:** Yes! Every time you save a .md file, the HTML version is automatically regenerated.

### Q: What if the HTML file gets out of sync?
**A:** Just click "Generate HTML" button to regenerate it, or save the .md file again.

### Q: Can I have only the .md or only the .html?
**A:** Yes! You can delete either version independently. The "Copy MD Link" always points to .md and "Copy HTML Link" always points to .html.

## Support

For issues, questions, or feature requests:
- Visit: https://mountainviewprovisions.com/ArchivioMD
- Email: info@mountainviewprovisions.com

## Changelog

### Version 1.1.0
- ✨ Added automatic HTML generation from Markdown files
- ✨ Added "Copy HTML Link" button alongside "Copy MD Link"
- ✨ Added "Generate HTML" button for manual generation
- ✨ Added HTML deletion prompt when deleting MD files
- ✨ Added beautiful HTML template with responsive design
- ✨ Added support for Markdown syntax rendering
- ✨ Added automatic HTML updates when MD files are saved
- ✨ Added support for custom [yourname].md files
- ✨ Added support for listing MD and HTML on a page or via shortcode
- 🔧 Enhanced file management with dual-format support
- 🔧 Updated admin interface with HTML-specific buttons
- 🔧 Added new AJAX handlers for HTML operations
- 📝 Improved file location handling for HTML files

### Version 1.0.0
- Initial release
- Meta documentation file management
- SEO file management (robots.txt, llms.txt)
- XML sitemap generation
- Beautiful admin interface

## License

GPLv2 or later - https://www.gnu.org/licenses/gpl-2.0.html

---

**Made with ❤️ by Mountain View Provisions LLC**