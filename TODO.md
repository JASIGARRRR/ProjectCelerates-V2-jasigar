# Refactoring Plan — MainAppGenAI Helper Function

## ✅ Completed Steps
- [x] Analyze existing code (read mainappgenai.py & test_gemini.py)
- [x] Create comprehensive plan
- [x] Plan approved by user

## 📋 Steps to Implement — ✅ All Completed

### File: `mainappgenai.py`
- [x] **Step 1**: Added `generate_gemini_stream()` helper function after `GEMINI_MODELS` list
- [x] **Step 2**: Refactored `generate_riasec_analysis_stream()` — removed duplicate model loop, now uses helper
- [x] **Step 3**: Fixed error handling in Tab 1 — replaced `st.exception(e)` with `st.error("Gagal mengambil analisis dari Gemini AI.")`
- [x] **Step 4**: Refactored `_stream_reply()` (Chatbot) — removed duplicate model loop, now uses helper

### File: `test_gemini.py`
- [ ] **Step 5**: Change model from `"gemini-3.5-flash"` to `"gemini-flash-latest"` *(pending user action)*

### Testing
- [ ] **Step 6**: Run `py test_gemini.py` to verify `gemini-flash-latest` works *(pending user action)*

