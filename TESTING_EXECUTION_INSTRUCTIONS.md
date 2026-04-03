# 🎯 Testing Execution Instructions

## 📌 Overview

I have analyzed the **Agentic AI Framework** application and generated **45 comprehensive test cases** across 8 categories. All services are running and ready for testing.

---

## ✅ Current System Status

| Component | Status | Details |
|-----------|--------|---------|
| Git Branch | ✅ Active | `feat/testing-ui-copilot` |
| Ollama LLM | ✅ Running | Port 11434 |
| Streamlit App | ✅ Running | http://localhost:8502 |
| Python Env | ✅ Active | Python 3.13.12, venv |
| Dependencies | ✅ Installed | LangChain, LangGraph, ChromaDB, Streamlit 1.56.0 |

---

## 📂 Created Documents

### 1. **TEST_CASES.md** (45 Test Cases)
Comprehensive test cases organized by category:
- File Upload & Validation (6 tests)
- Query Processing (6 tests)
- Agent Execution (6 tests)
- Prompt Matching (3 tests)
- Regex Parsing (3 tests)
- Async/Concurrency (3 tests)
- Session/Workflow (4 tests)
- UI/UX (4 tests)
- Error Handling (4 tests)

Each test case includes:
- Objective
- Preconditions
- Steps to execute
- Expected results
- Severity level (CRITICAL/HIGH/MEDIUM/LOW)

### 2. **TEST_EXECUTION_TRACK.csv**
Excel/CSV format tracking sheet with columns:
- Test Case ID
- Category
- Title
- Objective
- Status (Not Started/In Progress/Passed/Failed)
- Severity
- Result
- Notes
- Bug IDs
- Tester Name
- Test Date

### 3. **BUGS_REPORT.txt**
Template for documenting bugs found:
- Standard bug report format
- Track severity levels
- Log environment details
- Attach screenshots/logs

### 4. **TESTING_GUIDE.md**
Quick reference guide with:
- Setup verification
- Access instructions
- Test workflow
- Failure scenarios
- Log monitoring
- Quick commands

---

## 🚀 How to Execute Tests

### **Step 1: Open the Application**
```
Navigate to: http://localhost:8502
```

### **Step 2: Start with CRITICAL Priority Tests**

**CRITICAL Tests (Execute First):**
1. **QP-001** - Valid Query Submission
   - Upload test file
   - Enter query: "Analyze this file and generate test cases"
   - Verify execution plan and results appear

2. **AE-001** - Supervisor Agent Execution
   - Submit query and watch "Execution Plan" message
   - Verify correct agents are listed

3. **EH-003** - Ollama Connection Failure
   - (Optional) Stop Ollama service
   - Try submitting query
   - Verify error message is user-friendly

### **Step 3: Execute HIGH Priority Tests**

**File Upload Tests (HIGH):**
- FU-002: Invalid file type
- FU-005: Corrupted file
- FU-001: Valid PDF upload

**Query Processing (HIGH):**
- QP-002: Empty query validation
- QP-006: Query without file upload

**Agent Execution (HIGH):**
- AE-003: Test case generation
- AE-005: Memory save functionality
- AE-006: Timeout handling

### **Step 4: Execute MEDIUM & LOW Priority Tests**

Run remaining tests systematically, documenting results in CSV.

---

## 📋 Test Execution Workflow

### For Each Test:

1. **Prepare Environment**
   - Note preconditions from test case
   - Gather required files/data

2. **Execute**
   - Follow steps exactly as documented
   - Monitor Streamlit terminal for errors
   - Watch Ollama terminal for LLM inference logs

3. **Verify Results**
   - Compare actual result with expected result
   - Note any deviations

4. **Document**
   - Update TEST_EXECUTION_TRACK.csv
   - Mark status as PASSED or FAILED
   - If FAILED, create bug report in BUGS_REPORT.txt

5. **Log Bugs**
   ```
   Bug ID: AUTO-001
   Test Case: [Reference ID]
   Title: [Description]
   Severity: [Level]
   Steps to Reproduce: [Details]
   Expected vs Actual: [Details]
   ```

---

## 🐛 Bug Documentation

### Quick Bug IDs Reference
- AUTO-001 to AUTO-999 (reserved for testing bugs)

### Bug Severity Levels
- **CRITICAL**: App crashes, core functionality broken
- **HIGH**: Feature doesn't work as expected, major impact
- **MEDIUM**: Feature partially works, workaround available
- **LOW**: Minor issue, cosmetic or edge case

---

## 📊 Expected Test Results

### Target Pass Rate: 85%+

| Category | Expected Pass Rate |
|----------|-------------------|
| File Upload | 90% |
| Query Processing | 85% |
| Agent Execution | 80% |
| Prompt Matching | 85% |
| Regex Parsing | 90% |
| Async/Concurrency | 75% |
| Session/Workflow | 80% |
| UI/UX | 95% |
| Error Handling | 70% |

---

## 🔍 Test Monitoring

### Watch for These Indicators:

**In Streamlit Terminal:**
```
✅ "You can now view your Streamlit app" - App is running
⚠️ Module not found errors - Missing dependencies
❌ Exception/Traceback - Critical issue found
```

**In Ollama Terminal:**
```
✅ Token processing messages - LLM working
❌ Resource exhausted - Memory issue
```

**In Browser Console (F12):**
```
✅ No JavaScript errors
⚠️ Warnings (OK to ignore)
❌ Red errors - Frontend issue
```

---

## 💾 Files to Monitor

| File | Purpose |
|------|---------|
| TEST_CASES.md | Reference for all test cases |
| TEST_EXECUTION_TRACK.csv | Update after each test - tracks progress |
| BUGS_REPORT.txt | Document bugs found |
| TESTING_GUIDE.md | Quick reference |

---

## 📞 Troubleshooting During Testing

### If Streamlit Crashes:
```powershell
# Check error in terminal
# Stop (Ctrl+C)
# Restart:
cd C:\Users\HP\Desktop\Testing
& "venv\Scripts\python.exe" -m streamlit run main2.py --server.headless=true
```

### If Ollama Fails:
```powershell
# Check port 11434
# Restart:
ollama serve
```

### If Dependencies Missing:
```powershell
cd C:\Users\HP\Desktop\Testing
& "venv\Scripts\python.exe" -m pip install -r requirements_no_version.txt
```

---

## ✨ Special Test Focus Areas

### 1. **Regex Parsing** (RP-001, RP-002, RP-003)
Critical for test case extraction. Monitor output format carefully.

### 2. **Prompt Matching** (PM-001, PM-002, PM-003)
Verify `_tokenize_key()` correctly identifies keywords.

### 3. **Async Operations** (AC-001, AC-002, AC-003)
Ensure UI remains responsive during long-running operations.

### 4. **Agent Orchestration** (AE-001 to AE-006)
Most critical - verify supervisor correctly routes to sub-agents.

---

## 📸 Getting Screenshots for Bugs

For proper bug documentation, capture:
1. Application state before action
2. Action being taken
3. Error/unexpected result
4. Any log messages

Save as: `BUG_AUTO-###_screenshot.png`

---

## 🎯 Testing Checklist

Use this to track overall progress:

- [ ] CRITICAL tests completed (3 tests)
- [ ] HIGH priority tests completed (9 tests)
- [ ] MEDIUM priority tests completed (20 tests)
- [ ] LOW priority tests completed (13 tests)
- [ ] All bugs documented with IDs
- [ ] TEST_EXECUTION_TRACK.csv updated with results
- [ ] BUGS_REPORT.txt finalized
- [ ] Summary report created

---

## 📈 Reporting

After testing, create a summary:

```
TEST EXECUTION SUMMARY
======================
Date: [YYYY-MM-DD]
Tester: [Name]
Total Tests: 45
Passed: [#]
Failed: [#]
Pass Rate: [%]

Critical Bugs Found: [#]
High Priority Bugs: [#]
Medium Priority Bugs: [#]
Low Priority Bugs: [#]

Recommendations:
1. [Priority fix]
2. [Enhancement]
3. [Future work]
```

---

## 🔗 Quick Links

- **Streamlit App:** http://localhost:8502
- **Ollama API:** http://127.0.0.1:11434
- **Project Root:** c:\Users\HP\Desktop\Testing
- **Logs:** Check terminal windows

---

**Ready to Test!** 🚀  
Begin with TEST_CASES.md and execute tests systematically.

---

Generated: 2026-04-03  
Framework: Agentic AI (Streamlit + LangChain + LangGraph + Ollama)
