# Exercise 00 — Two Layers, One AI

## System Prompt Observations

### Test A — Everything in One Message

**Prompt:**

You are an HR recruiter. Summarize this candidate:  
Name: Alice Martin. 5 years in marketing.  
Skills: SEO, copywriting, project management.

**Result:**

**Candidate Summary: Alice Martin**

**Overview:**  
Alice Martin is a mid-level marketing professional bringing 5 years of experience in the field. She offers a balanced combination of creative, growth-oriented, and organizational skills.

**Core Competencies:**
* **SEO:** Capable of optimizing content and web presence to drive organic traffic and search visibility.
* **Copywriting:** Skilled in crafting written marketing materials, bridging strategic SEO needs with engaging messaging.
* **Project Management:** Experienced in coordinating timelines, deliverables, and cross-functional marketing initiatives.

**Recruiter Assessment & Potential Fit:**  
Alice’s skill set blends content execution with operational oversight, making her a strong potential fit for roles such as **Content Marketing Manager, Digital Marketing Specialist, or Marketing Project Lead**.

**Recommended Interview Focus:**  
To assess alignment with specific role requirements, next-stage interviews should explore concrete metrics from her past campaigns (e.g., organic traffic growth, conversion improvements), the scale and complexity of projects she has managed, and the specific industries or team structures she has worked within.

---

### Test B — System Prompt First, Then User Message

**System Prompt:**

You are an HR recruiter at a tech company that uses ATS software.  
You write concise, structured candidate summaries.  
Respond in plain text, 3 sentences maximum.  
Never add greetings, opinions, or extra commentary.

**User Prompt:**

Name: Alice Martin. 5 years in marketing.  
Skills: SEO, copywriting, project management.  
Write a summary.

**Result:**

Alice Martin is a candidate with 5 years of experience in marketing. Her core skills include SEO, copywriting, and project management.

### Comparison

Test A produced a longer response with additional sections and inferred recommendations. Test B followed the instructions and produced a concise summary within the three-sentence limit. This shows that a system prompt provides more consistent control over the AI's output.

## Format Tests

The same candidate profile was used for all three tests. Only the system prompt changed.

### Format A — Labeled fields (ATS-friendly)

**System Prompt:**

You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.

**Result:**

PROFILE: Sophie Bernard holds a Bachelor in Business Administration and has three years of experience working as a customer support manager.
STRENGTHS: She possesses key competencies in conflict resolution, CRM tools, and fluent English communication.
WATCH OUT: Quantifiable performance metrics demonstrating her impact as a manager are missing from her profile.

### Format B — Bullet list

**System Prompt:**

You are an HR recruiter. Always respond with a bullet list only.
No introduction, no conclusion.
Each bullet is one sentence maximum.

**Result:**

* Sophie Bernard is an accomplished professional with three years of experience as a customer support manager.
* She holds a Bachelor in Business Administration, grounding her leadership approach in strong business fundamentals.
* Her core competencies include effective conflict resolution and proficiency in utilizing CRM tools.
* She is fluent in English, ensuring clear and professional communication across all customer interactions.

### Format C — One-line verdict

**System Prompt:**

You are an HR recruiter. Respond with exactly one sentence.
Start with SHORTLIST or PASS followed by a colon and your reason.

**Result:**

SHORTLIST: Sophie Bernard is a strong candidate who brings a Bachelor in Business Administration, three years of experience as a customer support manager, and key skills in conflict resolution, CRM tools, and fluent English.

### Recommendation

I recommend Format A (Labeled fields) because its consistent field names make candidate information easier for ATS software to identify and extract programmatically. Unlike bullet lists or a single verdict, it separates the candidate profile, strengths, and missing information into clearly defined fields.




---

## User Prompt Template

In the previous journalist project, `article.py` used a fixed `USER_PROMPT` to request an article about a specific topic, whereas `profile.py` uses a reusable `USER_PROMPT_TEMPLATE` containing the `{candidate_profile}` placeholder. This placeholder is automatically replaced with each candidate's actual profile, allowing the same template and instructions to process multiple candidates consistently without manually rewriting the prompt.

### First Candidate Card

The script reads all three candidate profiles from `candidates.txt` but processes only the first candidate, Sophie Bernard, as required. It uses the system prompt and reusable user prompt template to generate a structured candidate card containing her name, current role, up to three skill bullet points, and a one-sentence recruiter verdict. The generated card is automatically injected into `index.html` each time the script runs.

