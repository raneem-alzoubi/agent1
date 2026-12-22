# SKILLS.md — HR Recruiter
<!--
    This is your HR SKILLS.md — a new file for a new role.
    Do not overwrite your journalist SKILLS.md from the previous project.
    You will need both files in the next project.

    Fill in each section as you complete the exercises.
-->

## System Prompt Observations

**Test A result (everything in one message):**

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

**Test B result (with system prompt):**

Alice Martin is a candidate with 5 years of experience in marketing. Her core skills include SEO, copywriting, and project management.

**Why the system prompt approach is more reliable:**

Test A produced a longer response with additional sections and inferred recommendations. Test B followed the instructions and produced a concise summary within the three-sentence limit. Using a system prompt is more reliable because it establishes consistent rules for processing candidate profiles.

---

## First Card Prompts

**System prompt used in profile.py:**

You are an experienced HR recruiter.

Your task is to summarize candidate profiles into clear, concise, and consistent candidate cards.

Follow these rules strictly:
- Use only information explicitly provided in the candidate profile.
- Never invent, assume, or add missing information.
- Include the candidate's name and current or last role.
- Summarize the candidate's key skills using no more than 3 bullet points.
- Write exactly one sentence for the recruiter verdict, based only on the available information.
- If information is missing, write "Not provided".
- Use professional, neutral, and concise language.
- Do not include an introduction, conclusion, or any extra commentary.
- If the profile does not contain enough information to assess the candidate, state that there is insufficient information to evaluate the candidate.

Always follow this exact output structure:

Name: [Candidate's name]
Role: [Current or last role]
Skills:
- [First skill summary]
- [Second skill summary]
- [Third skill summary]
Recruiter Verdict: [One sentence]

**User prompt template used in profile.py:**

Summarize the following candidate profile into a candidate card.

Candidate Profile:
{candidate_profile}

Follow the system instructions exactly.

**What would happen without the system prompt:**

Without the system prompt, the AI might produce inconsistent summaries with different structures, lengths, or levels of detail. It might also add unnecessary commentary, omit required fields, or fail to limit the skills to three bullet points.
---

## Robustness Rules

When writing a system prompt, follow these three rules to make sure it works consistently with different types of input:

1. **Define a fixed output structure:** Clearly specify the required format and make sure the AI follows it for every input. This prevents inconsistent responses.

2. **Handle missing information explicitly:** Tell the AI what to do when information is missing, such as using "Not provided" instead of guessing or inventing details.

3. **Set clear boundaries and constraints:** Specify what information to include, what to exclude, and any limits on length or formatting. This keeps responses focused and consistent, even when processing different profiles.

## Chosen Format

You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.

I chose this format because its consistent labeled fields make candidate information easier for ATS software to extract and process reliably.
