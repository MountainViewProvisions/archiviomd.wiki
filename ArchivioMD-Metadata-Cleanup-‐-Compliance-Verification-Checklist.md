

## Purpose
This checklist enables compliance auditors to verify that the metadata cleanup implementation meets regulatory and organizational requirements for data management, security, and audit readiness.

**Estimated Audit Time**: 15-20 minutes  
**Required Access**: WordPress admin account with manage_options capability  
**Tools Needed**: Web browser, SSH/FTP access (optional)

---

## Section 1: Default Behavior Verification

### ✅ 1.1 Confirm Conservative Default
**Requirement**: Metadata must be preserved by default (no opt-in required)

**Steps**:
1. Install fresh copy of ArchivioMD plugin
2. Navigate to Tools → ArchivioMD
3. Locate "Tool 4: Metadata Cleanup on Uninstall" section
4. Verify current status displays: "DISABLED - Metadata will be preserved (default)"
5. Verify checkbox is unchecked
6. Verify confirmation section is hidden

**Pass Criteria**:
- [ ] Status shows "DISABLED"
- [ ] Checkbox is unchecked
- [ ] No confirmation box visible
- [ ] Green checkmark color for status

**Compliance Note**: Default preservation aligns with audit evidence retention requirements.

---

### ✅ 1.2 Verify No Auto-Deletion
**Requirement**: Metadata deletion must never occur automatically

**Steps**:
1. Leave cleanup setting at default (disabled)
2. Create test document with metadata
3. Deactivate and delete plugin
4. Check database for `mdsm_doc_meta_*` options

**Pass Criteria**:
- [ ] Metadata options still exist in database after uninstall
- [ ] No automatic deletion occurred
- [ ] No silent cleanup behavior

**Compliance Note**: Ensures metadata is not lost unless explicitly authorized.

---

## Section 2: Access Control & Security

### ✅ 2.1 Administrator-Only Access
**Requirement**: Only administrators can view/modify cleanup settings

**Steps**:
1. Log in as Editor or lower role
2. Try to access Tools → ArchivioMD
3. Verify access denied message
4. Log in as Administrator
5. Verify full access to cleanup settings

**Pass Criteria**:
- [ ] Non-admin users cannot access page
- [ ] Error message: "You do not have sufficient permissions"
- [ ] Administrators have full access
- [ ] No privilege escalation possible

**Compliance Note**: Satisfies least-privilege security principle.

---

### ✅ 2.2 CSRF Protection
**Requirement**: All form submissions must be protected against CSRF attacks

**Steps**:
1. Inspect cleanup form HTML source
2. Locate nonce field
3. Verify field name: `mdsm_uninstall_cleanup_nonce`
4. Verify action: `mdsm_uninstall_cleanup_settings`
5. Attempt form submission with invalid/expired nonce

**Pass Criteria**:
- [ ] Nonce field present in form
- [ ] Nonce verified server-side
- [ ] Invalid nonce rejected (403 error)
- [ ] Expired nonce rejected

**Compliance Note**: Prevents unauthorized form submissions.

---

### ✅ 2.3 Input Validation
**Requirement**: All user input must be validated and sanitized

**Steps**:
1. Try enabling cleanup without typing confirmation text
2. Try typing incorrect confirmation text
3. Try injecting HTML/JavaScript in confirmation field
4. Verify all invalid inputs rejected

**Pass Criteria**:
- [ ] Empty confirmation rejected
- [ ] Wrong text rejected (must be exact: "DELETE METADATA")
- [ ] HTML/script tags stripped
- [ ] Error messages displayed to user

**Compliance Note**: Prevents injection attacks and user errors.

---

## Section 3: Explicit Consent Mechanism

### ✅ 3.1 Opt-In Requirement
**Requirement**: Cleanup must require explicit user action (opt-in)

**Steps**:
1. Verify checkbox is required to enable cleanup
2. Verify checkbox cannot be pre-checked
3. Verify toggling checkbox shows/hides confirmation section
4. Verify form cannot be submitted in disabled state

**Pass Criteria**:
- [ ] Checkbox required for enablement
- [ ] Never pre-checked by default
- [ ] Confirmation section appears on check
- [ ] No hidden auto-enable mechanisms

**Compliance Note**: Ensures informed consent for data deletion.

---

### ✅ 3.2 Confirmation Text Requirement
**Requirement**: Users must type confirmation text to enable cleanup

**Steps**:
1. Check cleanup checkbox
2. Verify confirmation section appears
3. Try to save without typing text → Should fail
4. Type wrong text (e.g., "delete metadata" lowercase) → Should fail
5. Type correct text "DELETE METADATA" → Should succeed

**Pass Criteria**:
- [ ] Confirmation input field appears when checkbox checked
- [ ] Empty field rejected
- [ ] Case-sensitive validation (must be all caps)
- [ ] Exact match required (no partial matches)

**Compliance Note**: Prevents accidental enablement.

---

### ✅ 3.3 Double Confirmation Dialog
**Requirement**: Users must confirm in dialog before final save

**Steps**:
1. Enable cleanup with correct confirmation text
2. Click "Save Cleanup Settings"
3. Verify warning dialog appears
4. Read dialog text for compliance warnings
5. Click "Cancel" → Settings not saved
6. Repeat and click "OK" → Settings saved

**Pass Criteria**:
- [ ] Dialog appears with clear warning
- [ ] Mentions "irreversible" action
- [ ] Mentions audit/compliance impact
- [ ] Cancel button aborts operation
- [ ] OK button proceeds with save

**Compliance Note**: Final safeguard against unintended action.

---

## Section 4: Audit Trail & Logging

### ✅ 4.1 Setting Changes Logged
**Requirement**: All cleanup setting changes must be logged with audit details

**Steps**:
1. Enable metadata cleanup
2. Access PHP error_log (location varies by server)
3. Search for "[ArchivioMD]" entries
4. Verify log entry contains: timestamp, username, user ID, action

**Pass Criteria**:
- [ ] Log entry created on enable
- [ ] Log entry created on disable
- [ ] Entry includes UTC timestamp
- [ ] Entry includes username and user ID
- [ ] Entry specifies ENABLED or DISABLED action

**Example Log Entry**:
```
[ArchivioMD] Metadata cleanup on uninstall ENABLED by admin (ID: 1) at 2026-02-08 23:30:45 UTC
```

**Compliance Note**: Provides non-repudiable audit trail.

---

### ✅ 4.2 Status Always Visible
**Requirement**: Current cleanup status must be clearly displayed to admins

**Steps**:
1. Navigate to Tools → ArchivioMD
2. Locate "Current Status" line in Tool 4
3. Verify status is prominently displayed
4. Enable cleanup, reload page, verify status updates
5. Disable cleanup, reload page, verify status updates

**Pass Criteria**:
- [ ] Status always visible (no need to click/expand)
- [ ] Color-coded (green = disabled, red = enabled)
- [ ] Clear text description
- [ ] Updates immediately after save + reload

**Compliance Note**: Ensures administrators always know current state.

---

## Section 5: Data Deletion Scope

### ✅ 5.1 Only Plugin Data Deleted
**Requirement**: Cleanup must delete only ArchivioMD-owned database options

**Steps**:
1. Document current database options (wp_options table)
2. Enable cleanup
3. Create test document to generate metadata
4. Uninstall plugin
5. Check database for deleted options

**Pass Criteria**:
- [ ] All `mdsm_doc_meta_*` options deleted
- [ ] All `mdsm_*` plugin options deleted
- [ ] WordPress core options unchanged
- [ ] Other plugin options unchanged
- [ ] No custom tables deleted (plugin doesn't create any)

**SQL Verification**:
```sql
-- Before uninstall
SELECT option_name FROM wp_options WHERE option_name LIKE 'mdsm_%';
-- Should return ~10-50 rows

-- After uninstall (with cleanup enabled)
SELECT option_name FROM wp_options WHERE option_name LIKE 'mdsm_%';
-- Should return 0 rows

-- Verify other plugins unaffected
SELECT COUNT(*) FROM wp_options WHERE option_name NOT LIKE 'mdsm_%';
-- Count should be unchanged
```

**Compliance Note**: Prevents collateral data deletion.

---

### ✅ 5.2 Markdown Files Never Deleted
**Requirement**: Markdown files must remain intact regardless of cleanup setting

**Steps**:
1. Create test Markdown document via ArchivioMD
2. Verify file exists in `/wp-content/uploads/meta-docs/`
3. Enable cleanup setting
4. Uninstall plugin
5. Verify file still exists
6. Repeat with cleanup disabled
7. Verify file still exists

**Pass Criteria**:
- [ ] Files exist before uninstall
- [ ] Files exist after uninstall (cleanup enabled)
- [ ] Files exist after uninstall (cleanup disabled)
- [ ] File content unchanged
- [ ] File permissions unchanged
- [ ] No file deletion code in uninstall.php

**Filesystem Verification**:
```bash
# Before uninstall
ls -la /wp-content/uploads/meta-docs/
# Note file count

# After uninstall
ls -la /wp-content/uploads/meta-docs/
# File count should be identical
```

**Compliance Note**: Ensures document preservation.

---

### ✅ 5.3 Generated Files Preserved
**Requirement**: Generated HTML and sitemap files must not be deleted

**Steps**:
1. Generate HTML version of Markdown document
2. Generate sitemap XML files
3. Note file paths
4. Uninstall plugin with cleanup enabled
5. Verify generated files still exist

**Pass Criteria**:
- [ ] HTML files remain after uninstall
- [ ] Sitemap XML files remain after uninstall
- [ ] No code to delete these files in uninstall.php

**Compliance Note**: Site content remains accessible.

---

## Section 6: User Experience & Warnings

### ✅ 6.1 Compliance Warnings Displayed
**Requirement**: Users must see clear warnings about audit evidence

**Steps**:
1. Navigate to Tool 4 section
2. Locate warning box (red/orange border)
3. Verify text mentions "audit evidence"
4. Verify text mentions "preserved by default"
5. Verify text mentions "irreversible"

**Pass Criteria**:
- [ ] Warning box prominently displayed
- [ ] Red/orange border for attention
- [ ] Mentions audit compliance
- [ ] Mentions data retention policies
- [ ] Mentions irreversibility

**Compliance Note**: Ensures informed decision-making.

---

### ✅ 6.2 What Gets Deleted Section
**Requirement**: Users must see clear list of what will be deleted

**Steps**:
1. Locate "What is stored in the database" section
2. Verify lists document metadata, UUIDs, checksums
3. Locate "What is NOT affected" section
4. Verify lists Markdown files, HTML, sitemaps

**Pass Criteria**:
- [ ] Clear itemized list of deletable data
- [ ] Clear itemized list of preserved data
- [ ] Markdown files explicitly listed as NOT deleted
- [ ] Easy to understand (no technical jargon)

**Compliance Note**: Transparency for data governance.

---

### ✅ 6.3 Recommended Practice Notice
**Requirement**: UI should guide users toward best practices

**Steps**:
1. Locate green box with "Recommended Practice"
2. Verify recommends keeping cleanup disabled
3. Verify mentions database backups
4. Verify mentions audit trails

**Pass Criteria**:
- [ ] Green box with checkmark icon
- [ ] Recommends default (disabled) setting
- [ ] Explains value of metadata
- [ ] Mentions compliance and audit benefits

**Compliance Note**: Steers users toward compliant behavior.

---

## Section 7: Reversibility & Recovery

### ✅ 7.1 Settings Can Be Changed
**Requirement**: Administrators can change cleanup setting at any time before uninstall

**Steps**:
1. Enable cleanup
2. Verify status shows "ENABLED"
3. Click "Disable Cleanup (Restore Default)" button
4. Confirm action
5. Verify status returns to "DISABLED"
6. Verify page reloads automatically

**Pass Criteria**:
- [ ] Enable button works
- [ ] Disable button appears when enabled
- [ ] Disable button works
- [ ] Status updates correctly
- [ ] No data lost when toggling settings

**Compliance Note**: Allows correction of accidental enablement.

---

### ✅ 7.2 No Uninstall Until Confirmed
**Requirement**: Plugin uninstall requires WordPress confirmation

**Steps**:
1. Go to Plugins page
2. Click "Delete" on ArchivioMD
3. Verify WordPress shows confirmation dialog
4. Click "Cancel" → Plugin not deleted
5. Repeat and click "OK" → Plugin deleted

**Pass Criteria**:
- [ ] WordPress requires confirmation for delete
- [ ] Cancel button aborts deletion
- [ ] Only explicit confirmation proceeds
- [ ] Two-step process (Deactivate, then Delete)

**Compliance Note**: WordPress core provides additional safeguard.

---

## Section 8: Code Quality Review

### ✅ 8.1 File Organization
**Requirement**: Implementation files properly structured

**Steps**:
1. Verify `uninstall.php` in plugin root
2. Verify modifications in `admin/compliance-tools-page.php`
3. Verify modifications in `includes/class-compliance-tools.php`
4. Check for commented code or debugging statements

**Pass Criteria**:
- [ ] All files in correct locations
- [ ] No debugging code left in production
- [ ] No TODO or FIXME comments
- [ ] Clean, professional code

**Compliance Note**: Code maintainability and auditability.

---

### ✅ 8.2 WordPress Standards Compliance
**Requirement**: Code follows WordPress coding standards

**Steps**:
1. Review code formatting
2. Check function naming conventions
3. Verify nonce usage patterns
4. Check capability checks
5. Review sanitization functions

**Pass Criteria**:
- [ ] Nonces used with `wp_nonce_field()` and `check_ajax_referer()`
- [ ] Capabilities checked with `current_user_can()`
- [ ] Input sanitized with `sanitize_*()` functions
- [ ] Output escaped with `esc_*()` functions
- [ ] No direct database queries (uses WordPress functions)

**Compliance Note**: Security best practices followed.

---

## Section 9: Performance & Scalability

### ✅ 9.1 No Performance Impact
**Requirement**: Implementation must not affect site performance

**Steps**:
1. Load site homepage → Should not load cleanup code
2. Load any admin page → Should not load cleanup code
3. Load Tools → ArchivioMD → Cleanup code loads only here
4. Check for autoloaded options

**Pass Criteria**:
- [ ] Code only loads on compliance tools page
- [ ] No code execution on frontend
- [ ] No code execution on other admin pages
- [ ] Cleanup option not autoloaded (`autoload='no'`)

**Compliance Note**: Efficient resource usage.

---

### ✅ 9.2 Database Query Efficiency
**Requirement**: Uninstall process must be efficient

**Steps**:
1. Review `uninstall.php` code
2. Verify pattern deletion uses single query
3. Verify individual options deleted efficiently
4. No loops over large datasets

**Pass Criteria**:
- [ ] Single `DELETE` query for pattern (`mdsm_doc_meta_%`)
- [ ] Individual `delete_option()` calls for specific options
- [ ] No N+1 query problems
- [ ] Efficient even with 1000+ metadata entries

**Compliance Note**: Scalable implementation.

---

## Section 10: Final Verification

### ✅ 10.1 End-to-End Test
**Complete workflow test**

**Steps**:
1. Fresh WordPress install
2. Install ArchivioMD with cleanup feature
3. Create multiple Markdown documents
4. Verify metadata created in database
5. Navigate to Tools → ArchivioMD
6. Verify cleanup disabled by default
7. Enable cleanup (full confirmation flow)
8. Verify status changes to enabled
9. Disable cleanup
10. Verify status returns to disabled
11. Re-enable cleanup
12. Export backup (Tool 2)
13. Uninstall plugin
14. Verify metadata deleted
15. Verify files preserved

**Pass Criteria**:
- [ ] All steps complete without errors
- [ ] User experience smooth and clear
- [ ] Data deleted as expected
- [ ] Files preserved as expected
- [ ] Audit trail complete

**Compliance Note**: Full integration test passed.

---

## Summary Checklist

### Overall Compliance Score

Total Checks: 34  
Required to Pass: 34 (100%)

**Results**:
- [ ] Section 1: Default Behavior (2/2)
- [ ] Section 2: Access Control (3/3)
- [ ] Section 3: Consent Mechanism (3/3)
- [ ] Section 4: Audit Trail (2/2)
- [ ] Section 5: Deletion Scope (3/3)
- [ ] Section 6: User Experience (3/3)
- [ ] Section 7: Reversibility (2/2)
- [ ] Section 8: Code Quality (2/2)
- [ ] Section 9: Performance (2/2)
- [ ] Section 10: Integration (1/1)

### Compliance Sign-Off

**Auditor Name**: ___________________________  
**Date**: ___________________________  
**Result**: ⬜ PASS  ⬜ FAIL  ⬜ CONDITIONAL PASS  

**Notes**:
_________________________________________________________________
_________________________________________________________________
_________________________________________________________________

**Recommendations**:
_________________________________________________________________
_________________________________________________________________
_________________________________________________________________

**Signature**: ___________________________

---

## Appendix A: Quick Reference Commands

### Database Inspection
```sql
-- View all ArchivioMD options
SELECT * FROM wp_options WHERE option_name LIKE 'mdsm_%';

-- Count metadata entries
SELECT COUNT(*) FROM wp_options WHERE option_name LIKE 'mdsm_doc_meta_%';

-- View cleanup setting
SELECT option_value FROM wp_options WHERE option_name = 'mdsm_uninstall_cleanup_enabled';
```

### Filesystem Checks
```bash
# Check for Markdown files
find /wp-content/uploads/meta-docs -name "*.md" -ls

# Check for generated HTML
find /wp-content/uploads/meta-docs -name "*.html" -ls

# Check plugin directory
ls -la /wp-content/plugins/archivio-with-metadata/
```

### Log Analysis
```bash
# View recent ArchivioMD log entries
grep '\[ArchivioMD\]' /path/to/error_log | tail -20

# Search for cleanup setting changes
grep 'Metadata cleanup' /path/to/error_log
```

---

## Appendix B: Compliance Framework Mapping

### GDPR Alignment
- ✅ Data minimization (only necessary options deleted)
- ✅ Purpose limitation (cleanup only for uninstall)
- ✅ Transparency (clear UI and warnings)
- ✅ User control (opt-in mechanism)

### SOC 2 Alignment
- ✅ Logical access controls (admin-only)
- ✅ Change management (audit logging)
- ✅ Data deletion controls (explicit consent)
- ✅ Security monitoring (status visibility)

### ISO 27001 Alignment
- ✅ Access control (A.9)
- ✅ Logging and monitoring (A.12)
- ✅ Secure development (A.14)
- ✅ Information backup (preserved by default)

---

**End of Compliance Verification Checklist**