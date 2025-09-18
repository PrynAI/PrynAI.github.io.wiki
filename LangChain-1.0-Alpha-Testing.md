## Alpha Release Notes: https://blog.langchain.com/langchain-langchain-1-0-alpha-releases/

# LangChain 1.0
### Package Installation:
* pip install --pre -U langchain
### New Introductions:
 * create_agent__
* Structured output logic
* new middleware API

### create_agent : https://docs.langchain.com/oss/python/langchain/agents

### sample code for short-term memory (thread-level persistence)
```python
from dotenv import load_dotenv
from langchain.agents import create_agent
from langgraph.checkpoint.memory import InMemorySaver
load_dotenv(dotenv_path="../.env", verbose=True)

agent = create_agent(
    "openai:gpt-5-nano",
    tools=[],
    checkpointer=InMemorySaver(),
)

THREAD_ID = "user_123"

while True:
    user_question = input("Enter your question: ")
    if user_question.lower() == "quit":
        break
    response = agent.invoke(
        {"messages": [("user", user_question)]},
        config={"configurable": {"thread_id": THREAD_ID}}
    )
    print(response['messages'][-1].content
```
### You can find implementation of this code under section approach 3 at: https://github.com/PrynAI/PrynAI-LangGraph-Agents/blob/main/All-Agents-Notebooks/question_answering_agent.ipynb

### Structured output logic: 

* LangChain’s prebuilt ReAct agent create_agent() handles structured output automatically. The user sets their desired structured output schema, and when the model generates the structured data, it’s captured, validated, and returned in the 'structured_response' key of the agent’s state.




# Langchain-core 1.0
### Package Installation
* pip install --pre -U langchain-core
### Core Addition
* .content_blocks property in "messages"

# LangGraph 1.0
### Package Installation:
* pip install --pre -U langgraph
