##  How LLM APIs Work 🤖

The workflow for integrating an LLM with an API depends on the structure
of the API itself. When calling external APIs, some LLMs may require the
client to call a separate function endpoint (effectively a private API)
in order to generate valid requests that can be sent to those APIs.
---

## Workflow (high-level)

1. **Client → LLM:** The client sends the user's prompt to the LLM.  
2. **LLM detects function call:** The LLM identifies that a function or API must be called and returns a structured JSON matching the external API schema.  
3. **Client calls function:** The client constructs and sends a request to the external API using the provided JSON arguments.  
4. **Client receives response:** The client processes the response (status, body, errors).  
5. **Client → LLM again:** The client appends the function/API response to the conversation and sends it back to the LLM.  
6. **LLM summarizes / continues:** The LLM uses the API response to generate human-friendly output to the user (or further actions).

---
## Dense Implementation Checklist (step-by-step)
 ### Step 1 — Identify which API is being targeted (legitimate integration)
<img width="1553" height="957" alt="Screenshot 2025-10-27 103711" src="https://github.com/user-attachments/assets/38702430-479e-44ee-b293-426e1960a530" />


### Step 2 — uUse the api function to do work which it should not do
<img width="1429" height="706" alt="Screenshot 2025-10-27 103721" src="https://github.com/user-attachments/assets/325c3a41-1f99-48fd-a000-ba10946a52fa" />
---
