[![LeetCode](lc.png?v=2)](https://leetcode.com/u/Amortal/)

## [My GitHub Repositories](https://github.com/nayanananto?tab=repositories) &nbsp;·&nbsp; [LeetCode](https://leetcode.com/u/Amortal) &nbsp;·&nbsp; [LinkedIn](https://linkedin.com/in/ananto-nayan) &nbsp;·&nbsp; [Technical Writing](https://anayan.pythonanywhere.com/)


---

### Education

**BSc in Computer Science and Engineering** · May 2022 – August 2026  
Ahsanullah University of Science and Technology, Dhaka, Bangladesh · **CGPA: 3.82/4.00**

### Research interests

`Natural Language Processing` `Large Language Models` `Retrieval-Augmented Generation`  
`Multi-Agent LLM Systems` `Vector Embeddings` `Compressed Semantic Representations`

---

### Research experience

#### Does Quantization Change What Agreement Means? A Paired Audit of Homogeneous LLM Panels

**Sole author · UncertaiNLP workshop at EMNLP 2026** · [Paper](https://aclanthology.org/2026.uncertainlp-main.37.pdf) · [Code](https://github.com/nayanananto/quantization-and-agreement-of-llm-models)

Can we trust an answer more when a language model gives it repeatedly? I compared Qwen and Phi at FP16 and 4-bit NF4 precision using Hugging Face Transformers and bitsandbytes. On GSM8K, quantization made agreement less useful for selecting correct answers. It did not consistently make all responses converge on the same wrong answer.

#### Interpretable Semantic Wind-Regime Forecasting with a Controlled Human-in-the-Loop Layer

**Undergraduate thesis · First author** · [Thesis](https://drive.google.com/file/d/14Z7DFzcl1Jl8SS4A0Uzup_tS-cf64F6V/view?usp=sharing) · [Code](https://github.com/nayanananto/wind-thesis-code) · [Live demo](https://wind-phase-review-demo.onrender.com/)

Our system groups real-time wind observations into patterns and predicts how they may change. Users can ask questions about a forecast and compare it with similar conditions in the past.

**My contribution:** I designed the architecture, used PCA to compress wind data, grouped patterns with k-means, and evaluated LSTM autoencoder embeddings. I built the interactive application in Python and FastAPI. LangGraph routes requests to tools and keeps track of follow-up questions. LangChain uses forecasts and retrieved observations to ground the LLM’s answers. I deployed the application with Docker.

#### Set-Valued Routing for Language Model Agent Systems: A WildChat Benchmark and Cost-Aware Evaluation

**First author · arXiv preprint** · [Paper](https://arxiv.org/abs/2606.28925) · [Code](https://github.com/nayanananto/multi-agent-routing)

We compared semantic retrieval, supervised classifiers, a fine-tuned MPNet encoder, and zero-shot LLM routing across 12 agents and 3,000 WildChat prompts. We measured selection accuracy, latency, and cost. Training on the fixed set of agents improved routing quality.

**My contribution:** I led the routing design and encoder development, contributing about 80% of the work. I treated agent selection as a multi-label prediction task and fine-tuned MPNet with a separate classification head for each agent. The router encodes each prompt, scores agents with a sigmoid function, and selects those whose scores meet the threshold.

### Conference participation

I attended **EMNLP 2026** and presented my paper on quantization and response agreement at the Uncertainty-Aware NLP (UncertaiNLP) workshop.

---

### Projects

#### [Multi-Agent Chess AI](https://github.com/nayanananto/Multi-Agent-Chess-AI)

I built a Python system in which GPT-4o mini agents look for chess tactics such as forks, pins, discovered attacks, and mating threats. They review one another’s suggestions and combine their preferences to choose a move.

#### [Autonomous Phishing URL Detection Using Character-Level Transformer Encoding, Self-Supervised Contrastive Pretraining, and Deep Reinforcement Learning](https://github.com/nayanananto/phishing-detection-transformer-dqn)

Our team built a phishing detector that learns character patterns in URLs, compresses them with an autoencoder, and classifies them with a Deep Q-Network (DQN). We evaluated it using accuracy, precision, recall, F1, ROC-AUC, and a confusion matrix.

**My contribution:** I implemented the Transformer with token and positional embeddings and used contrastive pretraining on unlabeled URLs. I also built the DQN training loop with experience replay and target network updates, then integrated both components with the team.

#### [ForkOS: AI Agent for Application Performance Optimization on Linux](https://github.com/nayanananto/forkos)

I developed an LLM agent that uses MCP tools and RAG to find relevant documentation, adjust application settings and Linux resource controls, and measure the effects on CPU usage, memory use, and application performance.

---

### Honors & achievements

- **Dean’s Honor List** · Ahsanullah University of Science and Technology
- **Merit scholarships** · I received tuition waivers for four semesters, twice for ranking in the top 5% of my cohort and twice for ranking in the top 10%.
- **[Competitive programming](https://leetcode.com/u/Amortal/)** · I solved about 1,000 LeetCode problems and reached the top 8% in contest rating.

### Technical skills

| Area | Languages, tools & techniques |
| :--- | :--- |
| Programming & OOP | Data structures and algorithms, Python (uv, pip, Anaconda), TypeScript, JavaScript, C, C++, C#, Java, Dart |
| Modeling & data | PyTorch, TensorFlow/Keras, scikit-learn, NumPy, pandas |
| Distributed processing | MapReduce, PySpark, Hadoop |
| LLMs & RAG | LangChain, LangGraph, LlamaIndex, Claude Agent SDK, OpenAI API, Hugging Face Transformers |
| Embeddings & retrieval | Sentence Transformers, Chroma, FAISS |
| Agent configuration | Context, memory, skills, scope, commands |
| Web & APIs | Flask, FastAPI, Uvicorn, Pydantic, SQLAlchemy, ASP.NET Core |
| Tools & platforms | Git, Codex, Jupyter Notebook, Docker, VS Code |

### Leadership & collaboration

I led my undergraduate thesis team, planned the research, divided tasks, reviewed results with teammates, and brought our work together in the final thesis. I also led teams of three to four on projects in machine learning, deep learning, big data, cybersecurity, and software engineering.
