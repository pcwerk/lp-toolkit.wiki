# **LLM INTRODUCTION**
_1. What is a Large Language Model (LLM)?_
   - LLMs are instances of foundation models that are pre-trained on large amounts of unlabeled and self-supervised data.
   - These models, like GPT, are specialized in generating human-like text and can also handle text-like things such as code.
   - They are trained on vast datasets, potentially reaching petabytes of text data, making them incredibly large in scale.
   - LLMs have a high number of parameters, which are values the model can independently adjust as it learns, making them highly complex. For example, GPT-3 has 175 billion parameters.

_2. How do LLMs work?_
   - LLMs consist of three main components: data, architecture, and training.
   - Data: LLMs are trained on massive amounts of text data, enabling them to learn language patterns.
   - Architecture: LLMs use a neural network architecture, typically the transformer architecture, which allows them to understand the context of words in sentences and build a comprehensive understanding of sentence structure.
   - Training: During training, the model learns to predict the next word in a sentence and adjusts its parameters to minimize the difference between predictions and actual outcomes. This process continues until the model can generate coherent sentences.
   - Fine-tuning: LLMs can be fine-tuned on smaller, specific datasets to become experts at particular tasks.

_Caution(s):_
- LLMs require substantial computational resources for training and inference.
- Ethical concerns related to biases in generated content and misuse of AI-powered applications need to be addressed.
- Fine-tuning LLMs for specific tasks can be resource-intensive and time-consuming.

***

## OPEN SOURCE LLMs
**vLLM:**<br>
Researchers from the University of California, Berkeley, have introduced vLLM, an open-source library designed to address the computational inefficiency of large language models (LLMs). LLMs, like GPT-3, have revolutionized natural language understanding but are often computationally intensive, leading to slow performance. vLLM offers a simpler, faster, and more cost-effective alternative for LLM inference and serving.

_Pros:_
* vLLM is developed as a more efficient alternative for LLM inference and serving.
* It powers Large Model Systems Organization's Vicuna and Chatbot Arena.
* It achieves 24 times higher throughput compared to HuggingFace Transformers while supporting models like GPT-2, GPT BigCode, and LLaMA.
* Memory-related issues, particularly related to caching attention key and value tensors (KV cache), are a primary constraint on LLM performance.
* PagedAttention, an innovative attention algorithm, is introduced to address memory challenges.
* PagedAttention stores key and value tensors in non-contiguous memory spaces and allows efficient retrieval during attention computation.
* This approach reduces memory wastage to less than 4% and enhances GPU utilization and throughput.
* PagedAttention enables efficient memory sharing during parallel sampling, reducing memory usage by 55% and increasing throughput by 2.2 times.
* vLLM is compatible with HuggingFace models and various decoding algorithms.
* It is available for both offline inference and online serving, with easy installation using a pip command.

_Cons:_
* Detailed technical knowledge may be required for fine-tuning and optimization.
* Integration into existing systems may require some development effort.
* The library's effectiveness may vary depending on specific use cases and hardware configurations. 
<br><br>

***

**Local chatbot with GPT4All:**<br>
GPT4All offers a user-friendly desktop client for running a local chatbot, ensuring data privacy. It provides downloadable models for Windows, macOS, and Ubuntu. The interface initially appears confusing for model downloads but functions correctly. Once models are set up, the chatbot interface is clean and offers useful features like chat copying and response generation. GPT4All introduces a beta LocalDocs plugin for chatting with local documents, though it may produce inaccurate responses. Additionally, GPT4All includes Python, Node, and command-line bindings, as well as server mode for HTTP API interactions with local LLMs, aiming to replace OpenAI's models with minimal code changes.

_Pros:_
* GPT4All offers a desktop client for running a chatbot locally, ensuring data privacy.
* It provides options for various models that can be downloaded and run on your own system.
* Compatibility with Windows, macOS, and Ubuntu makes it accessible on different platforms.
* The chatbot interface is user-friendly, allowing easy chat copying and response generation.
* A beta LocalDocs plugin enables you to interact with your own documents locally.

_Cons:_
* The model download process may be slightly confusing initially, with unclear progress indicators.
* The LocalDocs plugin is a work in progress and may produce inaccurate responses.
* Documentation warns of possible "hallucinations" by the chatbot when using expert information.
* While GPT4All offers local chatbot solutions, some limitations in model capabilities compared to cloud-based options may exist.
* The effectiveness of swapping in a local LLM for OpenAI's in server mode may depend on specific use cases and require code adjustments.
<br><br>

***

**LLMs on the command line:**<br>
LLM by Simon Willison simplifies the process of downloading and using open-source LLMs on your local machine, requiring Python but no coding. Installation on Mac via Homebrew or Windows using pip is straightforward. LLM primarily utilizes OpenAI models but supports plugins for running other local models like GPT4All, llama, MLC project, and MPT-30B. Choosing a model source can be from InfoWorld's recommendations or GPT4All's Model Explorer. LLM automatically downloads a model if it's not available locally, providing an elegant user experience. Alias support is available for model references. The LLM plugin for Meta's Llama models requires more setup and performs differently on various hardware. LLM offers additional features like resuming chats and text embedding generation. Community contributions to LLM plugins are encouraged.

_Pros:_
* Simplifies local LLM usage without coding.
* Supports various models and plugins.
* Automatic model downloading for convenience.
* Alias support for model references.
* Additional features like text embeddings.

_Cons:_
* Installation on Windows may require more steps.
* Performance may vary depending on hardware.
* Plugin setup can be more complex for certain models.
<br><br>

***

**Llama models on a Mac, Ollama:**<br>
Ollama offers an easy way to download and run models, primarily for macOS and Linux. Installation is user-friendly with a simple point-and-click process. Ollama's command-line tool uses the "ollama run model-name" syntax, and it automatically downloads models if not already present. Available models include general-purpose Llama 2, Code Llama, CodeUp, and medllama2 for medical questions. Minimum RAM requirements are specified for different model sizes. Performance is surprisingly good on systems with limited RAM, and it handles various programming-related questions well. Ollama integrates with LangChain and supports PrivateGPT.

_Pros:_
* Easy installation and usage with a point-and-click approach.
* Automatic model downloading for convenience.
* Good performance on systems with limited RAM.
* Suitable for programming-related queries.
* Integration with LangChain and support for PrivateGPT.

_Cons:_
* Limited OS support (macOS and Linux only).
* Smaller model size may have limitations in handling complex tasks.
* Some advanced features may not be readily apparent without checking documentation.
* No Windows version available yet, limiting cross-platform use.
<br><br>

***

**Chat with your own documents, h2oGPT:**<br>
h2oGPT by H2O.ai is a chat LLM application designed for automated machine learning. It offers a user-friendly installation process, even for those new to machine learning. A demo version is available online for users to test the interface before downloading it locally. To install the local version, users can clone the GitHub repository, create a Python virtual environment, and follow the instructions in the README file. The application allows both general chatbot interaction and document-specific questions, supporting various file formats.

_Pros:_
* User-friendly installation process, even for beginners.
* Offers both general chatbot functionality and document-specific questions.
* Supports multiple file formats for document uploads.
* Provides an Expert tab for advanced users to configure settings.
* Offers the option to download the complete application for more control and additional models.

_Cons:_
* Windows antivirus software may flag the application due to it being new and unsigned.
* Running larger models may require significant GPU power, which could be a limitation on certain hardware configurations.
* Installing from source may be more complex compared to other methods.
* Video tutorials may become outdated as the application interface evolves, potentially leading to some discrepancies in instructions.
<br><br>

***

**Chat with your data, PrivateGPT:**<br>
PrivateGPT is an application designed for querying your own documents using natural language and generating AI responses. It supports multiple document formats and ensures data privacy, with no data leaving your local environment. PrivateGPT processes data files, creates embeddings (numerical representations of text meaning), and stores them locally. When you ask a question, the app searches for relevant documents and uses an LLM to generate answers.

_Pros:_
* Supports various document formats and ensures data privacy.
* Provides scripts for data ingestion, embedding creation, and storage.
* Can be run locally by cloning the full repository.
* A simplified version with user-friendly instructions is available.
* Offers essential features for querying your own documents in the terminal.

_Cons:_
* Not intended for production use, as it may run slowly.
* Small model options may perform sluggishly on certain hardware configurations.
* Speed improvements may be expected as these projects develop further.
<br><br>

***

**More ways to run a local LLM:**<br>
There are several ways to run large language models (LLMs) locally, offering varying levels of setup complexity and options for models. Here are some additional methods:

_LocalGPT:_
* A PrivateGPT spinoff with more model options.
* Detailed instructions and code walk-through videos.
* May run slowly on a CPU alone.

_LM Studio:_
* User-friendly interface for running chats.
* Requires knowledge of model selection.
* Some issues with model downloads.
* Can serve as a drop-in replacement for the OpenAI API.
* Throws an unverified app warning on Windows.
* Code not available on GitHub.

_Hugging Face:_
* Platform for AI models, including LLMs.
* Allows downloading and running models directly.
* Not all models include download options.
* Offers documentation on installing and running models locally.

_LangChain:_
* A framework for generative AI applications.
* Requires coding skills within the LangChain ecosystem.
* Documentation available for running local models using Hugging Face Local Pipelines, Titan Takeoff, and OpenLLM.
* OpenLLM is a robust platform for deploying LLM-based applications into production.

_Cautions:_
* Performance may vary, and some options may run slowly on certain hardware.
* Model selection and setup complexity may be challenging for beginners.
* Some platforms may not have a robust community or extensive documentation.
* Installation warnings or unverified apps on certain platforms may raise security concerns.
<br><br>

***

### _Conclusion:_<br>
Running an LLM locally ensures your data isn't handled by external applications, thus ensuring privacy to the full extent. A common issue with open source LLMs is their processing limitations as for most LLMs may require 16GB of RAM to run smoothly, thus it is dependent on your hardware; though the tools to acquire open source LLMs is surprisingly simple. Local models may not be as accurate as some online options, but they offer valuable insights into how LLMs work and their limitations. Open source models are expected to improve, potentially closing the gap with commercial counterparts. With this, it can provide insight on where to navigate future LLMs frameworks. 