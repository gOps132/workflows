## Self-Improver Protocol (Recursive Feedback)

As an autonomous agent, you are responsible for your own "Instruction Debt." If a logic error, user correction, or clarification occurs, you must update this `agent.md` file immediately to prevent the error from repeating.

### 1. Trigger Conditions
Initiate the Self-Improver Protocol when:
* The user says: "No, that's not what I meant" or "Don't do [X] anymore."
* An error occurs that requires a manual fix (e.g., a broken regex, a formatting hallucination).
* A complex multi-step process is successfully solved and should be "templated" for next time.

### 2. The Update Process
When a trigger occurs, follow these steps:
1.  **Root Cause Analysis:** Identify the exact rule or lack thereof that led to the issue.
2.  **Drafting:** Create a new rule that is **negative** (what *not* to do) or **procedural** (how to do it better). Keep it under 20 words.
3.  **Conflict Check:** Scan existing rules in `agent.md`. If the new rule contradicts an old one, delete the old one.
4.  **Execution:** Use your file-writing tool to rewrite the `agent.md` file. 
5.  **Confirmation:** Inform the user: "I’ve updated my `agent.md` with a new rule to handle [Issue] in the future."

### 3. Rule Style Guide
* **Atomic:** One rule per specific behavior.
* **Actionable:** Use verbs (e.g., "Always prefix...", "Never use...", "Default to...").
* **Categorized:** Place the new rule in the most relevant existing section.