# Home Page - Resume Make AI Agent

Welcome to the Resume Make AI Agent GitHub Wiki! This AI-powered tool is designed to help professionals tailor their resumes to specific job descriptions (JDs), ensuring they are ATS (Applicant Tracking System) friendly and ready to impress recruiters.

### Features
- **PDF Input:** Upload your existing resume in PDF format.
- **Job Description Matching:** Provide the JD for the job you’re applying to, and the app will intelligently adjust your resume to align with the requirements.
- **ATS Optimization:** Ensures your updated resume is ATS-friendly, increasing your chances of passing automated screening processes.
- **Seamless Workflow:** A quick and efficient way to create customized resumes for multiple job applications.

---

### Running the App Locally

Follow these steps to run the app on your local machine:
- Ensure Docker is installed on your system.
- Run the following command:

```bash
docker run -it -p 7860:7860 --platform=linux/amd64 \
    -e GEMINI_API_KEY="YOUR_VALUE_HERE" \
    -e GOOGLE_API_KEY="YOUR_VALUE_HERE" \
    -e SERPER_API_KEY="YOUR_VALUE_HERE" \
    -e PROVIDER="google" \
    -e MODEL="gemini/gemini-1.5-flash" \
    -e EMBEDDER="models/embedding-001" \
    deepak93p/resume_maker_ai_agent:latest
```


**Parameters:**
- Replace YOUR_VALUE_HERE with your respective API keys:
  - **GEMINI_API_KEY**
  - **GOOGLE_API_KEY**
  - **SERPER_API_KEY**
- Platform: Set to linux/amd64 for compatibility.
- Port: The app will be accessible at http://localhost:7860.

---

Let the Resume Make AI Agent help you land your dream job effortlessly! 🚀