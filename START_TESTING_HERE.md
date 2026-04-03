# 🚀 Quick Start Testing Guide

## START TESTING IN 5 MINUTES

---

## ✅ Step 1: Open the Application

**In your browser, go to:**
```
http://localhost:8502
```

**What you should see:**
- Dark blue/gray themed UI
- File upload section at top
- Query input field
- Results display area below

---

## ✅ Step 2: Execute Your First Test

### TEST FU-001: Valid File Upload (HIGH PRIORITY)

**Action:**
1. Look for **File Upload** widget
2. Click **"Browse Files"** button (orange colored)
3. Navigate to: `C:\Users\HP\Desktop\Testing\`
4. Select file: **`temp_m_provision-wireless-devices 3.pdf`**
5. Click **Upload**

**Expected Result:**
- ✅ File name appears in the UI
- ✅ No error message
- ✅ File ready for processing

**If successful:** Continue to Step 3  
**If failed:** Create bug report (see Step 5)

---

## ✅ Step 3: Execute Your First Query Test

### TEST QP-001: Valid Query Submission (CRITICAL PRIORITY)

**Action:**
1. In the **Query Input** field, enter:
   ```
   Analyze this file and generate test cases
   ```
2. Click **Submit Query** button
3. Watch for processing...

**Expected Results:**
- ✅ "Analyzing request..." message appears
- ✅ "Execution Plan: Running agents → [list of agents]" shown
- ✅ Processing spinner visible
- ✅ After ~10-30 seconds, results appear with agent findings

**What to look for in results:**
- Log analysis findings
- Generated test cases
- Script suggestions

---

## ✅ Step 4: Track Your First Test Results

### Open TEST_EXECUTION_TRACK.csv and Record:

**Finding the spreadsheet file:**
- Location: `C:\Users\HP\Desktop\Testing\TEST_EXECUTION_TRACK.csv`
- Open with: Excel or any text editor

**Update these rows:**

```
Line for FU-001 (Valid File Upload):
Status: PASSED            (if file uploaded successfully)
Result: File accepted     (what happened)
Tested By: [Your Name]    (your name)
Test Date: 2026-04-03     (today's date)
```

```
Line for QP-001 (Valid Query Submission):
Status: PASSED            (if query executed and results appeared)
Result: Execution plan created, agents ran
Tested By: [Your Name]
Test Date: 2026-04-03
```

---

## ✅ Step 5: If Test FAILS - Create Bug Report

**Open:** `C:\Users\HP\Desktop\Testing\BUGS_REPORT.txt`

**Add this entry:**

```
Bug ID: AUTO-001
Test Case Reference: FU-001 (or whichever test failed)
Title: [Brief description of problem]
Severity: HIGH (or CRITICAL/MEDIUM/LOW)
Date Reported: 2026-04-03
Status: OPEN
Reporter: [Your Name]

[Describe what went wrong]

Steps to Reproduce:
1. [Exact step 1]
2. [Exact step 2]
3. [Exact step 3]

Expected Result:
[What should have happened]

Actual Result:
[What actually happened]

Environment:
- OS: Windows 11
- Python: 3.13.12
- Streamlit: 1.56.0

Additional Notes:
[Any helpful info about the error]

---
```

---

## 📋 Continue Testing - Next Tests to Execute

### After your first 2 tests pass, execute these CRITICAL tests:

#### **TEST AE-001: Supervisor Agent Execution** (5 min)
**Action:**
1. Submit same file and query from above
2. Watch for "Execution Plan" message in results
3. Verify agents listed make sense

**What to check:**
- Are agents for log analysis listed? ✓
- Are test case agents listed? ✓
- Any agent names you don't recognize? Flag it

**Record Result:**
- Status: PASSED or FAILED
- Notes: Which agents were chosen

---

#### **TEST EH-003: Ollama Connection Failure** (Optional - 5 min)
**Action:**
1. Look at terminal running Ollama
2. Stop Ollama: Press `Ctrl+C` in Ollama terminal
3. Try submitting a query from the app
4. Try to restart Ollama: Run `ollama serve` again

**Expected Result:**
- ✅ When Ollama is down, you get user-friendly error message
- ✅ Not a cryptic Python error
- ✅ App doesn't crash

**Record Result:**
- Status: PASSED or FAILED
- Notes: What error message did you see?

---

## 🎯 NEXT 10 TESTS (High Priority)

After CRITICAL tests are done, execute these HIGH priority tests:

| # | Test ID | Test Name | Time | Instructions |
|---|---------|-----------|------|--------------|
| 1 | FU-002 | Invalid File Type | 2 min | Try uploading a .exe or .zip file, should get error |
| 2 | FU-005 | Corrupted File | 3 min | Create empty text file named test.pdf, upload it |
| 3 | QP-002 | Empty Query | 2 min | Click Submit without entering query |
| 4 | QP-006 | Query No File | 2 min | Clear file, try submitting query |
| 5 | AE-003 | Test Generation | 10 min | Submit query requesting test cases, verify output |
| 6 | AE-005 | Memory Save | 5 min | After results, look for "Save to Memory" button |
| 7 | AE-006 | Timeout Test | 5 min | Submit complex query, see if waits/times out gracefully |
| 8 | AC-003 | Async Resume | 5 min | Look for pause/resume workflow options |
| 9 | PM-001 | Keyword Match | 3 min | Submit query with specific keywords (e.g., "log_analysis") |
| 10 | EH-001 | Agent Card Missing | 5 min | Check logs for configuration errors |

---

## 📊 Testing Timeline

```
Time        Activity
0-5 min     Complete TEST FU-001 + QP-001 + track results
5-10 min    Complete TEST AE-001 + update tracking
10-15 min   Complete TEST EH-003 (optional)
15-20 min   Break (review results from first 3 tests)
20-40 min   Execute 5 HIGH priority tests from list above
40-60 min   Execute 5 more HIGH priority tests
60+ min     Continue with MEDIUM and LOW priority tests
```

---

## 💾 Files You'll Update Frequently

### 1. **TEST_EXECUTION_TRACK.csv**
- Location: `C:\Users\HP\Desktop\Testing\TEST_EXECUTION_TRACK.csv`
- Open in: Excel or Google Sheets
- Update: After each test - mark PASSED/FAILED
- Keep open while testing for quick updates

### 2. **BUGS_REPORT.txt**
- Location: `C:\Users\HP\Desktop\Testing\BUGS_REPORT.txt`
- Update: When a test fails
- Format: Use template shown above (AUTO-### format)

### 3. **Reference Documents**
- **TEST_CASES.md** - Full test descriptions ← Read before each test
- **TESTING_GUIDE.md** - Quick lookup
- **COMPLETION_SUMMARY.md** - Overall reference

---

## 🔍 Monitoring While Testing

### Keep These Open:

**Window 1: Browser**
```
http://localhost:8502
```

**Window 2: Streamlit Terminal**
```
Watch for:
- "You can now view your Streamlit app in your browser." ✓
- Any red error messages ✗
- Agent execution logs
- Processing status
```

**Window 3: Ollama Terminal**
```
Watch for:
- Llama model inference messages
- Token processing
- Any errors (resource issues, model not found, etc.)
```

**Window 4: File Explorer (Optional)**
```
C:\Users\HP\Desktop\Testing\
For quick access to update tracking files
```

---

## ⚡ Quick Commands for Testing

### If Streamlit Crashes:
```powershell
# In PowerShell terminal
cd C:\Users\HP\Desktop\Testing
& "venv\Scripts\python.exe" -m streamlit run main2.py --server.headless=true
```

### If you need to check Ollama status:
```powershell
# Test connection
curl http://127.0.0.1:11434/api/ping
# Response should be: 200 OK
```

### View active test files:
```powershell
cd C:\Users\HP\Desktop\Testing
Get-ChildItem TEST*.* | Select-Object Name, Length
```

---

## 🎯 Your Test Results Format

When you update TEST_EXECUTION_TRACK.csv, use this format:

```
Test Case ID: FU-001
Category: File Upload
Title: Valid File Upload (PDF)
Status: PASSED          ← or FAILED
Severity: HIGH
Result: File uploaded successfully
Notes: File appeared in UI immediately
Bug IDs: (leave empty if PASSED, add AUTO-### if FAILED)
Tested By: [Your Name]
Test Date: 2026-04-03
```

---

## 📞 Troubleshooting During Testing

### Issue: "No module named X"
**Solution:**
```powershell
cd C:\Users\HP\Desktop\Testing
& "venv\Scripts\python.exe" -m pip install [module_name]
# Restart Streamlit
```

### Issue: "Port 8502 already in use"
**Solution:**
```powershell
# Find what's using it
netstat -ano | Select-String "8502"
# Kill it:
taskkill /PID [PID] /F
# Restart Streamlit
```

### Issue: Streamlit not responding
**Solution:**
- Press Ctrl+C in Streamlit terminal
- Wait 3 seconds
- Run start command again
- Refresh browser (F5)

### Issue: Ollama very slow or timing out
**Solution:**
- Check CPU usage (Task Manager)
- Check RAM usage
- Reduce complex queries
- Restart Ollama service

---

## ✅ Checklist for First Test Session

- [ ] Browser open to http://localhost:8502
- [ ] Terminals visible (Streamlit + Ollama)
- [ ] TEST_EXECUTION_TRACK.csv open in editor
- [ ] BUGS_REPORT.txt open in editor
- [ ] TEST_CASES.md available for reference
- [ ] Ready to execute first test (FU-001)

---

## 🚀 BEGIN NOW!

**You are ready. Follow these steps:**

1. **Open browser:** http://localhost:8502
2. **Upload file:** temp_m_provision-wireless-devices 3.pdf
3. **Enter query:** "Analyze this file and generate test cases"
4. **Click Submit**
5. **Watch for results** (takes 10-30 seconds)
6. **Update TEST_EXECUTION_TRACK.csv** with result
7. **Continue to next test from the list**

---

**Good luck with testing!** 🎯

---

Generated: 2026-04-03  
Updated: 2026-04-03 12:40 PM
