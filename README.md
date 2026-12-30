# Is It Urgent?

AI Agents Homework 10 compares three ways to handle Maple Court maintenance messages. All three experiments used the same 16 train messages. The other eight are reserved for later.

[Open the executed notebook in Colab](https://colab.research.google.com/github/mai3399-blip/AI-agent-HW10/blob/main/is_it_urgent.ipynb) · [Findings](findings.md) · [LangSmith EU dataset](https://eu.smith.langchain.com/o/18269d8d-da75-4ed1-8cfc-ad9d21a37216/datasets/0cf4895b-efe5-4535-9b72-1809a48686c6) (workspace access required)

## Review the results

Open the notebook and read the saved outputs without running cells. The last table compares every train decision. The by-hand version appends one rule about water near electricity to the original prompt. Both model runs use GPT-4o-mini with the same structured output.

| Experiment | urgency_match | not_too_late |
|---|---:|---:|
| always-now-5862d594 | 7/16 | 16/16 |
| genesis-b42d5216 | 10/16 | 12/16 |
| by-hand-41ba0ab0 | 12/16 | 14/16 |

## LangSmith screenshot

[![LangSmith EU showing all three train experiments, 16 runs each, and both evaluation scores](langsmith-experiments.png)](langsmith-experiments.png)

Genesis matched 10 of 16 decisions (0.625). LangSmith displays 0.63 and the notebook displays 0.62 because they round ties differently.

## Reproduce in a fresh Colab session

1. Enable notebook access to `LANGSMITH_API_KEY` for the EU workspace and `OPENAI_API_KEY` in Colab Secrets.
2. Run cells in order. Files load directly from GitHub. The evaluator tests run before the dataset checks and free baseline.
3. Only confirm a new experiment if you intend to pay for it. `RUN` starts Genesis and `BONUS` starts by-hand. Each makes 16 model requests. Restarting the runtime clears the in-memory duplicate protection.
