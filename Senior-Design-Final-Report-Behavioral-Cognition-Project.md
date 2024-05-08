The Team:   
Deep Bhakta, Yizhang Cao, Iris Ha, Erick Agustin Herrera, Shant Hovagimian, Daniel Ontiveros, Jorge Pena, Arturo Rodriguez, David Santini, Izeth Torres   


Advisors/ Liaisons:   
John Tran

## Introduction
### Background
Behavioral Cognition is a startup company that wants to solve one problem. That is the large amount of time to research, learn and use large language models (LLMs). To do this a language processing toolkit (lp-toolkit) was created. lp-toolkit makes it easy for developers to have little to no knowledge of LLMs to use them for their projects. 

In the rapidly evolving field of AI, accessing and utilizing language models efficiently is a significant hurdle for many developers. Our startup, Behavioral Cognition, was founded to address this challenge, making cutting-edge AI technology accessible to a broader audience without the prerequisite deep technical knowledge

### Design Principles
The main phrase for this project is “zero to hero” going from nothing to having a fully functioning project. lp-toolkit has a few requirements for this project. First is to be easily installed and executed in one command. Users using lp-toolkit don't need to read the documentation of the LLM to use it, they woulOur design philosophy centers around user-centric simplicity. We aim to create a toolkit that is not only easy to deploy but also intuitive to use, with straightforward commands and minimal setup required. 

### Design Benefits
By using lp-toolkit users and developers can save time on reading documentations of different LLMs and just focus on what they want to create using the LLMs.   
The lp-toolkit offers unparalleled ease of use, dramatically decreasing the time and effort typically required to implement language models. By abstracting the complexity of these models, we enable users to rapidly prototype and iterate on AI-driven applications
### Results
The product created in this project is a chat box showcasing 2 LLMs implemented. Users can select the LLM they wish to respond to their query and receive a response after clicking send. The Behavioral Cognition project aims to revolutionize the way developers interact with language models, reducing the learning curve significantly. Our toolkit, lp-toolkit, simplifies the integration of complex language models into software projects, enabling developers to focus on creating solutions rather than navigating technical complexities.
The implementation of two distinct LLMs within our chatbox interface allows users to experience real-time interaction with AI, providing immediate feedback and responses to their queries. This practical demonstration highlights the toolkit's effectiveness and user-friendly design.


## Related Works and Technology
Several platforms and tools offer similar functionalities; however, our lp-toolkit differentiates itself by focusing on ease of use and rapid deployment. Notable competitors include Google's AI platform and OpenAI's GPT-3, which while powerful, require more extensive setup and deeper technical knowledge.


### Existing Solutions
Current solutions in the market often necessitate a steep learning curve and extensive documentation review. Our toolkit contrasts sharply by offering a more streamlined, accessible approach. 

### Implemented Techniques
We have integrated Docker for containerization, ensuring that our application components are easily portable and consistent across different environments. Additionally, the use of FastAPI for creating RESTful services in our backend enhances the scalability and maintainability of the toolkit.


## System Architecture
### Architecture
![image](https://github.com/pcwerk/lp-toolkit/assets/64550798/27ee8afd-8fd3-4eaf-a567-1c24570ad24b)

When the user inputs a query into the chat box, it is sent over from the cloud to a proxy which directs it to the frontend, backend, or langchain. The frontend is what the user sees in their browser and it is written in html, CSS, and JavaScript. The backend is connected to the frontend, MongoDB, and connects to langchain through an API call. The langchain container has the vectorizer and langchain. The vectorizer rates user queries on a scale of 0-1 based on the importance of the word; it converts text into a numerical representation. Langchain digests information and returns generative text.
Our architecture is designed for scalability and efficiency, with each component—the frontend, backend, and Langchain—operating within its own Docker container. This isolation enhances security and allows individual components to be updated without downtime

### Implementation
Our team started this project by creating the frontend,  backend, and mongoDB and putting them into their own separate containers using Docker. From there research into LLMs that could be implemented and creating the langchain folder. The langchain folder in our project would hold the vectorizer and langchain. Additional containers are made for each LLM that is implemented such as hugging face.
The project kicked off with the basic setup of Docker containers, followed by the integration of MongoDB for database management and Node.js for the backend logic. The Langchain component was developed to handle the processing and analysis of natural language data, using pre-trained models from Hugging Face for enhanced AI capabilities.

## Results and Conclusion
### Results
The team has made lp toolkit and demonstrates the uses using a chatbox. The chatbox can switch between the implemented LLMs by clicking on the picture of the LLM. Although there is not enough time a basic vectorizer has been developed, but is not ready to be implemented just yet. One initial goal was to implement 3 LLMs; ChatGPT, hugging face, and llama. Unfortunately after much research and trial and error llama was not able to be implemented. This is due to the lack of documentation about llama.   
While we successfully implemented ChatGPT and Hugging Face models, the challenge with Llama highlighted the need for better documentation and community support for emerging technologies. Going forward, we plan to expand our toolkit's capabilities and refine the vectorizer for superior document processing.

### Future Steps
Implementing the vectorizer into lp-toolkit to process documents and better train the implemented LLMs. As of now they give good answers but are not always accurate.   
The next phase of development will focus on enhancing the vectorizer's functionality, improving the accuracy of responses from the LLMs, and expanding the toolkit to include more diverse models. We will also explore partnerships with educational institutions to foster an ecosystem around our toolkit.

## References
1. Python Programming Language:
   * Python Software Foundation. (2022). Python 3.9.1 Documentation. Retrieved from[ https://docs.python.org/3/](https://docs.python.org/3/)
   * This documentation provides comprehensive information about Python, including tutorials and library references essential for software development.
1. OpenAI and ChatGPT:
	* OpenAI. (2021). ChatGPT: Optimizing Language Models for Dialogue. Retrieved from[ https://www.openai.com/chatgpt](https://www.openai.com/chatgpt)
1. LangChain:
   * LangChain Documentation. (2023). LangChain Library. Retrieved from https://langchain.com/docs
   * Official documentation providing guidelines on how to integrate and utilize LangChain for building applications powered by language models.
1. MongoDB Database:
   * MongoDB, Inc. (2023). MongoDB Documentation. Retrieved from[ https://docs.mongodb.com/](https://docs.mongodb.com/)
   * Essential guides and API references for MongoDB, a NoSQL database, detailing its operations, query language, and deployment strategies.
1. Machine Learning and Natural Language Processing:
   * Goodfellow, I., Bengio, Y., & Courville, A. (2016). Deep Learning. MIT Press.
   * Comprehensive textbook covering aspects of deep learning, with a focus on how it is applied in machine learning and natural language processing.
1. Docker and Containerization:
   * Docker Inc. (2023). Docker Documentation. Retrieved from https://docs.docker.com/
   * Provides detailed instructions and tutorials on how to use Docker, including containerization basics, Dockerfiles, and Docker Compose configurations.
1. Large Language Models (LLMs):
   * Radford, A., et al. (2019). Language Models are Unsupervised Multitask Learners. OpenAI Blog.
   * A pivotal paper by OpenAI that details the development of GPT-2, explaining the underlying technology of large language models.
1. Deployment and Scalability:
   * Brownlee, J. (2020). Scalable Machine Learning in Production with Python. Machine Learning Mastery.
   * Discusses best practices for deploying machine learning models at scale, focusing on Python-based tools and techniques.
1. APIs for Machine Learning:
   * Hugging Face. (2023). Transformers: State-of-the-art Natural Language Processing for TensorFlow 2.0 and PyTorch. Retrieved from https://huggingface.co/transformers/
   * Documentation and tutorials for using the Hugging Face Transformers library, which provides a comprehensive suite of pre-trained models for natural language processing tasks.

