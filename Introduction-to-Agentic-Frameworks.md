# Agentic Design Patterns
`Zero-shot prompting` is essentially where you tell an LLM to do something in your API call without *specific* instructions on how to do thing.

Essentially, either it will know how to do the task based on the prior body of knowledge it was trained on (specific to each model--this is why something like GPT-3.5 performs notably worse than GPT-5 or Claude 3.5 Sonnet at the same tasks), or it won't. Thus, using LLMs with a larger body of knowledge is preferable when making general calls vs. a specifically trained model that excels in a certain task based on what is available.

A better approach utilizes one or more of four main *design patterns* besides zero-shot:
* `Reflection` is a closed feedback loop where an LLM generates an output, checks its own work for issues like typos or accuracy perhaps with designated safeguards, sanitizes the output and reviews it again until acceptable for release.
* `Tool use` has the AI utilize external tools (likely through an API call or similar after going down a decision tree) or connect to external databases to work with real data more effectively (this is likely a form of RAG or talking to a SQL DB in some cases)
* `Planning` refers to developing subtasks, prioritizing them, and scheduling them. This is similar to a pipeline and automated Agile rolled into one.
* `Multi-agent collaboration` utilizes multiple agents that specialize in certain tasks in a group in concert--similar to a microservices architecture.