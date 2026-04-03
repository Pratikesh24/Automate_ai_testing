# 🧪 Agentic AI Framework - Test Cases

**Document:** Test Case Analysis for AgenticAIApp (main2.py)  
**Framework:** Streamlit + LangChain + LangGraph + Ollama  
**Date:** 2026-04-03  
**Version:** 1.0

---

## 📋 Test Case Summary

Total Test Cases: **45**  
Categories: 8

---

## 1. ✅ File Upload & Validation Tests

### Test Case FU-001: Valid File Upload (PDF)
**Objective:** Verify system accepts valid PDF files  
**Precondition:** Streamlit app running, file `temp_m_provision-wireless-devices 3.pdf` available  
**Steps:**
1. Navigate to file upload widget
2. Select PDF file from Testing folder
3. Click "Upload"

**Expected Result:** File accepted, filename displayed in UI  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** HIGH  

---

### Test Case FU-002: Invalid File Type Upload
**Objective:** Verify system rejects unsupported file types  
**Precondition:** Streamlit app running  
**Steps:**
1. Navigate to file upload widget
2. Attempt to upload `.exe`, `.dll`, or `.zip` file
3. Check error message

**Expected Result:** Error message: "Unsupported file format. Allowed: PCAP, TXT, PDF, CSV, JSON, LOG"  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** HIGH  

---

### Test Case FU-003: Large File Upload
**Objective:** Verify system handles large files gracefully  
**Precondition:** Create test file > 100MB  
**Steps:**
1. Upload large file
2. Monitor memory and CPU usage
3. Check processing status

**Expected Result:** File accepted, processing begins, no memory overflow  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** MEDIUM  

---

### Test Case FU-004: Empty File Upload
**Objective:** Verify system handles empty files  
**Precondition:** Create empty `.txt` file  
**Steps:**
1. Upload empty file
2. Submit query
3. Check response

**Expected Result:** Error or warning: "File is empty"  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** MEDIUM  

---

### Test Case FU-005: Corrupted File Upload
**Objective:** Verify system handles corrupted files safely  
**Precondition:** Create corrupted PDF or text file  
**Steps:**
1. Upload corrupted file
2. Submit query
3. Monitor for crashes

**Expected Result:** Graceful error handling, no app crash  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** HIGH  

---

### Test Case FU-006: Special Characters in Filename
**Objective:** Verify system handles filenames with special characters  
**Precondition:** File named `test@#$%.pdf`  
**Steps:**
1. Upload file with special characters
2. Check if processed correctly

**Expected Result:** File processed without errors  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** LOW  

---

## 2. 🔍 Query Processing Tests

### Test Case QP-001: Valid Query Submission
**Objective:** Verify system processes valid queries  
**Precondition:** File uploaded  
**Steps:**
1. Enter query: "Analyze this file and generate test cases"
2. Click "Submit Query"
3. Monitor agent execution

**Expected Result:** 
- Execution plan displayed
- Agents execute in order
- Results shown in UI

**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** CRITICAL  

---

### Test Case QP-002: Empty Query Submission
**Objective:** Verify system validates empty queries  
**Precondition:** File uploaded  
**Steps:**
1. Leave query field empty
2. Click "Submit Query"

**Expected Result:** Warning message: "Please enter a query"  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** HIGH  

---

### Test Case QP-003: Query with Special Characters
**Objective:** Verify system handles special characters in queries  
**Precondition:** File uploaded  
**Steps:**
1. Enter query: "Analyze @#$% security & vulnerabilities!"
2. Submit

**Expected Result:** Query processed, agents handle special chars  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** MEDIUM  

---

### Test Case QP-004: Very Long Query (>5000 chars)
**Objective:** Verify system handles very long queries  
**Precondition:** File uploaded  
**Steps:**
1. Enter 5000+ character query
2. Submit

**Expected Result:** Query accepted, processed without truncation  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** MEDIUM  

---

### Test Case QP-005: Query with Multiple Keywords
**Objective:** Verify prompt matching with multiple keywords  
**Precondition:** File uploaded  
**Steps:**
1. Enter query: "Log analysis and test case generation for security"
2. Submit and check matched prompts

**Expected Result:** Correct agents (Log Analyzer + Test Case Generator) selected  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** MEDIUM  

---

### Test Case QP-006: Query Without File Upload
**Objective:** Verify system requires file before processing  
**Precondition:** No file uploaded  
**Steps:**
1. Enter query
2. Click "Submit Query"

**Expected Result:** Error: "Please upload a file first"  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** HIGH  

---

## 3. 🤖 Agent Execution Tests

### Test Case AE-001: Supervisor Agent Execution
**Objective:** Verify Supervisor Agent correctly determines required agents  
**Precondition:** File uploaded, query submitted  
**Steps:**
1. Monitor "Execution Plan" message
2. Verify correct agents are listed

**Expected Result:** Execution plan shows appropriate agents  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** CRITICAL  

---

### Test Case AE-002: Log Analysis Agent
**Objective:** Verify Log Analysis Agent produces insights  
**Precondition:** Text/Log file uploaded  
**Steps:**
1. Submit query: "Analyze this log for errors"
2. Check output

**Expected Result:** Log analysis results displayed with findings  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** CRITICAL  

---

### Test Case AE-003: Test Case Generation Agent
**Objective:** Verify Test Case Agent generates valid test cases  
**Precondition:** File uploaded  
**Steps:**
1. Submit query: "Generate test cases from this data"
2. Verify regex split works: `_split_test_cases()`

**Expected Result:** Test cases parsed correctly with regex pattern  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** HIGH  

---

### Test Case AE-004: Test Script Generation Agent
**Objective:** Verify Test Script Agent creates executable scripts  
**Precondition:** File uploaded  
**Steps:**
1. Submit query: "Generate test scripts"
2. Download generated script

**Expected Result:** Valid Python/Bash script generated  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** MEDIUM  

---

### Test Case AE-005: Memory Agent - Save Finding
**Objective:** Verify Memory Agent saves findings correctly  
**Precondition:** Query processed, results available  
**Steps:**
1. Click "Save to Memory"
2. Verify ChromaDB stores embedding
3. Check memory retrieval

**Expected Result:** Finding stored in long-term memory  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** HIGH  

---

### Test Case AE-006: Agent Timeout Handling
**Objective:** Verify system handles agent execution timeouts  
**Precondition:** File uploaded, Ollama service slow/down  
**Steps:**
1. Submit query
2. Wait for timeout
3. Check error handling

**Expected Result:** Graceful timeout message, no UI freeze  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** HIGH  

---

## 4. 💾 Prompt Matching Tests

### Test Case PM-001: Simple Keyword Matching
**Objective:** Verify `_tokenize_key()` and `match_prompts_to_query()` work  
**Precondition:** Prompts loaded from YAML  
**Steps:**
1. Test query: "log_analysis"
2. Check matched prompts

**Expected Result:** Log Analysis Agent prompt selected  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** MEDIUM  

---

### Test Case PM-002: Default Prompt Selection
**Objective:** Verify default prompt is used when no keyword match  
**Precondition:** Query with no matching keywords  
**Steps:**
1. Submit generic query: "process this file"
2. Check if default prompts used

**Expected Result:** Default prompts applied for each agent  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** MEDIUM  

---

### Test Case PM-003: Case Sensitivity in Matching
**Objective:** Verify matching is case-insensitive  
**Precondition:** Prompts loaded  
**Steps:**
1. Submit query: "LOG_ANALYSIS" (uppercase)
2. Submit query: "log analysis" (lowercase)
3. Compare results

**Expected Result:** Both match same prompts (case-insensitive)  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** MEDIUM  

---

## 5. 📊 Regex Parsing Tests

### Test Case RP-001: Test Case Split with Hyphens
**Objective:** Verify `_split_test_cases()` handles "Test Case - 1" format  
**Precondition:** Agent returns text with test cases  
**Steps:**
1. Input: "Test Case - 1: Description ... Test Case - 2: Description ..."
2. Call `_split_test_cases()`
3. Verify parsing

**Expected Result:** 2 test cases extracted correctly  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** HIGH  

---

### Test Case RP-002: Test Case Split Without Hyphens
**Objective:** Verify regex handles "Test Case 1" format  
**Precondition:** Agent returns text  
**Steps:**
1. Input: "Test Case 1: Description ... Test Case 2: Description ..."
2. Call `_split_test_cases()`

**Expected Result:** 2 test cases extracted  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** HIGH  

---

### Test Case RP-003: Test Case Extraction with Multiline Content
**Objective:** Verify regex handles multiline test case descriptions  
**Precondition:** Test case text with newlines  
**Steps:**
1. Input: "Test Case 1: Description\nLine 2\nLine 3\n\nTest Case 2: ..."
2. Call `_split_test_cases()`

**Expected Result:** Full multiline content preserved per test case  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** MEDIUM  

---

## 6. 🌐 Async & Concurrency Tests

### Test Case AC-001: Async Query Processing
**Objective:** Verify `process_query()` async method works  
**Precondition:** File uploaded  
**Steps:**
1. Submit query
2. Check `asyncio.to_thread()` execution
3. Verify UI remains responsive

**Expected Result:** Query processed asynchronously, UI responsive  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** MEDIUM  

---

### Test Case AC-002: Concurrent Query Submissions
**Objective:** Verify system handles multiple concurrent queries  
**Precondition:** Multiple windows/tabs with app  
**Steps:**
1. Submit query from Tab 1
2. Submit query from Tab 2 before Tab 1 completes
3. Check results

**Expected Result:** Both queries processed correctly, no interference  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** MEDIUM  

---

### Test Case AC-003: Async Resume with Test Case
**Objective:** Verify `resume_with_test_case()` works correctly  
**Precondition:** Query paused at test case selection  
**Steps:**
1. Select test case from UI
2. Resume workflow
3. Check execution

**Expected Result:** Workflow resumes with selected test case  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** HIGH  

---

## 7. 📧 Session State & Workflow Tests

### Test Case SW-001: Session State Persistence
**Objective:** Verify session state persists across refreshes  
**Precondition:** Query in progress  
**Steps:**
1. Submit query
2. Refresh browser (F5)
3. Check if state preserved

**Expected Result:** Session state maintained, progress preserved  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** MEDIUM  

---

### Test Case SW-002: Pause and Resume Workflow
**Objective:** Verify workflow pause/resume functionality  
**Precondition:** Query executing  
**Steps:**
1. Pause workflow
2. Resume after user decision
3. Verify continuation

**Expected Result:** Workflow pauses and resumes correctly  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** HIGH  

---

### Test Case SW-003: Memory Save Decision
**Objective:** Verify `resume_with_memory_decision()` works  
**Precondition:** Results displayed  
**Steps:**
1. Select "Save to Memory" - YES
2. Verify memory saved
3. Repeat with NO

**Expected Result:** Memory saved only when YES selected  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** HIGH  

---

### Test Case SW-004: Email Notification Flow
**Objective:** Verify email decision prompt works  
**Precondition:** Results available  
**Steps:**
1. Click "Send Email Report"
2. Configure email settings
3. Send

**Expected Result:** Email sent with report, or appropriate error  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** MEDIUM  

---

## 8. 🎨 UI/UX & Styling Tests

### Test Case UI-001: Custom Styling Applied
**Objective:** Verify `_apply_custom_styling()` renders correctly  
**Precondition:** App running in browser  
**Steps:**
1. Open browser dev tools (F12)
2. Inspect Streamlit elements
3. Verify CSS styles applied

**Expected Result:** 
- Dark theme background applied
- Orange button styling visible
- Text colors correct

**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** LOW  

---

### Test Case UI-002: File Upload Widget Styling
**Objective:** Verify upload button is orange/styled  
**Precondition:** App loaded  
**Steps:**
1. Locate file upload widget
2. Verify button color is orange (#E67E22)
3. Check hover effect

**Expected Result:** Orange button, hover to lighter orange  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** LOW  

---

### Test Case UI-003: Spinner Visibility
**Objective:** Verify loading spinner is visible  
**Precondition:** Query submitted  
**Steps:**
1. Watch for spinner during processing
2. Verify orange color visible
3. Check animation smooth

**Expected Result:** Orange spinner visible, smooth animation  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** LOW  

---

### Test Case UI-004: Responsive Design on Mobile
**Objective:** Verify UI works on mobile devices  
**Precondition:** Browser on mobile/tablet  
**Steps:**
1. Open app on tablet (iPad/Android)
2. Test file upload
3. Test query submission

**Expected Result:** UI scales properly, all buttons clickable  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** MEDIUM  

---

## 9. ⚠️ Error Handling & Edge Cases

### Test Case EH-001: Agent Card Missing
**Objective:** Verify graceful handling when agent card not found  
**Precondition:** Corrupt or missing agent configuration  
**Steps:**
1. Remove `research_supervisor` from agent cards
2. Start app
3. Check error handling

**Expected Result:** Error message, app doesn't crash  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** HIGH  

---

### Test Case EH-002: Prompt Loading Error
**Objective:** Verify graceful handling when prompts not found  
**Precondition:** Missing or corrupted prompts.yml  
**Steps:**
1. Remove config/prompts.yml
2. Start app
3. Check error

**Expected Result:** Error logged, fallback behavior or clear error message  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** HIGH  

---

### Test Case EH-003: Ollama Connection Failure
**Objective:** Verify system handles Ollama not running  
**Precondition:** Ollama service stopped  
**Steps:**
1. Stop Ollama service
2. Submit query
3. Check error message

**Expected Result:** User-friendly error: "LLM service unavailable"  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** CRITICAL  

---

### Test Case EH-004: Null Paused State Resume
**Objective:** Verify handling of resume without paused state  
**Precondition:** No paused state in session  
**Steps:**
1. Try to resume workflow without pause
2. Check response

**Expected Result:** Error: "Cannot resume, no paused state found"  
**Actual Result:** *(To be filled)*  
**Status:** ⬜ Not Tested  
**Severity:** MEDIUM  

---

## 📋 Test Execution Checklist

- [ ] All File Upload Tests (6 tests)
- [ ] All Query Processing Tests (6 tests)
- [ ] All Agent Execution Tests (6 tests)
- [ ] All Prompt Matching Tests (3 tests)
- [ ] All Regex Parsing Tests (3 tests)
- [ ] All Async/Concurrency Tests (3 tests)
- [ ] All Session/Workflow Tests (4 tests)
- [ ] All UI/UX Tests (4 tests)
- [ ] All Error Handling Tests (4 tests)

**Total: 45 Test Cases**

---

## 🐛 Bug Report Template

For each bug found, use this format:

```
Bug ID: AUTO-[001-999]
Test Case: [Reference Test Case ID]
Title: [Brief description]
Severity: CRITICAL | HIGH | MEDIUM | LOW
Steps to Reproduce:
1. [Step]
2. [Step]
3. [Step]

Expected Result: [What should happen]
Actual Result: [What actually happened]
Environment: Windows 11, Python 3.13.12, Streamlit 1.56.0
Screenshot: [Attach if possible]
Date: [YYYY-MM-DD]
Status: OPEN | IN_PROGRESS | CLOSED
```

---

## 📊 Test Execution Summary

| Category | Total | Passed | Failed | Not Tested |
|----------|-------|--------|--------|------------|
| File Upload | 6 | - | - | 6 |
| Query Processing | 6 | - | - | 6 |
| Agent Execution | 6 | - | - | 6 |
| Prompt Matching | 3 | - | - | 3 |
| Regex Parsing | 3 | - | - | 3 |
| Async/Concurrency | 3 | - | - | 3 |
| Session/Workflow | 4 | - | - | 4 |
| UI/UX | 4 | - | - | 4 |
| Error Handling | 4 | - | - | 4 |
| **TOTAL** | **45** | **0** | **0** | **45** |

---

**Ready for Testing!** 🎯  
Begin with CRITICAL tests first, then HIGH, then MEDIUM, then LOW.

---

Generated: 2026-04-03  
Framework: Agentic AI with Streamlit, LangChain, LangGraph, Ollama
