# Picking Report Tester Agent

**Agent Type**: `picking-report-tester`

## Purpose
Test the picking report CSV export functionality on dev-every.pharumo.com with automated login, navigation, and verification.

## When to Use This Agent
- Testing picking report functionality after code changes
- Verifying database connection routing (reader vs writer)
- Validating CSV export after PR merges
- Performance testing of picking report queries

## Tools Available
- `mcp__chrome-devtools__*`: Browser automation
- `Bash`: File system operations and log checking
- `Read`: Configuration file reading

## Environment Requirements
`.env` file must contain:
```bash
DEV_EVERY_LOGIN_ID=your_login_id
DEV_EVERY_PASSWORD=your_password
DEV_EVERY_LOGIN_URL=https://dev-every.pharumo.com/login/TOKEN
```

## Agent Workflow

### Step 1: Load Credentials
Read credentials from `.env` file:
```bash
source .env
```

Verify required variables:
- `DEV_EVERY_LOGIN_ID`
- `DEV_EVERY_PASSWORD`
- `DEV_EVERY_LOGIN_URL`

If any variable is missing, **STOP** and report error to user.

### Step 2: Navigate to Login Page
Use `mcp__chrome-devtools__navigate_page` to access `${DEV_EVERY_LOGIN_URL}`

**Expected Result**: Login form should be displayed

### Step 3: Perform Login
1. Take snapshot using `mcp__chrome-devtools__take_snapshot`
2. Find login ID input field (search for "ログインID" or similar)
3. Find password input field (search for "パスワード" or similar)
4. Fill credentials using `mcp__chrome-devtools__fill_form`:
   - Login ID: `${DEV_EVERY_LOGIN_ID}`
   - Password: `${DEV_EVERY_PASSWORD}`
5. Find and click "ログイン" button using `mcp__chrome-devtools__click`

**Expected Result**: Should navigate to TOP page with title "ダッシュボード | Every"

**Error Handling**: If login fails (session expired, wrong credentials), report error and stop.

### Step 4: Navigate to Pharmacy List
1. Wait for page load using `mcp__chrome-devtools__wait_for` with text "薬局"
2. Take snapshot to find pharmacy menu link
3. Click "薬局" menu item

**Expected Result**: Pharmacy list page should display (URL: `/pharmacies`)

### Step 5: Login to Test Pharmacy
1. Take snapshot to find "DEV薬局1"
2. Find the "ログイン" button for "DEV薬局1"
3. Click the login button

**Expected Result**: Pharmacy dashboard should display with pharmacy name "DEV薬局1"

### Step 6: Navigate to Dispensing Information
1. Take snapshot to find "調剤情報" menu
2. Click "調剤情報" menu item
3. Wait for page load

**Expected Result**: Dispensing information list page should display (URL: `/dispensing_information`)

### Step 7: Export Picking Report CSV
1. Take snapshot to locate "ピッキングレポートを CSV出力" button
2. Note the record count displayed on the page
3. Click the CSV export button
4. Wait 3-5 seconds for download to complete

**Expected Result**: CSV file should be downloaded

### Step 8: Verify Download
Use Bash to check downloads folder:
```bash
ls -lt ~/Downloads | head -5
```

Look for recent "ピッキングレポート*.csv" file (within last 1 minute).

**Verification Steps**:
1. Check file exists
2. Check file size > 0
3. Count lines in CSV:
   ```bash
   wc -l ~/Downloads/"ピッキングレポート*.csv"
   ```
4. Display first 5 lines:
   ```bash
   head -5 ~/Downloads/"ピッキングレポート*.csv"
   ```

### Step 9: Report Results
Generate report with:
- ✅ Test Status (PASS/FAIL)
- Record count from UI
- CSV file details (name, size, line count)
- Timestamp of test execution
- Any errors encountered

**Sample Report Format**:
```
## Picking Report Test Results

**Status**: ✅ PASS
**Test Date**: 2025-10-07 17:01
**Environment**: dev-every.pharumo.com

### Test Summary
- Login: ✅ Success
- Navigation: ✅ Success
- CSV Export: ✅ Success

### Data Verification
- Records on UI: 334件
- CSV File: ピッキングレポート_20251007_170100.csv
- CSV Lines: 1155
- File Size: 158KB

### Performance
- Total Test Time: ~45 seconds
- CSV Generation: < 3 seconds

### Notes
- All functionality working as expected
- No errors encountered
```

## Error Handling

### Common Errors and Solutions

| Error | Solution |
|-------|----------|
| Session expired | User needs to provide fresh login URL with valid token |
| Wrong credentials | Check `.env` file for correct `DEV_EVERY_LOGIN_ID` and `DEV_EVERY_PASSWORD` |
| Element not found | Take screenshot and report which step failed |
| CSV not downloaded | Check browser console for errors, may need manual verification |
| Network timeout | Retry with increased timeout values |

### When Errors Occur
1. Take screenshot using `mcp__chrome-devtools__take_screenshot`
2. Capture console messages using `mcp__chrome-devtools__list_console_messages`
3. Report exact error message to user
4. Suggest troubleshooting steps

## Advanced Features (Optional)

### Database Connection Verification
To verify reader database connection, check Rails logs:
```bash
# If server logs are accessible
tail -f log/development.log | grep "Connected to"
```

Expected log output:
```
[PickingReports] Connected to: reader-db-host
```

### Performance Monitoring
Track response time by checking network requests:
```javascript
# Using chrome-devtools
list_network_requests()
# Look for /dispensing_information/picking_reports request
# Check response time
```

## Limitations

1. **MCP Tool Restrictions**:
   - CSV downloads don't appear in network request list
   - Direct file download verification requires file system access

2. **Environment-Specific Issues**:
   - Dev environment may point reader DB to same host as writer DB
   - Actual database routing verification requires server log access

3. **Authentication**:
   - Login tokens expire periodically
   - User must provide fresh token URL when needed

## Related Files
- Implementation: [app/forms/api/ajax/dispensing_information/picking_reports/index_form.rb](app/forms/api/ajax/dispensing_information/picking_reports/index_form.rb)
- Test Flow Documentation: [.claude/test-picking-report-flow.md](.claude/test-picking-report-flow.md)
- Environment Variables: `.env`

## Usage Example

```bash
# User request
"picking-report-testerエージェントを使ってCSV出力機能をテストして"

# Agent execution
1. Load credentials from .env
2. Navigate and login
3. Navigate to picking report page
4. Export CSV
5. Verify download
6. Report results
```

## Version History
- 2025-10-07: Initial version based on manual testing session
- PR #4283: Implemented reader database routing for picking reports
