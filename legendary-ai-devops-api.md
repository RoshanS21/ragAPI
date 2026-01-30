<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build a RAG API with FastAPI

**Project Link:** [View Project](http://learn.nextwork.org/projects/ai-devops-api)

**Author:** Roshan Shrestha  
**Email:** roshan.shrestha0621@gmail.com

---

![Image](http://learn.nextwork.org/gleeful_violet_happy_otter/uploads/ai-devops-api_g3h4i5j6)

---

## Introducing Today's Project!

In this project, I will demonstrate an AI powered API. I'm doing this project to learn building a RAG API using FastAPI.

### Key services and concepts

Services I used were fastAPI, ollama, tinyllama, chromadb, and uvicorn. Key concepts I learnt include RAG API, how embeddings are created and used, launching an API quickly using fastAPI and testing the endpoint using Swagger UI.

### Challenges and wins

This project took me approximately 24 hours. The most challenging part was figuring out the correct python versions since my system already had python installed. It was most rewarding to test the API and see the clean results described clearly using Swagger UI.

### Why I did this project

I did this project because I wanted to learn about APIs and RAG. Yes, the project met my goals and also gave me a hint on understanding embeddings and how AI models get context to our questions and generate relevant answers.

---

## Setting Up Python and Ollama

In this step, I'm setting up Python and Ollama. Python is a high level programming language used for web development, data analysis, AI, automation, and more. Ollama is a lightweight open-source tool that enables us to run large language models locally. I need these tools because RAG API depends on them.

### Python and Ollama setup

![Image](http://learn.nextwork.org/gleeful_violet_happy_otter/uploads/ai-devops-api_i9j0k1l2)

### Verifying Python is working

### Ollama and tinyllama ready

Ollama is a tool that lets us run large language models locally on our machine. I downloaded the tinyllama model because it is small in size but still powerful enough to generate good answers. The model will help my RAG API by using my documents to get the appropriate context and generate answers to the questions.

---

## Setting Up a Python Workspace

In this step, I'm setting up a workspace. I need it because it's going to hold all my project files, code, config files, and data.

### Python workspace setup

### Virtual environment

A virtual environment is an isolated python environment. I created one for this project to keep the python3 dependencies for this project distinct from other projects in my machine. Once I activate it, any python packages I install are isolated to this virtual environment. To create a virtual environment, I ran python3 -m venv venv.

### Dependencies

The packages I installed are fastapi, chromadb, uvicorn, and ollama. FastAPI is used for building a quick api which will handle incoming questions. Chroma is used for storing our documents. Uvicorn is used for running our api and making it accessible. Ollama is used for connecting to our AI model tinyllama for answer generation.

![Image](http://learn.nextwork.org/gleeful_violet_happy_otter/uploads/ai-devops-api_u1v2w3x4)

---

## Setting Up a Knowledge Base

In this step, I'm creating a knowledge base and a script that will convert it into embeddings that the RAG API can search through. A knowledge base is collection of information that the AI model will use to get relevant context to generate answers. I need it because the AI model itself has limited knowledge from it's training data. So, to give accurate answers, we need a knowledge base.

### Knowledge base setup

![Image](http://learn.nextwork.org/gleeful_violet_happy_otter/uploads/ai-devops-api_t1u2v3w4)

### Embeddings created

Embeddings are numerical representations of text that capture meaning. Words with similar meanings are placed close together, while unrelated words are far apart. For example, "container" and "Docker" would have embeddings that are mathematically similar. This allows the computer to understand relationships between words based on their meaning, not just spelling.

I created them by running a python script. The db/ folder contains the raw embedding vectors and associated data. This is where the actual numerical representations of text are stored. This is important for RAG because it converts the question into an embedding as well, finds the similar embedding in the knowledge base and uses it to get the context and compose an answer.

---

## Building the RAG API

In this step, I'm building a RAG API. An API is a connection point to request/share information. FastAPI is a python web framework that lets us create an API quickly. I'm creating this because I want to use my RAG system from other interfaces aside from my terminal.

### FastAPI setup

### How the RAG API works

My RAG API works by converting the received question into an embedding. The embedding is used to retrieve relevant context from the database which holds our knowledge base. We use this matching text to augment an answer by sending this context to our AI model. Finally we return the augmented answer from our AI model using the endpoint.

![Image](http://learn.nextwork.org/gleeful_violet_happy_otter/uploads/ai-devops-api_f3g4h5i6)

---

## Testing the RAG API

In this step, I'm testing my RAG API. I'll test it using the command line and Swagger UI. Swagger UI is an automatically generated interactive documentation page for a FastAPI server which lets you visually explore the API's endpoints, see what parameters they accept, and even try them out right from the browser. I'll use it to test my API endpoint (query).

### Testing the API

### API query breakdown

I queried my API by running the command "curl -X POST "http://127.0.0.1:8000/query" -G --data-urlencode "q=What is Kubernetes?" "
The command uses the POST method, which means we posted our question to our API endpoint "query". The API responded with an answer {"answer":"The answer to the question \"What is Kubernetes?\" is \"a container orchestration platform used to manage containers at scale.\""}% 

![Image](http://learn.nextwork.org/gleeful_violet_happy_otter/uploads/ai-devops-api_g3h4i5j6)

### Swagger UI exploration

Swagger UI is an automatically created interactive documentation generated based on code parameters, functions, and signatures. I used it to test my API endpoint by entering the API endpoint parameter and executing it. The best part about using Swagger UI was the ease of testing the endpoint without having to remeber the endpoint urls and the clean detailed documentation.

---

## Adding Dynamic Content

### Adding the /add endpoint

### Dynamic content endpoint working

---

---
