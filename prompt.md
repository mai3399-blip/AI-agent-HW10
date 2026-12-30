We are starting Homework 10 for my AI Agents course, "Is It Urgent?". Read the attached assignment PDF and ZIP file carefully before implementing anything. Follow all assignment requirements exactly.\
\
Work autonomously and complete as much as possible without asking me to perform manual steps. Keep your responses concise to save credits.\
\
First, inspect the existing environment and Git configuration. Create a new public GitHub repository named AI-agent-HW10 under my connected GitHub account if possible. Do not modify any previous homework repositories.\
\
Extract the provided ZIP and preserve messages.csv and genesis_prompt.txt exactly as provided.\
\
Before writing code, review only the 16 train examples against the handbook. We have already identified four potential unwritten rules:\
\- Increase urgency when vulnerable residents are affected.\
\- Treat serious safety incidents as urgent even if they appear to have resolved themselves.\
\- Treat water near electricity as an immediate emergency.\
\- Reduce urgency for non-dangerous problems when the apartment is empty for an extended period.\
\
Verify these rules against Ruth's train messages and replies. Do not analyze the holdout examples. Do not add these rules to the original agent prompt.\
\
Create a clean, beginner-friendly Google Colab-compatible notebook named is_it_urgent.ipynb using simple English, clear Markdown explanations and logically separated cells.\
\
Implement all required functionality:\
\
\- Install and import the necessary compatible packages.\
\- Load OPENAI_API_KEY and LANGSMITH_API_KEY securely from Google Colab Secrets.\
\- Load the original data and prompt directly from the GitHub repository so that the notebook works from a fresh Colab session without manual file uploads.\
\- Validate the dataset structure and split counts.\
\- Implement the two plain Python evaluators urgency_match and not_too_late without any LLM calls.\
\- Define the urgency ordering explicitly.\
\- Implement and display all four required evaluator test cases from the assignment, including assertions that verify the expected results. Run these tests before any LangSmith operations.\
\- Create or reuse the LangSmith dataset maple-court-messages with exactly 24 examples, 16 train and 8 holdout, using actual LangSmith dataset splits. Prevent duplicate examples when rerunning the notebook. Do not overwrite unrelated existing data.\
\- Implement the always-now baseline without any model calls.\
\- Implement the genesis agent using exactly one model call per message, a low-cost OpenAI model and structured output with urgency restricted to the four allowed values and a reply string.\
\- Use genesis_prompt.txt exactly as provided, without modifications or additional decision rules.\
\- Ensure the agent receives only the resident's message and never receives Ruth's expected answer or urgency.\
\- Implement both LangSmith experiments using only the 16 train examples and both evaluators.\
\- Run always-now before genesis.\
\- Verify that always-now produces exactly 7/16 urgency matches and 16/16 not_too_late passes.\
\- Collect actual experiment results and display a clear comparison table.\
\- Print every genesis mistake with the original message, predicted urgency, expected urgency and whether it is too early or too late.\
\- Verify that the number of mistakes equals 16 minus the number of exact matches.\
\- Display separate counts of too-early and too-late mistakes.\
\- Avoid unnecessary model calls and accidental duplicate experiment runs.\
\
Never run experiments on the holdout split or use it to discover rules.\
\
Create the following repository files:\
\- is_it_urgent.ipynb\
\- messages.csv\
\- genesis_prompt.txt\
\- README.md with brief project information, setup instructions and a working GitHub-based Colab link.\
\- prompt.md containing this complete development prompt exactly as received. Automatically append future development prompts throughout this project.\
\- findings.md with a preliminary structure following the four required sections of the assignment. Include verified unwritten rules supported by exact train message quotes. Leave actual experiment results and conclusions pending until real results are available. The final document must fit within one page.\
\- .gitignore to protect secrets and unnecessary local files.\
\
Do not fabricate experiment results, notebook outputs, screenshots or findings.\
\
Do not implement the optional by-hand bonus yet. We will choose the rule after reviewing the real genesis mistakes.\
\
Test everything that can be tested locally without API credentials, including notebook structure, Python syntax, evaluator correctness, dataset split counts, baseline scores and mistake classification logic. Check compatibility with the current LangSmith SDK.\
\
Follow our required workflow: develop locally, commit and push through Git, then open Google Colab through GitHub only. Never upload the notebook directly to Colab.\
\
If GitHub and browser access are available, complete the repository creation, commit, push and open the notebook through GitHub in Colab autonomously. Check whether the required Colab Secrets are available without revealing their values.\
\
Stop before running paid model calls. Do not request API keys through chat.\
\
Before finishing, verify that no secrets are present in any files or Git history.\
\
Return a concise summary containing:\
1\. What was completed.\
2\. Local test results.\
3\. GitHub repository link.\
4\. Google Colab link.\
5\. Any remaining blockers or manual steps.\
\
Do not add unnecessary features, frameworks or complexity. Keep the implementation appropriate for a student homework assignment.
