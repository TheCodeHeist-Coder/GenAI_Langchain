# GenAI with Langchain....
 
## 1. Introduction to LangChaink
What is LangChain? An open-source framework for building GenAI applications.
Why is it essential? Simplifies building applications powered by LLMs (e.g., GPT-4, Gemini) by providing common components.
## 2. The Problem with Direct LLM Integration
#### Diverse LLMs: Many companies offer LLMs (OpenAI, Anthropic, Google, Facebook).
#### Integration Challenges:
#### API Keys: Required for each LLM.
#### Different SDKs/Libraries: Each LLM has its own Python library (e.g., openai, google-generativeai, anthropic).
#### Varying Method Names: (e.g., create for OpenAI, generate_content for Google Gemini).
#### Inconsistent Input/Output Schemas: (e.g., input, contents, messages for input; output_text, text for output).
#### Complexity for Production: Difficult to manage multiple LLMs in a single application due to these differences.
#### LangChain as the Solution: Provides a unified framework to abstract away these complexities.
## 3. LangChain Ecosystem & Core Components:-
#### LangChain Frameworks:
#### LangChain: Builds GenAI applications.
#### LangGraph: Builds agentic systems and multi-agent communication.
#### LangSmith: Provides observability, evaluation, and prompt engineering for deployment.
#### Major Components of LangChain:-
### a. Models:-
#### Purpose: Communicate with different LLMs.
#### Types: Chat Models, LLMs, Embedding Models.
#### Supported Models: Anthropic, Amazon, Alibaba, Azure, Google Gemini, and many more.
#### Function: Generate answers based on user questions.
### b. Tools:-
#### Purpose: Provide external capabilities to LLMs.
#### Examples: APIs, databases, web search, computations.
#### Function: Allow LLMs to perform actions beyond text generation (e.g., fetching real-time weather data via a weather API).
### c. Agents:-
#### Purpose: Help different components communicate.
#### Function: Act as an orchestrator; the LLM (bayer) decides which tool to use based on the user's question, and agents facilitate that connection. Agents know about all available tools and select the most suitable one.
### d. Memory:-
#### Purpose: Provide previous history to LLMs.
#### Function: Stores conversational details to enable the LLM to understand context in follow-up questions. This allows for coherent multi-turn conversations.
### e. Document Processing, Vector Stores, & Retrievers (12:40-15:28)
#### Document Processing (Loaders):
#### Purpose: Load data from external documents.
#### Sources: PDF, websites, APIs, CSV, Excel, MongoDB, PostgreSQL, etc.
#### Benefit: LangChain natively supports document loading, no external libraries needed.
#### Vector Stores:
#### Purpose: Store vector embeddings of loaded data.
#### Concept: Data is converted into numerical vector embeddings for efficient similarity search.
#### Examples: ChromaDB, FAISS.
#### Retrievers:
#### Purpose: Access specific information from vector stores.
#### Function: Given a user question, retrievers fetch only the most relevant data from the vast amount of stored information (e.g., finding the exact page in a 10-page PDF that contains the answer).
#### Importance: Crucial for RAG (Retrieval Augmented Generation) in GenAI.
## 4. LangChain Setup & Q&A Chatbot Demo:-
### a. Installation:-
#### pip install langchain
#### pip install langchain-openai (or other LLM integrations)
#### pip install python-dotenv (for loading environment variables)
### b. Loading Environment Variables:-
#### Initialize the LLM, specifying the model name (e.g., gpt-4o-mini, gpt-4). python from langchain_openai import ChatOpenAI llm = ChatOpenAI(model="gpt-4o-mini")
### d. Building a Q&A Chatbot:-
#### Use the .invoke() method to send questions to the LLM.
#### Access the generated response content using .content. python response = llm.invoke("Who is PM of India?") print(response.content)
### e. Understanding LLM Training Data Cut-off:-
#### LLMs are trained on data up to a certain point in time (e.g., September 2021 for GPT-4 in the demo).
#### They cannot provide real-time information or data beyond their training cut-off date.
#### This highlights the need for Tools and Retrievers to access up-to-date external information.
