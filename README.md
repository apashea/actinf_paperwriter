# actinf_paperwriter
Legacy code from a September 2024 project to integrate LLMs and RL/POMDPs into a simple agentic workflow to generate scientific papers using the OpenAI API, for testing human-interpreted information hallucination/fabrication from LLM models.

This project began as an approach to combining LLMs with partially observable decision-making processes (POMDPs with the `pymdp` library) with a soft actor-critic framework whereby LLMs sequentially write and update sections of a scientific paper. The decision-making process guides which section of the paper should be revised next self-review, where reward and exploration are guided by self-review of the sections individually and as part of th overall paper. 
I abandoned this project in part because LLMs, as is known today, are overconfident in their subjective evaluations and limited to their own context. At the time, OpenAI offered the most advanced models yet none involved real-time search and thus the workflow relied on whatever knowledge/text artifacts were baked into the LLM. 

Integration of LLMs with RL--as well as with internet search and paper database APIs--has grown since, and various alternative flows and pipelines could be implemented along with other directions I conceived along the way. 
