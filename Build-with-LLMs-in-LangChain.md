# Introduction to LangChain
Similar to how `SQLAlchemy` abstracts the need to know 8 different flavors of base SQL queries to work with different kinds of SQL, LangChain abstracts a lot of the LLM-specific nomenclature needed to interact with different types of LLMs (though you still need to import `Anthropic` or `OpenAI`'s specific integration packages for LangChain to enable it to work.

With LangChain, all you need to focus on is messages, LLMs, and workflows.

# Chat History and Prompt Templates
Recall: by default LLMs are *stateless*. This means that unless provided a historical record of interaction, every exchange between an LLM and user is "from-scratch".

The memory layer is usually how we get an LLM to remember its conversation history with a user. However, there are also advantages to *pre-loading/faking out the memory layer for an LLM*.

## Few-Shot Prompting
Recall that a `system message` is the core directive of a given agent. It is like God telling the LLM "your purpose is this". However, even when modifying temperature and Top-P to be as low as possible, short of giving an extremely detailed and stringent system message, an agent may not give you the exact format of responses you're envisioning--how do we address this?

`Few-Shot Prompting` is the technique of modifying the message history of an agent or providing it an *example dataset* of how interactions should be structured and phrased. It's a simple but powerful method of tailoring agent interaction and responses, but do note that the larger the example dataset, the more tokens and longer execution the agent's responses will take.

# Streaming
One of the cornerstone of modern AI applications is streaming output. Recall that ChatGPT "generates" the text it creates right in front of you, similar to how Netflix streams a show instead of buffering the whole video or how Spotify streams a song directly to your headphones without downloading the whole thing.

LangChain makes it easy to stream through the `Runnable` interface. The `stream()` and `astream()` methods make it seamless to a/synchronously stream depending on whether your workflow is blocking or non-blocking, providing streaming chunks to an iterator that can then be displayed through a GUI for users to look at or even inform an early stop action.

In general, streaming helps real-time interaction occur and noticeably reduces latency.