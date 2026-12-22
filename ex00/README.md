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
