# 🧪 Agentic AI Framework - Testing Guide

## ✅ Setup Status

All services have been successfully started and configured:

| Service | Status | URL/Port | Command |
|---------|--------|----------|---------|
| **Git Branch** | ✅ `feat/testing-ui-copilot` | - | Current working branch |
| **Ollama (LLM)** | ✅ Running | `127.0.0.1:11434` | `ollama serve` |
| **Streamlit App** | ✅ Running | `http://localhost:8502` | `python -m streamlit run main2.py` |
| **Python Env** | ✅ Active | `venv\Scripts\python.exe` | Python 3.13.12 |

---

## 🚀 How to Access the Application

1. **Open your browser** and navigate to:
   ```
   http://localhost:8502
   ```

2. **Streamlit UI Features:**
   - Upload files (PCAP, TXT, PDF, CSV, JSON, LOG)
   - Enter analysis queries
   - View AI agent responses
   - Save findings to long-term memory
   - Generate and execute test scripts

---

## 🧪 Testing Workflow

### **Step 1: Upload Test Files**
Available test file in the Testing folder:
- `temp_m_provision-wireless-devices 3.pdf` ✅ (Sample PDF for analysis)

**Action:** 
- Go to the Streamlit app → File Upload section
- Upload the PDF or create test files in `demo/` folder

### **Step 2: Submit Analysis Query**
**Example queries to test:**
- `"Analyze this PDF and identify potential test cases"`
- `"Generate test scripts from this network log"`
- `"Perform log analysis and create automation scripts"`

The AI agents will:
1. **Research Supervisor Agent** - Orchestrate the workflow
2. **Log Analysis Agent** - Analyze uploaded files
3. **Test Case Agent** - Generate test cases
4. **Test Script Agent** - Create executable scripts
5. **Memory Agent** - Store findings for future use

### **Step 3: Test All Failure Scenarios**

| Test Case | How to Test | Expected Behavior |
|-----------|-------------|-------------------|
| **Invalid File Upload** | Upload unsupported file type | Error message displayed |
| **Missing Query** | Submit without entering query | Warning shown |
| **Large File** | Upload very large file | Timeout/Processing status |
| **Agent Failure** | Intentionally break query format | Graceful error handling |
| **Memory Conflict** | Save duplicate memory entries | Proper deduplication |
| **Empty Response** | Query returns no results | "No results" message |
| **Session Timeout** | Idle session > timeout limit | Auto-refresh or reconnect |

---

## 📊 Backend Services

### **Ollama LLM Service**
- **Running on:** `127.0.0.1:11434`
- **Models available:** Check with `ollama list` command
- **Purpose:** Provides AI model inference for agents

### **Streamlit Application**
- **Running on:** `http://localhost:8502`
- **Framework:** Python 3.13.12 with Streamlit 1.56.0
- **Key Dependencies:**
  - LangChain & LangGraph (Agent orchestration)
  - ChromaDB (Long-term memory)
  - Streamlit (UI)

---

## 🐛 Bug Tracking

Use the template below to document bugs found during testing:

### Bug Report Template:
```
Bug ID: [AUTO-001]
Title: [Brief description]
Severity: CRITICAL | HIGH | MEDIUM | LOW
Steps to Reproduce:
1. [Step 1]
2. [Step 2]
3. [Step 3]
Expected Result: [What should happen]
Actual Result: [What actually happened]
Screenshots: [Attach if applicable]
Environment: Windows 11, Python 3.13.12, Streamlit 1.56.0
Date: [YYYY-MM-DD]
```

### Bugs Found:
*(Create Excel file: `Testing_Results.xlsx` or `Bugs_Report.csv`)*

| Bug ID | Title | Severity | Status | Notes |
|--------|-------|----------|--------|-------|
| - | - | - | - | - |

---

## 📋 Test Checklist

### UI/UX Testing:
- [ ] File upload functionality works
- [ ] Query input accepts all formats
- [ ] Response display is clear and readable
- [ ] Memory save/load functionality works
- [ ] Error messages are helpful
- [ ] Session state persists across refreshes

### Functional Testing:
- [ ] Log analysis produces correct output
- [ ] Test case generation is comprehensive
- [ ] Test script execution works as expected
- [ ] Memory retrieval returns correct findings
- [ ] Email notifications send successfully

### Performance Testing:
- [ ] Large file processing completes in reasonable time
- [ ] UI remains responsive during processing
- [ ] No memory leaks after extended use
- [ ] Concurrent uploads are handled

### Edge Case Testing:
- [ ] Handles empty files gracefully
- [ ] Handles corrupted files without crashing
- [ ] Handles special characters in filenames
- [ ] Handles simultaneous requests

---

## 📝 Log Monitoring

### **Backend Logs (Ollama):**
Check the Ollama terminal for:
- Model inference times
- Token processing details
- Any LLM errors

### **Streamlit Logs:**
Check the Streamlit terminal for:
- Application errors
- Agent execution logs
- Memory operations

---

## 🔧 Quick Commands

```powershell
# Switch to testing directory
cd C:\Users\HP\Desktop\Testing

# Activate virtual environment
& "venv\Scripts\Activate.ps1"

# View Streamlit logs
Get-Content -Path "$env:APPDATA\Streamlit\logs\*" -Tail 50

# Check Ollama status
curl http://127.0.0.1:11434/api/ping

# Restart services
Ctrl+C (in respective terminals)
# Then rerun:
& "venv\Scripts\python.exe" -m streamlit run main2.py
ollama serve
```

---

## 📞 Support

If services crash:
1. Check terminal output for error messages
2. Restart the specific service
3. Verify all dependencies are installed: `& "venv\Scripts\python.exe" -m pip list`
4. Check log files in the project directory

---

**Last Updated:** 2026-04-03  
**Testing Environment:** Windows 11, Python 3.13.12  
**Framework Version:** Streamlit 1.56.0, LangChain Latest
