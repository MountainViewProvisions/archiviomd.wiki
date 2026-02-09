

## 1. User Workflow: Enabling Cleanup

```
┌─────────────────────────────────────────────────────────────────┐
│                  ADMINISTRATOR WORKFLOW                         │
└─────────────────────────────────────────────────────────────────┘

    [Administrator logs in]
              │
              ▼
    [Navigate to Tools → ArchivioMD]
              │
              ▼
    [Scroll to "Tool 4: Metadata Cleanup on Uninstall"]
              │
              ▼
    ┌────────────────────────────────────┐
    │ Current Status:                    │
    │ ✓ DISABLED (metadata preserved)    │
    │                                    │
    │ ⚠️ WARNING: Audit Evidence         │
    └────────────────────────────────────┘
              │
              ▼
    [Check "Enable metadata deletion" checkbox]
              │
              ▼
    ┌────────────────────────────────────┐
    │ Confirmation section appears       │
    │                                    │
    │ Type: DELETE METADATA              │
    │ [________________]                 │
    └────────────────────────────────────┘
              │
              ▼
    [Type "DELETE METADATA" exactly]
              │
              ▼
    [Click "Save Cleanup Settings"]
              │
              ▼
    ┌────────────────────────────────────┐
    │ ⚠️ FINAL WARNING Dialog:           │
    │                                    │
    │ You are about to enable metadata   │
    │ deletion on plugin uninstall.      │
    │                                    │
    │ This is IRREVERSIBLE.              │
    │                                    │
    │ Are you absolutely certain?        │
    │                                    │
    │    [Cancel]  [OK]                  │
    └────────────────────────────────────┘
              │
              ▼ (User clicks OK)
    [AJAX request to server]
              │
              ▼
    ┌────────────────────────────────────┐
    │ SERVER VALIDATION:                 │
    │ ✓ Verify nonce                     │
    │ ✓ Check admin capability           │
    │ ✓ Sanitize input                   │
    │ ✓ Save option to database          │
    │ ✓ Log change to error_log          │
    └────────────────────────────────────┘
              │
              ▼
    [Success response sent]
              │
              ▼
    ┌────────────────────────────────────┐
    │ ✓ Settings saved successfully!     │
    │                                    │
    │ Reloading page...                  │
    └────────────────────────────────────┘
              │
              ▼ (2 seconds delay)
    [Page reloads]
              │
              ▼
    ┌────────────────────────────────────┐
    │ Current Status:                    │
    │ ✗ ENABLED (metadata will delete)   │
    │                                    │
    │ [Disable Cleanup] button shown     │
    └────────────────────────────────────┘
              │
              ▼
    [Administrator can now disable anytime]

```

---

## 2. System Flow: Uninstall Process

```
┌─────────────────────────────────────────────────────────────────┐
│              PLUGIN UNINSTALL SEQUENCE                          │
└─────────────────────────────────────────────────────────────────┘

    [Administrator clicks "Delete" on plugin]
              │
              ▼
    [WordPress asks for confirmation]
              │
              ▼ (User confirms)
    [WordPress deactivates plugin]
              │
              ▼
    [WordPress checks for uninstall.php]
              │
              ▼ (File found)
    [WordPress loads uninstall.php]
              │
              ▼
    [Define WP_UNINSTALL_PLUGIN constant]
              │
              ▼
    ┌────────────────────────────────────┐
    │ function archiviomd_uninstall_cleanup() {
    └────────────────────────────────────┘
              │
              ▼
    [Get 'mdsm_uninstall_cleanup_enabled' option]
              │
              ├─────────────────────────────────┐
              │                                 │
              ▼ FALSE (default)                 ▼ TRUE (opt-in)
    ┌────────────────────────┐     ┌────────────────────────┐
    │ DEFAULT BEHAVIOR       │     │ OPT-IN BEHAVIOR        │
    │                        │     │                        │
    │ EXIT immediately       │     │ Delete metadata        │
    │ Preserve all data      │     │                        │
    │ No changes made        │     │ 1. Delete mdsm_doc_*   │
    │                        │     │ 2. Delete mdsm_* opts  │
    │ ✓ Audit trail intact   │     │ 3. Delete index page   │
    │ ✓ Metadata preserved   │     │                        │
    │ ✓ Files untouched      │     │ ✓ Files untouched      │
    └────────────────────────┘     └────────────────────────┘
              │                                 │
              └─────────────┬───────────────────┘
                            ▼
              [uninstall.php execution complete]
                            │
                            ▼
              [WordPress deletes plugin files]
                            │
                            ▼
                   ┌─────────────────┐
                   │  FINAL STATE    │
                   └─────────────────┘
                            │
    ┌───────────────────────┴────────────────────────┐
    │                                                 │
    ▼ (cleanup disabled)                            ▼ (cleanup enabled)
┌───────────────────────┐                ┌───────────────────────┐
│ Database:             │                │ Database:             │
│ ✓ All metadata exists │                │ ✗ Metadata deleted    │
│                       │                │                       │
│ File System:          │                │ File System:          │
│ ✓ Plugin files gone   │                │ ✓ Plugin files gone   │
│ ✓ Markdown files OK   │                │ ✓ Markdown files OK   │
│ ✓ HTML files OK       │                │ ✓ HTML files OK       │
│ ✓ Sitemaps OK         │                │ ✓ Sitemaps OK         │
└───────────────────────┘                └───────────────────────┘

```

---

## 3. Security Validation Flow

```
┌─────────────────────────────────────────────────────────────────┐
│             AJAX REQUEST SECURITY VALIDATION                    │
└─────────────────────────────────────────────────────────────────┘

    [User submits form]
              │
              ▼
    [JavaScript validates locally]
              │
              ├─ Checkbox checked?
              ├─ Confirmation text = "DELETE METADATA"?
              └─ User confirmed in dialog?
              │
              ▼ (All pass)
    [AJAX POST to admin-ajax.php]
              │
              ▼
    ┌────────────────────────────────────┐
    │ action: mdsm_save_uninstall_cleanup│
    │ nonce: [nonce_value]               │
    │ cleanup_enabled: 0 or 1            │
    └────────────────────────────────────┘
              │
              ▼
    [WordPress routes to AJAX handler]
              │
              ▼
    ┌────────────────────────────────────┐
    │ SECURITY CHECK #1: Nonce           │
    │                                    │
    │ check_ajax_referer(               │
    │   'mdsm_uninstall_cleanup_settings',│
    │   'nonce'                          │
    │ );                                 │
    └────────────────────────────────────┘
              │
              ├─ Valid ──────────────┐
              │                      │
              ▼ Invalid              ▼ Valid
    [DIE with 403]         ┌────────────────────────┐
                          │ SECURITY CHECK #2:      │
                          │ User Capability         │
                          │                         │
                          │ if (!current_user_can(  │
                          │   'manage_options'      │
                          │ )) {                    │
                          │   wp_send_json_error(); │
                          │ }                       │
                          └────────────────────────┘
                                    │
                          ├─ No capability ─────┐
                          │                     │
                          ▼                     ▼ Has capability
              [Return error JSON]    ┌────────────────────┐
                                    │ INPUT SANITIZATION │
                                    │                     │
                                    │ $cleanup_enabled =  │
                                    │   isset() &&        │
                                    │   === '1'           │
                                    │ (Boolean check)     │
                                    └────────────────────┘
                                                │
                                                ▼
                                    [Update database option]
                                                │
                                                ▼
                                    [Log to error_log]
                                                │
                                                ▼
                                    [Return success JSON]
                                                │
                                                ▼
                                    [Client displays success message]

```

---

## 4. Data Deletion Scope

```
┌─────────────────────────────────────────────────────────────────┐
│              WHAT GETS DELETED (When Cleanup Enabled)           │
└─────────────────────────────────────────────────────────────────┘

                      DATABASE (wp_options table)
                                  │
        ┌─────────────────────────┼─────────────────────────┐
        │                         │                         │
        ▼                         ▼                         ▼
┌────────────────┐    ┌────────────────────┐    ┌────────────────┐
│ Document       │    │ Plugin Settings    │    │ UI State       │
│ Metadata       │    │                    │    │                │
│                │    │ • auto_update_     │    │ • backup_      │
│ Pattern:       │    │   sitemap          │    │   notice_      │
│ mdsm_doc_meta_*│    │ • sitemap_type     │    │   dismissed    │
│                │    │ • custom_markdown_ │    │ • permalink_   │
│ Contains:      │    │   files            │    │   notice_      │
│ • UUIDs        │    │ • public_index_    │    │   dismissed    │
│ • Checksums    │    │   enabled          │    │ • uninstall_   │
│ • Timestamps   │    │ • public_index_    │    │   cleanup_     │
│ • Changelogs   │    │   page_id          │    │   enabled      │
│                │    │ • public_documents │    │   (itself)     │
│ ~50-500 rows   │    │ • document_        │    │                │
│ depending on   │    │   descriptions     │    │ 3 options      │
│ # of docs      │    │                    │    │                │
│                │    │ 6 options          │    │                │
└────────────────┘    └────────────────────┘    └────────────────┘
        │                         │                         │
        └─────────────────────────┼─────────────────────────┘
                                  │
                                  ▼
                    WordPress Pages (if exists)
                                  │
                                  ▼
                    ┌────────────────────────┐
                    │ Public Index Page      │
                    │                        │
                    │ wp_delete_post(        │
                    │   $page_id,            │
                    │   true  /* force */    │
                    │ )                      │
                    │                        │
                    │ Bypasses trash         │
                    │ Permanent deletion     │
                    └────────────────────────┘


┌─────────────────────────────────────────────────────────────────┐
│            WHAT IS NEVER DELETED (Under Any Circumstances)      │
└─────────────────────────────────────────────────────────────────┘

                      FILE SYSTEM
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
┌────────────┐    ┌────────────────┐   ┌──────────────┐
│ Markdown   │    │ Generated      │   │ WordPress    │
│ Files      │    │ Files          │   │ Core         │
│            │    │                │   │              │
│ ✓ Never    │    │ • HTML files   │   │ • Posts      │
│   deleted  │    │ • Sitemap XML  │   │ • Pages      │
│            │    │                │   │ • Users      │
│ Location:  │    │ ✓ Never        │   │ • Options    │
│ /wp-content│    │   deleted      │   │   (non-mdsm) │
│ /uploads/  │    │                │   │              │
│ meta-docs/ │    │ Location:      │   │ ✓ Never      │
│            │    │ Same as MD     │   │   touched    │
│ These are  │    │ files          │   │              │
│ site       │    │                │   │              │
│ content,   │    │ Admin must     │   │              │
│ not plugin │    │ delete         │   │              │
│ data       │    │ manually       │   │              │
└────────────┘    └────────────────┘   └──────────────┘

```

---

## 5. State Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                   CLEANUP SETTING STATES                        │
└─────────────────────────────────────────────────────────────────┘

                    ╔═══════════════════════╗
                    ║   INITIAL STATE       ║
                    ║                       ║
                    ║ cleanup_enabled=false ║
                    ║ (No option in DB)     ║
                    ╚═══════════════════════╝
                              │
                              │ Plugin activated
                              │ (option not set)
                              ▼
                    ╔═══════════════════════╗
                    ║   DISABLED (Default)  ║◄──────────┐
                    ║                       ║           │
                    ║ Metadata preserved    ║           │
                    ║ Green checkmark shown ║           │
                    ║ No confirmation box   ║           │
                    ╚═══════════════════════╝           │
                              │                         │
                              │ User enables            │ User disables
                              │ (checked box +          │ (clicks disable
                              │  confirmation)          │  button)
                              ▼                         │
                    ╔═══════════════════════╗           │
                    ║   ENABLED (Opt-In)    ║───────────┘
                    ║                       ║
                    ║ Metadata will delete  ║
                    ║ Red warning shown     ║
                    ║ Disable button shown  ║
                    ╚═══════════════════════╝
                              │
                              │ Plugin uninstalled
                              ▼
                    ╔═══════════════════════╗
                    ║   UNINSTALLED         ║
                    ║                       ║
                    ║ All metadata deleted  ║
                    ║ Files remain          ║
                    ║ Option deleted        ║
                    ╚═══════════════════════╝

```

---

## 6. Decision Tree for Users

```
                  Should I enable metadata cleanup?
                                │
                                ▼
                    ┌───────────────────────┐
                    │ Are you uninstalling  │
                    │ the plugin soon?      │
                    └───────────────────────┘
                          │           │
                     Yes  │           │ No
                          │           │
                          ▼           ▼
                    ┌───────────┐   ┌──────────────────┐
                    │ Continue  │   │ Keep disabled    │
                    └───────────┘   │ (Nothing to do)  │
                          │         └──────────────────┘
                          ▼
                    ┌───────────────────────┐
                    │ Do you need to keep   │
                    │ metadata for:         │
                    │ • Audit trail?        │
                    │ • Compliance?         │
                    │ • Future reference?   │
                    └───────────────────────┘
                          │           │
                     Yes  │           │ No
                          │           │
                          ▼           ▼
                    ┌───────────┐   ┌──────────────────┐
                    │ Keep      │   │ Continue         │
                    │ disabled  │   └──────────────────┘
                    │           │            │
                    │ Export    │            ▼
                    │ backup    │   ┌──────────────────┐
                    │ via Tool  │   │ Have you created │
                    │ 2 first   │   │ a backup?        │
                    └───────────┘   │ (Tool 2)         │
                                   └──────────────────┘
                                         │           │
                                    Yes  │           │ No
                                         │           │
                                         ▼           ▼
                                   ┌─────────┐  ┌─────────┐
                                   │ Enable  │  │ Create  │
                                   │ cleanup │  │ backup  │
                                   └─────────┘  │ first!  │
                                                └─────────┘

```

This visual documentation provides clear flowcharts and diagrams for understanding the metadata cleanup feature implementation.