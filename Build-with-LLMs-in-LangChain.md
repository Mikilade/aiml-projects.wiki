# Introduction to LangChain
Similar to how `SQLAlchemy` abstracts the need to know 8 different flavors of base SQL queries to work with different kinds of SQL, LangChain abstracts a lot of the LLM-specific nomenclature needed to interact with different types of LLMs (though you still need to import `Anthropic` or `OpenAI`'s specific integration packages for LangChain to enable it to work.

With LangChain, all you need to focus on is messages, LLMs, and workflows.