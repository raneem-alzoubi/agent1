# Exercise 03 — Three Profiles, One Format

## Format Robustness

### Which candidate broke my format?

Candidate 2, Dr. Amina Osei, exposed a problem in the Plain Prose Format. Her profile contained more detailed information, and the AI generated a response that was too long and was cut off before completing the summary and recruiter assessment. I improved the system prompt by adding stricter length limits and a specific three-sentence structure to keep the output concise and complete.

### How I handled the incomplete profile

Candidate 3 had an incomplete profile with no candidate name, role, experience, or skills. I updated the labeled system prompt to explicitly instruct the AI to use "Not provided" for missing information and to state that there is insufficient information to evaluate the candidate. This ensured that the AI maintained the required structure without inventing or assuming any details.

### How I adapted for the prose version

The manager requested plain prose without field names, labels, headings, or bullet points due to data protection requirements. I created a separate `SYSTEM_PROMPT_PROSE` that preserves the same core information as the labeled version but expresses it in natural sentences. I also added clear sentence and length constraints to maintain consistency and prevent incomplete responses.