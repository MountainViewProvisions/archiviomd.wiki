# ArchivioMD v1.1 - Quick Start Guide

## 🚀 Installation

### For New Users
1. Upload `meta-documentation-seo-manager` folder to `/wp-content/plugins/`
2. Activate plugin in WordPress admin
3. **CRITICAL:** Go to Settings → Permalinks → Click "Save Changes"
4. Access plugin at "Meta Docs & SEO" in admin menu

### For Existing v1.0 Users
1. Deactivate v1.0
2. Delete old plugin files
3. Upload new v1.1 files
4. Activate plugin
5. **CRITICAL:** Go to Settings → Permalinks → Click "Save Changes"
6. All existing .md files remain intact!

## ⚡ Quick Usage

### Creating Documentation with HTML
1. Go to **Meta Docs & SEO** in WordPress admin
2. Click **Edit** on any .md file (or create new content)
3. Write your Markdown content
4. Click **Save File**
5. ✨ **Magic happens:**
   - .md file is saved
   - .html file is automatically generated
   - Both links appear in the interface

### Getting Links
You'll now see two sets of buttons:

**For the Markdown file:**
- 🔗 **View MD** - Opens raw Markdown in browser
- 📋 **Copy MD Link** - Copies link like: `https://yoursite.com/readme.md`

**For the HTML file:**
- 🌐 **View HTML** - Opens beautifully rendered version
- 📋 **Copy HTML Link** - Copies link like: `https://yoursite.com/readme.html`

### When to Use Each Format

#### Use **Markdown (.md)** for:
- Developers who want to see the source
- Version control / Git repositories
- Text editors and IDE integration
- API documentation tools
- Technical audiences

#### Use **HTML (.html)** for:
- Non-technical users
- Sharing via email/Slack
- Public-facing documentation
- SEO-friendly pages
- Print-friendly versions

## 📝 Markdown Syntax Supported

```markdown
# Heading 1
## Heading 2
### Heading 3

**Bold text** or __Bold text__
*Italic text* or _Italic text_

[Link text](https://example.com)
![Image alt](https://example.com/image.jpg)

- Bullet point 1
- Bullet point 2

1. Numbered item 1
2. Numbered item 2

`inline code`

```
code block
with syntax highlighting
```

> Blockquote text

---
Horizontal rule
```

## 🎨 What the HTML Looks Like

The generated HTML includes:
- **Beautiful gradient header** (purple to pink)
- **Site branding** with your WordPress site name
- **Clean white content area** with excellent typography
- **Dark code blocks** for syntax highlighting
- **Responsive design** that works on all devices
- **Professional footer** with plugin attribution

## 🔄 Updating Documentation

### Simple Update
1. Edit the .md file
2. Click Save
3. HTML automatically regenerates
4. Both formats stay in sync ✅

### If HTML Gets Out of Sync
1. Click **Generate HTML** button
2. Or just save the .md file again
3. HTML refreshes immediately

## 🗑️ Deleting Files

### When Deleting a .md File:
The plugin asks:
```
"Do you want to delete the associated HTML file?"
```

**Choose "Yes"** if:
- You're removing this documentation entirely
- You want a clean slate

**Choose "No"** if:
- You want to keep the HTML as an archive
- The HTML might be linked elsewhere
- You're unsure (you can delete it later)

## 🛠️ Manual HTML Generation

For existing .md files that don't have HTML versions:

1. Find the file in the admin interface
2. Look for **Generate HTML** button (pink/purple)
3. Click it
4. Wait for success message
5. HTML links now appear

## 📍 Where Are Files Stored?

The plugin tries these locations in order:

**For Meta Documentation (.md and .html):**
1. `/.well-known/meta-docs/` (preferred, follows standards)
2. `/` (site root, works everywhere)
3. `/wp-content/uploads/meta-docs/` (fallback, always works)

**Both formats are stored in the same location:**
- If `readme.md` is in `/.well-known/meta-docs/`
- Then `readme.html` is also in `/.well-known/meta-docs/`

## 🌐 URL Structure

Your files are accessible at clean URLs:

- **Markdown:** `https://yoursite.com/filename.md`
- **HTML:** `https://yoursite.com/filename.html`

Both work via WordPress rewrite rules - no `.htaccess` hacks needed!

## ⚠️ Important Notes

### Permalinks Are Critical!
After installing or updating, **always**:
1. Go to Settings → Permalinks
2. Click "Save Changes"
3. This registers the rewrite rules for .html files

### File Permissions
The plugin needs write access to create HTML files:
- Check your meta-docs directory permissions
- Usually `755` for directories, `644` for files
- Contact your host if you have permission issues

### HTML Auto-Generation
HTML is generated:
- ✅ Automatically when you save .md files
- ✅ Manually when you click "Generate HTML"
- ❌ NOT on every page load (would be slow)
- ❌ NOT when viewing .md files

## 💡 Pro Tips

### Tip 1: Share Wisely
- Share **MD links** with technical team members
- Share **HTML links** with clients/stakeholders
- Both point to the same content, different formats

### Tip 2: Use Both Formats
- Keep .md for version control
- Use .html for public access
- Best of both worlds!

### Tip 3: Batch Generate HTML
Want HTML for all existing .md files?
1. Open each .md file
2. Click "Save File" (don't change anything)
3. HTML auto-generates
4. Or click "Generate HTML" button

### Tip 4: Preview Before Sharing
- Click "View HTML" to see the rendered version
- Make sure it looks good
- Then share the link with confidence

### Tip 5: Keep It Simple
- Write in Markdown (it's easier)
- Let the plugin handle HTML
- Don't worry about HTML styling
- Focus on content!

## 🆘 Common Issues

### Issue: HTML button not showing
**Solution:** Save the .md file, or click "Generate HTML"

### Issue: 404 on .html file
**Solution:** Settings → Permalinks → Save Changes

### Issue: HTML looks wrong
**Solution:** Regenerate by saving .md file again

### Issue: Can't generate HTML
**Solution:** Check file permissions on meta-docs directory

## 📚 Further Reading

- **README.md** - Complete feature documentation
- **UPGRADE.md** - Detailed upgrade instructions
- **CHANGELOG.md** - Version history and changes

## 🎯 Next Steps

1. ✅ Install the plugin
2. ✅ Flush permalinks
3. ✅ Edit a .md file
4. ✅ Save it and see HTML appear
5. ✅ Share both formats as needed
6. ✅ Enjoy beautiful documentation!

---

**Need Help?**
- 📧 Email: info@mountainviewprovisions.com
- 🌐 Website: https://mountainviewprovisions.com/ArchivioMD

**Made with ❤️ by Mountain View Provisions LLC**