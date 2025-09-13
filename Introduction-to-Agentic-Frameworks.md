# Agentic Design Patterns
`Zero-shot prompting` is essentially where you tell an LLM to do something in your API call without *specific* instructions on how to do thing.

Essentially, either it will know how to do the task based on the prior body of knowledge it was trained on (specific to each model--this is why something like GPT-3.5 performs notably worse than GPT-5 or Claude 3.5 Sonnet at the same tasks), or it won't. Thus, using LLMs with a larger body of knowledge is preferable when making general calls vs. a specifically trained model that excels in a certain task based on what is available.

A better approach utilizes one or more of four main *design patterns* besides zero-shot:
* `Reflection` is a closed feedback loop where an LLM generates an output, checks its own work for issues like typos or accuracy perhaps with designated safeguards, sanitizes the output and reviews it again until acceptable for release.
* `Tool use` has the AI utilize external tools (likely through an API call or similar after going down a decision tree) or connect to external databases to work with real data more effectively (this is likely a form of RAG or talking to a SQL DB in some cases)
* `Planning` refers to developing subtasks, prioritizing them, and scheduling them. This is similar to a pipeline and automated Agile rolled into one.
* `Multi-agent collaboration` utilizes multiple agents that specialize in certain tasks in a group in concert--similar to a microservices architecture.

# Function Calling
If provided with a list of functions, an LLM can provide parameters to execute functions and interact with APIs, manipulate data, or do other Pythonic operations. The order roughly goes like this:
1) Define a set of functions (this happens in advance during setup of the agent)
2) Send a request to the LLM
3) LLM processes the request
4) LLM responds to an application with the inputs for a function to be ran
5) With inputs from LLM, application runs the function
6) LLM interprets the results from the function the app ran
7) LLM provides a response to the user.

# ReAct Agent
Building upon function calling, a ReAct Agent accepts a user query, breaks down what the request is asking for, then utilizes various tools and APIs to form an observation that then gets reported back to a user.

Do note, because the LLM is gathering data externally, it will takely longer but like yield more useful results than relying on a single shot answer from the training dataset of the LLM.

An example of how this might work is for example:
* An agent has access to a weather forecast service API and a tool than converts between deg F and deg C.
* A user asks what the weather is like in Houston, TX

First, the LLM queries the weather in Houston from the forecast API. It reports the weather in deg C. Because the LLM knows the user is asking for the forecast in Houston, which in the USA is using the deg F temperature unit, it passes the result from the forecast API into the temperature conversion tool, which finally reports the temperature in deg F. This report is then passed on to the user, completing the query.

ReAct agents follow a loop of Thought -> Action -> Pause -> Observation

## Multi-Agent Interaction
To keep designs modular and increase the efficiency/effectivity of an agentic system in performing many specific tasks, it is a good idea to break out functions between different agents that specialize in different actions instead of programming one singular agent to do everything. 

This would be similar to how in say a software development team, you might have a database dev, a front-end dev, a backend dev, testers, etc.

An overall `coordination agent` is connected to several `peer agents`. The coordination agent understands the function and use-case for each peer agent, and passes specific chunks of each task to them. The peer agents themselves are also ReAct agents, and break down their specific task into a result which then gets fed back to the coordination agent to finally resolve the user's query.

# Frameworks
Much like how in Python itself, packages exist to help you accomplish a variety of common task without re-coding the wheel, `frameworks` exist in the agentic design landscape to help simplify much of the process and get started quicker.

Examples of frameworks are `LangChain` and `AutogenAI`, to name a few

## LangChain
LangChain:
- Simplifies app creation
- Is easy to integrate
- Allows chaining of components with ease

## AutogenAI
AutogenAI:
- Is a versatile framework
- Has intuitive workflows
- Supports various tools

## CrewAI
CrewAI:
- Facilitates the collaboration of role-based AI agents
- Is ideal for sophisticated multi-agent systems
- Has flexible task management
- Has autonomous delegation
- Has customizable tools

## LangGraph
LangGraph:
- Is an open-source framework
- Treats workflows as graphs
- Has fine-grained control over flow and state of apps

## PydanticAI
Pydantic:
- Is a data validation and settings management library for Python
- Leverages its libraries to build AI agents
- Control flow and agent composition done within vanilla Python