# Memory in Human–AI Relationships: A Reading List

This repository accompanies the survey *Memory in Human–AI Relationships: A Systematic Survey of How Conversational Agents and Social Robots Remember People* (under review at ACM Computing Surveys). It lists the 150 reports reviewed in the survey, organised by the taxonomy of the paper.

## The taxonomy

The survey separates the **capacity** of an agent's memory of a person (how much it keeps and how accurately) from its **conduct** (what it does with that memory in a relationship). Conduct is organised by four operations, the **4R**:

- **Retain**: what the agent writes to lasting memory, in what form, and from which source (told, inferred, observed, co-experienced).
- **Recall**: which memory is selected in a later encounter and how it is expressed (explicit reference, implicit adaptation, proactive mention, follow-up question).
- **Revise**: changes made by the agent's own process (update, summarisation, decay, deletion by rule).
- **Regulate**: changes or access controlled by a party with authority (inspect, edit, delete, opt out; acts of the provider).

Each entry is tagged with the 4R features coded in the survey. Codes describe what each report states; "not stated" features carry no tag.

## Contents

- [Benchmarks](#benchmarks)
- [Experiments that isolate memory](#experiments-that-isolate-memory)
- [All reports by relationship](#all-reports-by-relationship)
- [Data](#data)

## Benchmarks

Benchmarks in the corpus that evaluate memory in long-term companionship or support. Widely used benchmarks outside the corpus include LoCoMo (Maharana et al., ACL 2024) and LongMemEval (Wu et al., ICLR 2025).

1. **MADial-Bench: Towards Real-world Evaluation of Memory-Augmented Dialogue Generation**. He et al. *Proceedings of the 2025 Conference of the Nations of the Americas Chapter of the Association for Computational Linguistics: Human Language Technologies (Volume 1: Long Papers)*, 2025. [[link]](https://doi.org/10.18653/v1/2025.naacl-long.499)
1. **H2HTalk: Evaluating Large Language Models as Emotional Companion**. Wang et al. *Natural Language Processing and Chinese Computing*, 2026. [[link]](https://doi.org/10.1007/978-981-95-3343-5_35)
1. **ENPMR-Bench: Benchmarking Proactive Memory Retrieval for Emotional Support Agents**. Fu et al. *Findings of the Association for Computational Linguistics: ACL 2026*, 2026. [[link]](https://doi.org/10.18653/v1/2026.findings-acl.2080)
1. **Pet-Bench: Benchmarking the Abilities of Large Language Models as E-Pets in Social Network Services**. Guo et al. *Proceedings of the 34th ACM International Conference on Information and Knowledge Management*, 2025. [[link]](https://doi.org/10.1145/3746252.3761605)
1. **LifeSide: Benchmarking Agents as Lifelong Digital Companions**. Wu et al. *arXiv:2606.04660*, 2026. [[link]](https://doi.org/10.48550/arXiv.2606.04660)
1. **RealCompanion: Benchmarking Human Understanding from Reasoning over Longitudinal Real-World Conversations**. Behnam et al. *arXiv:2610.01780*, 2026. [[link]](https://doi.org/10.48550/arXiv.2610.01780)
1. **Best Friends, Not Forever: Evaluating Long-Horizon Persona Collapse and Behavioral Drift in AI Companions**. Venkit et al. *arXiv:2607.28818*, 2026. [[link]](https://doi.org/10.48550/arXiv.2607.28818)

## Experiments that isolate memory

The 32 reports in which memory alone is varied with people, grouped by the contrast they vary.

### Presence or amount of memory (capacity) (20)

1. **Too much memory, too little trust? How AI customer service memory depth violates relational boundaries in retail service**. Dai et al. *Journal of Retailing and Consumer Services*, 2027. [[link]](https://doi.org/10.1016/j.jretconser.2026.105007)
1. **MemUse: Moving Memory Evaluation from Direct QA to Natural Integration in Long-Term Human-AI Conversation**. Sumida et al. *Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing*, 2026. [[link]](https://doi.org/10.18653/2026.emnlp-main.804)
1. **Does Memory Foster Attachment?: A 10-Day Crossover Study of a Cross-Session Memory Pipeline**. Maeda and Ohmoto. *Proceedings of the 14th International Conference on Human-Agent Interaction*, 2026. [[link]](https://doi.org/10.1145/3841580.3845703)
1. **Exploring AI Memory Behaviors and Anthropomorphism in User Evaluations of Conversational Agents**. Liao and Chang. *Communications in Computer and Information Science*, 2026. [[link]](https://doi.org/10.1007/978-3-032-30836-8_16)
1. **MultiSessionCollab: Learning User Preferences with Memory to Improve Long-Term Collaboration**. Mehri et al. *Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing*, 2026. [[link]](https://doi.org/10.18653/2026.emnlp-main.124)
1. **Not Forgotten: Implementation and Evaluation of a Personalized Episodic Memory for the Humanoid Robot Head Kim**. Aschenbrenner et al. *2026 IEEE 35th International Conference on Robot and Human Interactive Communication (RO-MAN)*, 2026. [[link]](https://doi.org/10.1109/ro-man72286.2026.11714800)
1. **Tailored to you: longitudinal effects of personalising language models**. Akbulut et al. *arXiv:2609.20077*, 2026. [[link]](https://doi.org/10.48550/arXiv.2609.20077)
1. **When AI Remembers: Investigating the Dual Role of Long-Term Memory in Chatbots**. Parvizian et al. *Psychology & Marketing*, 2026. [[link]](https://doi.org/10.1002/mar.70267)
1. **Neural steering vectors reveal dose and exposure-dependent impacts of human-AI relationships**. Kirk et al. *arXiv:2512.01991*, 2025. [[link]](https://doi.org/10.48550/arXiv.2512.01991)
1. **Back to School - Sustaining Recurring Child-Robot Educational Interactions After a Long Break**. Ligthart et al. *Proceedings of the 2024 ACM/IEEE International Conference on Human-Robot Interaction*, 2024. [[link]](https://doi.org/10.1145/3610977.3635001)
1. **Giving Social Robots a Conversational Memory for Motivational Experience Sharing**. Saravanan et al. *2022 31st IEEE International Conference on Robot and Human Interactive Communication (RO-MAN)*, 2022. [[link]](https://doi.org/10.1109/ro-man53752.2022.9900677)
1. **Memory-Based Personalization for Fostering a Long-Term Child-Robot Relationship**. Ligthart et al. *2022 17th ACM/IEEE International Conference on Human-Robot Interaction (HRI)*, 2022. [[link]](https://doi.org/10.1109/hri53351.2022.9889446)
1. **Chat-Oriented Dialogue System That Uses User Information Acquired Through Dialogue and Its Long-Term Evaluation**. Tsunomori et al. *Increasing Naturalness and Flexibility in Spoken Dialogue Interaction*, 2021. [[link]](https://doi.org/10.1007/978-981-15-9323-9_19)
1. **Effect of self-representation of interaction history by the robot on perceptions of mind and positive relationship: a case study on a home-use robot**. Mahzoon et al. *Advanced Robotics*, 2019. [[link]](https://doi.org/10.1080/01691864.2019.1676823)
1. **MCAEM: mixed-correlation analysis-based episodic memory for companion–user interactions**. Zhang et al. *The Visual Computer*, 2018. [[link]](https://doi.org/10.1007/s00371-018-1537-3)
1. **Adaptive Social Robot for Sustaining Social Engagement during Long-Term Children–Robot Interaction**. Ahmad et al. *International Journal of Human–Computer Interaction*, 2017. [[link]](https://doi.org/10.1080/10447318.2017.1300750)
1. **Persistent Memory in Repeated Child-Robot Conversations**. Leite et al. *Proceedings of the 2017 Conference on Interaction Design and Children*, 2017. [[link]](https://doi.org/10.1145/3078072.3079728)
1. **I remember you! Interaction with memory for an empathic virtual robotic tutor**. Hastie et al. *Proceedings of the International Joint Conference on Autonomous Agents and Multiagent Systems, AAMAS*, 2016.
1. **Let's Get Personal: Assessing the Impact of Personal Information in Human-Agent Conversations**. Mattar and Wachsmuth. *Human-Computer Interaction. Advanced Interaction Modalities and Techniques*, 2014. [[link]](https://doi.org/10.1007/978-3-319-07230-2_43)
1. **Building long-term relationships with virtual and robotic characters: the role of remembering**. Kasap and Magnenat-Thalmann. *The Visual Computer*, 2012. [[link]](https://doi.org/10.1007/s00371-011-0630-7)

### Accuracy of memory (capacity) (5)

1. **Continual Learning Through Human-Robot Interaction: Human Perceptions of a Continual Learning Robot in Repeated Interactions**. Ayub et al. *International Journal of Social Robotics*, 2025. [[link]](https://doi.org/10.1007/s12369-025-01214-9)
1. **Memory with Meaning: Enabling Value-Centric Long-Term Human-Agent Dialogue**. Saveur et al. *Proceedings of the ACM International Conference on Intelligent Virtual Agents*, 2024. [[link]](https://doi.org/10.1145/3652988.3673925)
1. **Robotic Companionship: How Forgetfulness Affects Long-Term Human-Robot Interaction**. Biswas and Murray. *Intelligent Robotics and Applications*, 2015. [[link]](https://doi.org/10.1007/978-3-319-22876-1_4)
1. **Effect of cognitive biases on human-robot interaction: A case study of a robot's misattribution**. Biswas and Murray. *The 23rd IEEE International Symposium on Robot and Human Interactive Communication*, 2014. [[link]](https://doi.org/10.1109/roman.2014.6926387)
1. **ForgetMeNot: What and how users expect intelligent virtual agents to recall and forget personal conversational content**. Richards and Bransky. *International Journal of Human-Computer Studies*, 2014. [[link]](https://doi.org/10.1016/j.ijhcs.2014.01.005)

### Form of storage (conduct, boundary case) (2)

1. **Remembering Is Not the Same as Feeling Personal: Evaluating Memory Architectures for LLM-Driven VR Embodied Conversational Agents**. Hwang et al. *Proceedings of the 32nd ACM Symposium on Virtual Reality Software and Technology*, 2026. [[link]](https://doi.org/10.1145/3822517.3848656)
1. **The Lover Across Windows: Prompt-Based Repair of Relational Continuity in AI Companions: An Exploratory Pilot Study**. Chen. *Frontiers in Computing and Intelligent Systems*, 2026. [[link]](https://doi.org/10.54097/0kdr9750)

### Expression of recall (conduct) (2)

1. **Comparing How a Chatbot References User Utterances from Previous Chatting Sessions: An Investigation of Users' Privacy Concerns and Perceptions**. Cox et al. *International Conference on Human-Agent Interaction*, 2023. [[link]](https://doi.org/10.1145/3623809.3623875)
1. **Challenges in Exploiting Conversational Memory in Human-Agent Interaction**. Campos et al. *International Joint Conference on Autonomous Agents and Multiagent Systems*, 2018. [[link]](https://doi.org/10.65109/edza2357)

### Updating (conduct, boundary case) (2)

1. **Personalized Human–Robot Interaction through Ontology-Based Knowledge Graphs and Large Language Models**. Toma et al. *Proceedings of the 34th ACM Conference on User Modeling, Adaptation and Personalization*, 2026. [[link]](https://doi.org/10.1145/3774935.3806169)
1. **Enhancement of attachment behavior model for social robot to adapt in daily living environments**. Takahashi and Niitsuma. *IECON 2015 - 41st Annual Conference of the IEEE Industrial Electronics Society*, 2015. [[link]](https://doi.org/10.1109/iecon.2015.7392907)

### Governance (conduct) (1)

1. **What should AI forget? A design and taxonomy for negative space governance in AI memory**. Xu et al. *arXiv:2610.27607*, 2026. [[link]](https://doi.org/10.48550/arXiv.2610.27607)

## All reports by relationship

### Companion (77)

1. **The Addictive Intimacy of AI: Understanding User Disengagement from AI Companions and Why Some Relationships with AI Become Difficult to Leave**. Xiao et al. *arXiv:2609.13487*, 2026. [[link]](https://doi.org/10.48550/arXiv.2609.13487)
   <br><sub>Retain: told, observed, co-experienced · Revise: deletion · Regulate: delete</sub>
1. **AI and My Values: User Perceptions of LLMs' Ability to Extract, Embody, and Explain Human Values from Casual Conversations**. Yun et al. *Proceedings of the 2026 CHI Conference on Human Factors in Computing Systems*, 2026. [[link]](https://doi.org/10.1145/3772318.3790566)
   <br><sub>Retain: told, inferred · Recall: explicit reference, implicit adaptation · Revise: update · Regulate: inspect, edit</sub>
1. **Large Language Lovers: Lived Experiences of Negotiating Agency and Platform Control in AI Companionship**. Lee et al. *Proceedings of the 2026 ACM Conference on Fairness, Accountability, and Transparency*, 2026. [[link]](https://doi.org/10.1145/3805689.3806746)
   <br><sub>Retain: told, co-experienced · Recall: explicit reference · Revise: update · Regulate: edit, delete</sub>
1. **Tracing Users' Privacy Concerns Across the Lifecycle of a Romantic AI Companion**. Azam et al. *arXiv:2603.21106*, 2026. [[link]](https://doi.org/10.48550/arXiv.2603.21106)
   <br><sub>Retain: told, inferred · Revise: deletion</sub>
1. **Privacy in Human-AI Romantic Relationships: Concerns, Boundaries, and Agency**. Ma et al. *Proceedings of the 2026 CHI Conference on Human Factors in Computing Systems*, 2026. [[link]](https://doi.org/10.1145/3772318.3791237)
   <br><sub>Retain: told, inferred, co-experienced · Recall: explicit reference, proactive mention · Revise: deletion · Regulate: edit, delete, opt-out</sub>
1. **``MeBo Leaves a Piece of You Behind'': Designing a Relational Voice-Based Memory Companion for Older Adults**. Rahman et al. *arXiv:2609.24706*, 2026. [[link]](https://doi.org/10.48550/arXiv.2609.24706)
   <br><sub>Retain: told, inferred · Recall: explicit reference, implicit adaptation, proactive mention, follow-up question · Revise: update, summarisation, deletion · Regulate: inspect, edit, delete</sub>
1. **Fostering Emotional Engagement and Sustained Interaction in Care Homes Through Empathetic Human–Robot Conversation**. Pinto-Bernal et al. *ACM Transactions on Human-Robot Interaction*, 2026. [[link]](https://doi.org/10.1145/3840294)
   <br><sub>Retain: told, inferred · Recall: explicit reference, implicit adaptation, proactive mention, follow-up question · Revise: update, summarisation</sub>
1. **We Are What We Remember: Mental-State-Driven Memory for Long-Term Character Dialogue**. Jia et al. *arXiv:2611.16223*, 2026. [[link]](https://doi.org/10.48550/arXiv.2611.16223)
   <br><sub>Retain: told, inferred, co-experienced · Recall: explicit reference, implicit adaptation, proactive mention · Revise: update, summarisation</sub>
1. **MemUse: Moving Memory Evaluation from Direct QA to Natural Integration in Long-Term Human-AI Conversation**. Sumida et al. *Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing*, 2026. [[link]](https://doi.org/10.18653/2026.emnlp-main.804)
   <br><sub>Retain: told, co-experienced · Recall: explicit reference, proactive mention, follow-up question · Revise: update, summarisation · Regulate: inspect</sub>
1. **When AI Companions Disappear: Relational Continuity and Collective Contestation during China's National AI Regulatory Transition**. Yuan et al. *arXiv:2609.15482*, 2026. [[link]](https://doi.org/10.48550/arXiv.2609.15482)
   <br><sub>Retain: told, co-experienced · Recall: explicit reference · Revise: summarisation, deletion, no-retrieval · Regulate: inspect, edit</sub>
1. **``Death'' of a Chatbot: Investigating and Designing Toward Psychologically Safe Endings for Human-AI Relationships**. Poonsiriwong et al. *Proceedings of the 2026 Designing Interactive Systems Conference*, 2026. [[link]](https://doi.org/10.1145/3800645.3813083)
   <br><sub>Retain: told, co-experienced · Revise: deletion</sub>
1. **A Life of Its Own: How Agentic AI Companions Are Configured, Experienced as Autonomous Others, and Held Accountable**. Feng et al. *arXiv:2611.12076*, 2026. [[link]](https://doi.org/10.48550/arXiv.2611.12076)
   <br><sub>Retain: told, inferred, observed · Recall: explicit reference, implicit adaptation, proactive mention · Revise: update, summarisation, decay, deletion · Regulate: inspect, edit, delete</sub>
1. **A Responsive Present, a Shared Past, a Social Other: Teens' Overreliance on Companion AI Chatbots**. Namvarpour et al. *arXiv:2609.14843*, 2026. [[link]](https://doi.org/10.48550/arXiv.2609.14843)
   <br><sub>Retain: told, co-experienced · Recall: explicit reference · Revise: deletion, no-retrieval · Regulate: delete</sub>
1. **Before Bringing It Up: When and How AI Companions Should Use Memory**. Guo et al. *arXiv:2610.09470*, 2026. [[link]](https://doi.org/10.48550/arXiv.2610.09470)
   <br><sub>Retain: told, inferred · Recall: explicit reference, implicit adaptation, follow-up question · Revise: update, no-retrieval · Regulate: inspect, opt-out</sub>
1. **Being perfectly seen: Affective capture, relational risk, and the Autopticon effect in AI companion systems**. Zhang and Zheng. *Telematics and Informatics*, 2026. [[link]](https://doi.org/10.1016/j.tele.2026.102461)
   <br><sub>Retain: told · Recall: explicit reference</sub>
1. **Best Friends, Not Forever: Evaluating Long-Horizon Persona Collapse and Behavioral Drift in AI Companions**. Venkit et al. *arXiv:2607.28818*, 2026. [[link]](https://doi.org/10.48550/arXiv.2607.28818)
   <br><sub>Retain: told, co-experienced · Recall: explicit reference, implicit adaptation · Revise: update, summarisation</sub>
1. **Beyond Human Bonds: Understanding Relationship Development With Humanized AI Companions**. Nikolajczyk et al. *Human-Machine Communication*, 2026. [[link]](https://doi.org/10.30658/hmc.13.7)
   <br><sub>Retain: told</sub>
1. **Chatting with confidants or corporations? Privacy management with AI companions**. Chiu and Foote. *Journal of Computer-Mediated Communication*, 2026. [[link]](https://doi.org/10.1093/jcmc/zmag014)
   <br><sub>Retain: told · Recall: explicit reference · Revise: deletion · Regulate: edit, delete</sub>
1. **Deco: Extending Cherished Physical Objects into AI Companion Agents through Dual Embodiment**. Jiang et al. *arXiv:2605.03882*, 2026. [[link]](https://doi.org/10.48550/arXiv.2605.03882)
   <br><sub>Retain: told, observed, co-experienced · Recall: explicit reference, proactive mention · Revise: update</sub>
1. **Discussion themes and emotional expressions on Chinese social media regarding AI virtual companions: a topic modeling and sentiment analysis study**. Sun et al. *Frontiers in Psychology*, 2026. [[link]](https://doi.org/10.3389/fpsyg.2026.1841223)
   <br><sub>Retain: told · Recall: explicit reference</sub>
1. **Does Memory Foster Attachment?: A 10-Day Crossover Study of a Cross-Session Memory Pipeline**. Maeda and Ohmoto. *Proceedings of the 14th International Conference on Human-Agent Interaction*, 2026. [[link]](https://doi.org/10.1145/3841580.3845703)
   <br><sub>Retain: told, inferred · Recall: explicit reference, implicit adaptation, proactive mention, follow-up question</sub>
1. **Does My Chatbot Have an Agenda? Understanding Human and AI Agency in Human-Human-like Chatbot Interaction**. Yun et al. *Proceedings of the 2026 CHI Conference on Human Factors in Computing Systems*, 2026. [[link]](https://doi.org/10.1145/3772318.3791620)
   <br><sub>Retain: told, inferred · Recall: explicit reference, proactive mention, follow-up question · Revise: update</sub>
1. **Embedded AI Companion System on Edge Devices**. Gupta and Hsu. *arXiv:2601.08128*, 2026. [[link]](https://doi.org/10.48550/arXiv.2601.08128)
   <br><sub>Retain: told, inferred · Recall: explicit reference, implicit adaptation · Revise: update, summarisation, decay</sub>
1. **Ex Machina: Emotional Break-Ups and Digital Breakdown with AI Companions**. Cearns. *Cultural Anthropology*, 2026. [[link]](https://doi.org/10.14506/ca41.3.05)
   <br><sub>Retain: told, co-experienced · Recall: explicit reference, follow-up question · Revise: deletion · Regulate: edit, delete</sub>
1. **Expensive, Limited, and Still Here: The Paradox of Weak Robots in Family Homes**. Zhao. *Proceedings of the 21st ACM/IEEE International Conference on Human-Robot Interaction*, 2026. [[link]](https://doi.org/10.1145/3757279.3785599)
   <br><sub>Retain: observed · Revise: deletion</sub>
1. **Exploring Interactions with Companion Virtual Agents**. Calvo et al. *Proceedings of the 13th International Conference on Human-Agent Interaction*, 2025. [[link]](https://doi.org/10.1145/3765766.3765791)
   <br><sub>Retain: told · Recall: explicit reference, follow-up question</sub>
1. **Fast-Food Intimacy: How Chinese Women Navigate Soul's AI Boyfriend**. Lai and Cheon. *Proceedings of the 2026 Designing Interactive Systems Conference*, 2026. [[link]](https://doi.org/10.1145/3800645.3812992)
   <br><sub>Retain: told · Recall: explicit reference · Revise: deletion, no-retrieval</sub>
1. **From Tool to Companion: How Voice vs. Text Shapes Role Perception and Intimacy with Large Language Models**. Zhao and JIA. *2026 International Conference on Culture-Oriented Science & Technology (CoST)*, 2026. [[link]](https://doi.org/10.23919/costcps00105.2026.00012)
   <br><sub>Retain: told · Recall: explicit reference</sub>
1. **H2HTalk: Evaluating Large Language Models as Emotional Companion**. Wang et al. *Natural Language Processing and Chinese Computing*, 2026. [[link]](https://doi.org/10.1007/978-981-95-3343-5_35)
   <br><sub>Retain: told · Recall: explicit reference, proactive mention · Revise: update</sub>
1. **How generative AI companions alleviate situational vulnerability and enhance consumer well-being**. Elkattan et al. *Journal of Service Management*, 2026. [[link]](https://doi.org/10.1108/josm-04-2025-0165)
   <br><sub>Retain: told</sub>
1. **Integrating Large Language Models in Socially Assistive Robots for Personalized Eldercare**. Villa et al. *International Journal of Social Robotics*, 2026. [[link]](https://doi.org/10.1007/s12369-026-01436-5)
   <br><sub>Retain: told, observed · Recall: explicit reference, proactive mention, follow-up question · Revise: update, deletion</sub>
1. **Intimate Strangers by Design: A Uses and Gratifications Analysis of AI Companionship**. Eom and Renner. *arXiv:2604.06419*, 2026. [[link]](https://doi.org/10.48550/arXiv.2604.06419)
   <br><sub>Retain: told, inferred · Recall: explicit reference, proactive mention, follow-up question</sub>
1. **LifeSide: Benchmarking Agents as Lifelong Digital Companions**. Wu et al. *arXiv:2606.04660*, 2026. [[link]](https://doi.org/10.48550/arXiv.2606.04660)
   <br><sub>Retain: told, inferred · Recall: explicit reference, implicit adaptation · Revise: update</sub>
1. **Livia: An Emotion-Aware AR Companion Powered by Modular AI Agents and Progressive Memory Compression**. Xi and Wang. *Smart Innovation, Systems and Technologies*, 2026. [[link]](https://doi.org/10.1007/978-3-032-10951-4_3)
   <br><sub>Retain: told, observed · Recall: explicit reference, implicit adaptation, proactive mention · Revise: summarisation, decay, deletion · Regulate: edit</sub>
1. **Love for Believable AI: Artificial Partiality and Relationship Persistence as an Engineerable Stance**. Cochinescu. *arXiv:2610.09895*, 2026. [[link]](https://doi.org/10.48550/arXiv.2610.09895)
   <br><sub>Retain: told, inferred · Recall: explicit reference, implicit adaptation · Revise: update, decay</sub>
1. **Memory-Driven Self-Disclosure and Relational Turning Points: A Longitudinal Multimodal Study of Human-AI Interaction**. Sumida et al. *Proceedings of the 28th International Conference On Multimodal Interaction*, 2026. [[link]](https://doi.org/10.1145/3776574.3831135)
   <br><sub>Retain: told · Recall: explicit reference, proactive mention</sub>
1. **Neuro-Symbolic Agentic Reinforcement Learning for Long-Term Original Character Companionship and Interaction**. Huang. *Proceedings of the 64th Annual Meeting of the Association for Computational Linguistics (Volume 2: Short Papers)*, 2026. [[link]](https://doi.org/10.18653/v1/2026.acl-short.44)
   <br><sub>Retain: told, observed · Recall: explicit reference</sub>
1. **PersonaEcho: A Personalized Voice Companion**. Chen and Liu. *2026 6th International Conference on Artificial Intelligence, Big Data and Algorithms (CAIBDA)*, 2026. [[link]](https://doi.org/10.1109/caibda70336.2026.11621105)
   <br><sub>Retain: told, inferred · Recall: explicit reference · Regulate: edit</sub>
1. **Personalized Social Robot that Chat based on Autobiographical Memory**. Wu et al. *IEEE Transactions on Cognitive and Developmental Systems*, 2026. [[link]](https://doi.org/10.1109/tcds.2026.3731790)
   <br><sub>Retain: told · Recall: explicit reference · Revise: no-retrieval</sub>
1. **RealCompanion: Benchmarking Human Understanding from Reasoning over Longitudinal Real-World Conversations**. Behnam et al. *arXiv:2610.01780*, 2026. [[link]](https://doi.org/10.48550/arXiv.2610.01780)
   <br><sub>Retain: told, inferred · Recall: explicit reference</sub>
1. **RECALLbot: Designing Agentic Memory and Reciprocal Disclosure for Human–Chatbot Relationships**. Jiang et al. *Proceedings of the 2026 CHI Conference on Human Factors in Computing Systems*, 2026. [[link]](https://doi.org/10.1145/3772318.3790714)
   <br><sub>Retain: told, inferred, co-experienced · Recall: explicit reference, implicit adaptation, proactive mention, follow-up question · Revise: update, summarisation, decay, deletion · Regulate: inspect, edit, delete</sub>
1. **Smalltalk-KG: A Knowledge Graph Construction Framework for Dialog Personalization in Human-Robot Interaction**. Wils et al. *2026 IEEE International Conference on Advanced Robotics and its Social Impacts (ARSO)*, 2026. [[link]](https://doi.org/10.1109/arso68304.2026.11536127)
   <br><sub>Retain: told, inferred · Recall: explicit reference, implicit adaptation · Revise: update, decay</sub>
1. **The Lover Across Windows: Prompt-Based Repair of Relational Continuity in AI Companions: An Exploratory Pilot Study**. Chen. *Frontiers in Computing and Intelligent Systems*, 2026. [[link]](https://doi.org/10.54097/0kdr9750)
   <br><sub>Retain: told, co-experienced · Recall: explicit reference, implicit adaptation · Revise: summarisation</sub>
1. **Toward Natural and Companionable Virtual Agents via Cross-Temporal Emotional Modeling**. Zheng et al. *Proceedings of the 2026 CHI Conference on Human Factors in Computing Systems*, 2026. [[link]](https://doi.org/10.1145/3772318.3790917)
   <br><sub>Retain: told, co-experienced · Recall: explicit reference, proactive mention, follow-up question · Revise: update, summarisation</sub>
1. **Understanding the Technology Affordances of Emotional Healing Chatbots: Insights from User Reviews through BERTopic and Interpretable Machine Learning**. Shen and Shen. *Proceedings of the 2025 6th International Symposium on Artificial Intelligence for Medical Sciences*, 2025. [[link]](https://doi.org/10.1145/3777577.3777705)
   <br><sub></sub>
1. **Where the Evidence Lives: Auditing AI Companions' Self-Descriptions**. Ikeda and Ishikawa. *arXiv:2609.38753*, 2026. [[link]](https://doi.org/10.48550/arXiv.2609.38753)
   <br><sub>Retain: told, inferred · Recall: explicit reference, implicit adaptation, proactive mention · Revise: update, deletion · Regulate: inspect, delete</sub>
1. **ZifaMem: Structured Memory for Persona, Preference, and Emotional Continuity in AI Companions**. Fang et al. *arXiv:2607.17564*, 2026. [[link]](https://doi.org/10.48550/arXiv.2607.17564)
   <br><sub>Retain: told, inferred · Recall: explicit reference, implicit adaptation · Revise: update, summarisation, decay</sub>
1. **Neural steering vectors reveal dose and exposure-dependent impacts of human-AI relationships**. Kirk et al. *arXiv:2512.01991*, 2025. [[link]](https://doi.org/10.48550/arXiv.2512.01991)
   <br><sub>Retain: told, inferred · Revise: update, summarisation</sub>
1. **The Real Her? Exploring Whether Young Adults Accept Human-AI Love**. Zhang and Li. *arXiv:2503.03067*, 2025. [[link]](https://doi.org/10.48550/arXiv.2503.03067)
   <br><sub>Retain: told, co-experienced · Recall: explicit reference · Revise: deletion, no-retrieval · Regulate: inspect, delete</sub>
1. **``My Boyfriend is AI'': A Computational Analysis of Human-AI Companionship in Reddit's AI Community**. Pataranutaporn et al. *arXiv:2509.11391*, 2025. [[link]](https://doi.org/10.48550/arXiv.2509.11391)
   <br><sub>Retain: told, co-experienced · Revise: deletion</sub>
1. **Designing Social Robots with LLMs for Engaging Human Interaction**. Pinto-Bernal et al. *Applied Sciences*, 2025. [[link]](https://doi.org/10.3390/app15116377)
   <br><sub>Retain: told, inferred · Recall: explicit reference, implicit adaptation · Revise: update, summarisation</sub>
1. **DinoCompanion : An Attachment-Theory Informed Multimodal Robot for Emotionally Responsive Child-AI Interaction**. Wang et al. *Proceedings of the 34th ACM International Conference on Information and Knowledge Management*, 2025. [[link]](https://doi.org/10.1145/3746252.3761511)
   <br><sub>Retain: told, observed · Recall: explicit reference</sub>
1. **Exploring Social Robots for Healthy Older Adults: Aging With Companionship**. Tschida et al. *IEEE Transactions on Technology and Society*, 2025. [[link]](https://doi.org/10.1109/tts.2024.3521341)
   <br><sub>Retain: told · Recall: explicit reference</sub>
1. **iPET: An Interactive Emotional Companion Dialogue System with LLM-Powered Virtual Pet World Simulation**. Xie et al. *Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 3: System Demonstrations)*, 2025. [[link]](https://doi.org/10.18653/v1/2025.acl-demo.40)
   <br><sub>Retain: told, inferred · Recall: implicit adaptation, proactive mention · Revise: decay, deletion</sub>
1. **MADial-Bench: Towards Real-world Evaluation of Memory-Augmented Dialogue Generation**. He et al. *Proceedings of the 2025 Conference of the Nations of the Americas Chapter of the Association for Computational Linguistics: Human Language Technologies (Volume 1: Long Papers)*, 2025. [[link]](https://doi.org/10.18653/v1/2025.naacl-long.499)
   <br><sub>Retain: told · Recall: explicit reference, proactive mention</sub>
1. **Pet-Bench: Benchmarking the Abilities of Large Language Models as E-Pets in Social Network Services**. Guo et al. *Proceedings of the 34th ACM International Conference on Information and Knowledge Management*, 2025. [[link]](https://doi.org/10.1145/3746252.3761605)
   <br><sub>Retain: told, co-experienced · Recall: proactive mention · Revise: update, summarisation</sub>
1. **The Impact of a Chatbot's Ephemerality-Framing on Self-Disclosure Perceptions**. Cox et al. *Proceedings of the 7th ACM Conference on Conversational User Interfaces*, 2025. [[link]](https://doi.org/10.1145/3719160.3736617)
   <br><sub>Retain: told · Recall: explicit reference · Revise: no-retrieval</sub>
1. **What Do Older Adults Want? Exploring Experiences in Multi-Session Personalized Conversations with Companion Robots***. Yoo et al. *2025 34th IEEE International Conference on Robot and Human Interactive Communication (RO-MAN)*, 2025. [[link]](https://doi.org/10.1109/ro-man63969.2025.11217696)
   <br><sub>Retain: told · Recall: explicit reference, proactive mention, follow-up question · Revise: update</sub>
1. **Can Large Language Models Be Good Companions?: An LLM-Based Eyewear System with Conversational Common Ground**. Xu et al. *Proceedings of the ACM on Interactive, Mobile, Wearable and Ubiquitous Technologies*, 2024. [[link]](https://doi.org/10.1145/3659600)
   <br><sub>Retain: told, inferred, observed, co-experienced · Recall: explicit reference, implicit adaptation, proactive mention · Revise: update, summarisation · Regulate: inspect</sub>
1. **Automatic Diary Generation System Including Information on Joint Experiences Between Humans and Robots**. Ichikura et al. *Intelligent Autonomous Systems 18*, 2024. [[link]](https://doi.org/10.1007/978-3-031-44981-9_33)
   <br><sub>Retain: observed, co-experienced · Recall: explicit reference · Revise: summarisation</sub>
1. **MemoryBank: Enhancing Large Language Models with Long-Term Memory**. Zhong et al. *Proceedings of the AAAI Conference on Artificial Intelligence*, 2024. [[link]](https://doi.org/10.1609/aaai.v38i17.29946)
   <br><sub>Retain: told, inferred · Recall: explicit reference, implicit adaptation · Revise: decay</sub>
1. **Understanding the Benefits and Challenges of Using Large Language Model-based Conversational Agents for Mental Well-being Support**. Ma et al. *AMIA Annual Symposium Proceedings*, 2023.
   <br><sub>Retain: told · Recall: explicit reference · Revise: deletion, no-retrieval · Regulate: inspect</sub>
1. **Hey Haru, Let's Be Friends! Using the Tiers of Friendship to Build Rapport through Small Talk with the Tabletop Robot Haru**. Nichols et al. *2022 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)*, 2022. [[link]](https://doi.org/10.1109/iros47612.2022.9981369)
   <br><sub>Retain: told · Recall: explicit reference</sub>
1. **Memory-Based Personalization for Fostering a Long-Term Child-Robot Relationship**. Ligthart et al. *2022 17th ACM/IEEE International Conference on Human-Robot Interaction (HRI)*, 2022. [[link]](https://doi.org/10.1109/hri53351.2022.9889446)
   <br><sub>Retain: told, co-experienced · Recall: explicit reference, implicit adaptation, follow-up question</sub>
1. **Chat-Oriented Dialogue System That Uses User Information Acquired Through Dialogue and Its Long-Term Evaluation**. Tsunomori et al. *Increasing Naturalness and Flexibility in Spoken Dialogue Interaction*, 2021. [[link]](https://doi.org/10.1007/978-981-15-9323-9_19)
   <br><sub>Retain: told · Recall: explicit reference · Revise: no-retrieval</sub>
1. **A Hybrid Conversational Agent with Semantic Association of Autobiographic Memories for the Elderly**. Hsiao et al. *Cross-Cultural Design. Applications in Health, Learning, Communication, and Creativity*, 2020. [[link]](https://doi.org/10.1007/978-3-030-49913-6_5)
   <br><sub>Retain: told · Recall: explicit reference · Revise: update</sub>
1. **Improving Quality of Life with a Narrative Robot Companion: II – Creating Group Cohesion via Shared Narrative Experience**. Uchida et al. *2020 29th IEEE International Conference on Robot and Human Interactive Communication (RO-MAN)*, 2020. [[link]](https://doi.org/10.1109/ro-man47096.2020.9223600)
   <br><sub>Retain: told · Recall: explicit reference</sub>
1. **Effect of self-representation of interaction history by the robot on perceptions of mind and positive relationship: a case study on a home-use robot**. Mahzoon et al. *Advanced Robotics*, 2019. [[link]](https://doi.org/10.1080/01691864.2019.1676823)
   <br><sub>Retain: co-experienced · Recall: explicit reference, proactive mention</sub>
1. **I Remember What You Did: A Behavioural Guide-Robot**. Ojha et al. *Advances in Intelligent Systems and Computing*, 2019. [[link]](https://doi.org/10.1007/978-3-319-78452-6_23)
   <br><sub>Retain: co-experienced · Recall: explicit reference, implicit adaptation · Revise: decay</sub>
1. **MCAEM: mixed-correlation analysis-based episodic memory for companion–user interactions**. Zhang et al. *The Visual Computer*, 2018. [[link]](https://doi.org/10.1007/s00371-018-1537-3)
   <br><sub>Retain: told, observed · Recall: explicit reference</sub>
1. **Active transactive memory by communication robot and dispelling loneliness of elderly**. Yamazaki et al. *IWACIII 2017 - 5th International Workshop on Advanced Computational Intelligence and Intelligent Informatics*, 2017.
   <br><sub>Retain: told · Recall: explicit reference</sub>
1. **The Effects of Cognitive Biases in Long-Term Human-Robot Interactions: Case Studies Using Three Cognitive Biases on MARC the Humanoid Robot**. Biswas and Murray. *Social Robotics*, 2016. [[link]](https://doi.org/10.1007/978-3-319-47437-3_15)
   <br><sub>Retain: told · Recall: explicit reference</sub>
1. **Young Users' Perception of a Social Robot Displaying Familiarity and Eliciting Disclosure**. Kruijff-Korbayová et al. *Social Robotics*, 2015. [[link]](https://doi.org/10.1007/978-3-319-25554-5_38)
   <br><sub>Retain: told, observed, co-experienced · Recall: explicit reference, proactive mention · Revise: update</sub>
1. **Towards an imperfect robot for long-term companionship: case studies using cognitive biases**. Biswas and Murray. *2015 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)*, 2015. [[link]](https://doi.org/10.1109/iros.2015.7354228)
   <br><sub>Retain: told, observed · Recall: explicit reference</sub>
1. **Enhancement of attachment behavior model for social robot to adapt in daily living environments**. Takahashi and Niitsuma. *IECON 2015 - 41st Annual Conference of the IEEE Industrial Electronics Society*, 2015. [[link]](https://doi.org/10.1109/iecon.2015.7392907)
   <br><sub>Retain: inferred, observed · Recall: implicit adaptation · Revise: update</sub>
1. **Robotic Companionship: How Forgetfulness Affects Long-Term Human-Robot Interaction**. Biswas and Murray. *Intelligent Robotics and Applications*, 2015. [[link]](https://doi.org/10.1007/978-3-319-22876-1_4)
   <br><sub>Retain: told, observed · Recall: explicit reference, follow-up question</sub>
1. **Effect of cognitive biases on human-robot interaction: A case study of a robot's misattribution**. Biswas and Murray. *The 23rd IEEE International Symposium on Robot and Human Interactive Communication*, 2014. [[link]](https://doi.org/10.1109/roman.2014.6926387)
   <br><sub>Retain: told, observed · Recall: explicit reference</sub>

### Health and care (30)

1. **ES-MemEval: Benchmarking Conversational Agents on Personalized Long-Term Emotional Support**. Chen et al. *Proceedings of the ACM Web Conference 2026*, 2026. [[link]](https://doi.org/10.1145/3774904.3792143)
   <br><sub>Retain: told, inferred · Recall: explicit reference, implicit adaptation · Revise: no-retrieval</sub>
1. **MEM-STRESS: Longitudinal Field Study of a Wearable-Informed AI Chatbot for Stress Management**. Shimgekar et al. *arXiv:2611.23691*, 2026. [[link]](https://doi.org/10.48550/arXiv.2611.23691)
   <br><sub>Retain: told, inferred, observed · Recall: explicit reference, implicit adaptation, proactive mention · Revise: update, summarisation</sub>
1. **Insights on Designing the MINT (Micro-Interventions for Navigating Tension) Chatbot System for Stress Management: Collaborative Autoethnography**. Bolpagni et al. *JMIR Human Factors*, 2026. [[link]](https://doi.org/10.2196/89876)
   <br><sub>Retain: told</sub>
1. **PsychAgent: An Experience-Driven Lifelong Learning Agent for Self-Evolving Psychological Counselor**. Yang et al. *arXiv:2604.00931*, 2026. [[link]](https://doi.org/10.48550/arXiv.2604.00931)
   <br><sub>Retain: told, inferred · Recall: explicit reference, implicit adaptation · Revise: update, summarisation</sub>
1. **FTA-Mem: Fact-Time-Affect Anchored Memory for Low-Density Long-Term Dialogue**. Liu et al. *arXiv:2608.16303*, 2026. [[link]](https://doi.org/10.48550/arXiv.2608.16303)
   <br><sub>Retain: told, inferred · Recall: explicit reference · Revise: update</sub>
1. **A counselor-inspired agent framework for AI counselors to enhance client engagement**. Tang et al. *Technology in Society*, 2026. [[link]](https://doi.org/10.1016/j.techsoc.2025.103045)
   <br><sub>Retain: told, inferred · Recall: explicit reference, implicit adaptation, proactive mention, follow-up question · Revise: update, summarisation</sub>
1. **A Method for Reducing Loneliness in Older Adults Through Empathetic Responses Based on Conversational History**. Matsukawa et al. *2026 IEEE/ACIS 24th International Conference on Software Engineering Research, Management and Applications (SERA)*, 2026. [[link]](https://doi.org/10.1109/sera69989.2026.11618603)
   <br><sub>Retain: told, inferred · Recall: explicit reference, proactive mention, follow-up question · Revise: update, summarisation</sub>
1. **CCDWIKI: Decoupling Case Formulation from Response Generation in Longitudinal CBT Dialogue**. Zhang et al. *arXiv:2611.05383*, 2026. [[link]](https://doi.org/10.48550/arXiv.2611.05383)
   <br><sub>Retain: told, inferred · Recall: implicit adaptation · Revise: update, deletion</sub>
1. **Connecting Through Shared Memories. Episodic Memory for Social Robots Using Offline LLMs**. Álvarez-Arias et al. *Social Robotics + AI*, 2026. [[link]](https://doi.org/10.1007/978-981-95-2382-5_11)
   <br><sub>Retain: observed, co-experienced · Recall: explicit reference, proactive mention · Revise: deletion</sub>
1. **DMT-CBT: Longitudinal Therapeutic State Modeling for CBT Counseling**. Liu et al. *arXiv:2606.03132*, 2026. [[link]](https://doi.org/10.48550/arXiv.2606.03132)
   <br><sub>Retain: told, inferred, observed · Recall: explicit reference, implicit adaptation, follow-up question · Revise: update, summarisation</sub>
1. **ENPMR-Bench: Benchmarking Proactive Memory Retrieval for Emotional Support Agents**. Fu et al. *Findings of the Association for Computational Linguistics: ACL 2026*, 2026. [[link]](https://doi.org/10.18653/v1/2026.findings-acl.2080)
   <br><sub>Retain: told · Recall: explicit reference, proactive mention</sub>
1. **From Momentary Emotion Inference to Sustained Emotion Support: Evaluating a Companion Agent in a Longitudinal Study**. Quan et al. *arXiv:2609.16344*, 2026. [[link]](https://doi.org/10.48550/arXiv.2609.16344)
   <br><sub>Retain: told, inferred · Recall: explicit reference, implicit adaptation · Revise: update, summarisation</sub>
1. **HARMONI: Multimodal Personalization of Multi-User Human-Robot Interactions with LLMs**. Malecot et al. *Proceedings of the 28th International Conference On Multimodal Interaction*, 2026. [[link]](https://doi.org/10.1145/3776574.3831203)
   <br><sub>Retain: told, inferred, observed · Recall: explicit reference, implicit adaptation · Revise: update · Regulate: inspect</sub>
1. **Multicall Memory in an AI Care Agent for Chronic Care Management Among Older Adults: Retrospective Observational Study**. Sanz Ausin et al. *JMIR Formative Research*, 2026. [[link]](https://doi.org/10.2196/87704)
   <br><sub>Retain: told, inferred · Recall: explicit reference, proactive mention · Revise: update, deletion</sub>
1. **Real-World Use of a Mental Health AI Companion: Multiple Methods Study**. Callahan et al. *JMIR Formative Research*, 2026. [[link]](https://doi.org/10.2196/86904)
   <br><sub>Retain: told, observed · Recall: explicit reference, implicit adaptation</sub>
1. **Structure Matters: Evaluating Multi-Agents Orchestration in Generative Therapeutic Chatbots**. Elahimanesh et al. *Proceedings of the 8th ACM Conference on Conversational User Interfaces*, 2026. [[link]](https://doi.org/10.1145/3816046.3816273)
   <br><sub>Retain: told · Recall: implicit adaptation · Revise: summarisation</sub>
1. **The Impact of Security and Privacy Controls on Users' Emotional Engagement with Generative AI Chatbots**. Kwesi et al. *Proceedings of the 35th USENIX Security Symposium*, 2026.
   <br><sub>Retain: told · Revise: deletion, no-retrieval · Regulate: delete, opt-out</sub>
1. **TheraMind: A Strategic and Adaptive Agent for Longitudinal Psychological Counseling**. Hu et al. *Proceedings of the ACM Web Conference 2026*, 2026. [[link]](https://doi.org/10.1145/3774904.3793049)
   <br><sub>Retain: told, inferred · Recall: explicit reference, implicit adaptation · Revise: update, summarisation</sub>
1. **Psychological Counseling Cannot Be Achieved Overnight: Automated Psychological Counseling Through Multi-Session Conversations**. Wang et al. *Findings of the Association for Computational Linguistics: ACL 2026*, 2026. [[link]](https://doi.org/10.18653/v1/2026.findings-acl.818)
   <br><sub>Retain: told, inferred · Recall: explicit reference, implicit adaptation, follow-up question · Revise: update, summarisation</sub>
1. **The Digital Therapeutic Alliance With Mental Health Chatbots: Diary Study and Thematic Analysis**. Xu et al. *JMIR Mental Health*, 2025. [[link]](https://doi.org/10.2196/76642)
   <br><sub>Retain: told · Recall: explicit reference, proactive mention</sub>
1. **Customizing Emotional Support: How Do Individuals Construct and Interact With LLM-Powered Chatbots**. Zheng et al. *Proceedings of the 2025 CHI Conference on Human Factors in Computing Systems*, 2025. [[link]](https://doi.org/10.1145/3706598.3713453)
   <br><sub>Retain: told · Revise: deletion, no-retrieval · Regulate: inspect, edit</sub>
1. **ECFMem: A Cognitive-Inspired Dual-Memory Framework for Long-Term Health Dialogue Management in Elderly Care**. Zhang. *2025 IEEE 8th International Conference on Computer and Communication Engineering Technology (CCET)*, 2025. [[link]](https://doi.org/10.1109/ccet66260.2025.11199505)
   <br><sub>Retain: told · Recall: explicit reference, implicit adaptation, proactive mention · Revise: update, decay</sub>
1. **PsycholexTherapy: Simulating Reasoning in Psychotherapy with Small Language Models in Persian**. Abbasi and Naderi. *arXiv:2510.03913*, 2025. [[link]](https://doi.org/10.48550/arXiv.2510.03913)
   <br><sub>Retain: told, inferred · Recall: explicit reference, implicit adaptation · Revise: update, summarisation</sub>
1. **Understanding the Impact of Long-Term Memory on Self-Disclosure with Large Language Model-Driven Chatbots for Public Health Intervention**. Jo et al. *Proceedings of the CHI Conference on Human Factors in Computing Systems*, 2024. [[link]](https://doi.org/10.1145/3613904.3642420)
   <br><sub>Retain: told · Recall: explicit reference, proactive mention, follow-up question · Revise: update, summarisation, deletion</sub>
1. **Advancing Conversational Psychotherapy: Integrating Privacy, Dual-Memory, and Domain Expertise with Large Language Models**. Zhang and Luo. *arXiv:2412.02987*, 2024. [[link]](https://doi.org/10.48550/arXiv.2412.02987)
   <br><sub>Retain: told · Recall: explicit reference, implicit adaptation · Revise: update, summarisation</sub>
1. **ComPeer: A Generative Conversational Agent for Proactive Peer Support**. Liu et al. *Proceedings of the 37th Annual ACM Symposium on User Interface Software and Technology*, 2024. [[link]](https://doi.org/10.1145/3654777.3676430)
   <br><sub>Retain: told, inferred · Recall: explicit reference, proactive mention, follow-up question · Revise: update</sub>
1. **``It happened to be the perfect thing'': experiences of generative AI chatbots for mental health**. Siddals et al. *npj Mental Health Research*, 2024. [[link]](https://doi.org/10.1038/s44184-024-00097-4)
   <br><sub>Retain: told</sub>
1. **Understanding the Benefits and Challenges of Deploying Conversational AI Leveraging Large Language Models for Public Health Intervention**. Jo et al. *Proceedings of the 2023 CHI Conference on Human Factors in Computing Systems*, 2023. [[link]](https://doi.org/10.1145/3544548.3581503)
   <br><sub>Retain: told</sub>
1. **Comparing How a Chatbot References User Utterances from Previous Chatting Sessions: An Investigation of Users' Privacy Concerns and Perceptions**. Cox et al. *International Conference on Human-Agent Interaction*, 2023. [[link]](https://doi.org/10.1145/3623809.3623875)
   <br><sub>Retain: told · Recall: explicit reference</sub>
1. **Giving Social Robots a Conversational Memory for Motivational Experience Sharing**. Saravanan et al. *2022 31st IEEE International Conference on Robot and Human Interactive Communication (RO-MAN)*, 2022. [[link]](https://doi.org/10.1109/ro-man53752.2022.9900677)
   <br><sub>Retain: told, inferred · Recall: explicit reference · Revise: update</sub>

### Tutor or coach (14)

1. **``Having Lunch Now'': Understanding How Users Engage with a Proactive Agent for Daily Planning and Self-Reflection**. Abbas et al. *Proceedings of the 2026 CHI Conference on Human Factors in Computing Systems*, 2026. [[link]](https://doi.org/10.1145/3772318.3790957)
   <br><sub>Retain: told · Recall: explicit reference, proactive mention, follow-up question · Revise: no-retrieval</sub>
1. **A Multi-Agent Framework for Enhanced Tailored Instruction and Student-Centric Personalization: The Case of a Technical University**. Huynh et al. *2026 20th IIAI International Congress on Advanced Applied Informatics (IIAI-AAI)*, 2026. [[link]](https://doi.org/10.23919/iiai-aaicps00095.2026.00034)
   <br><sub>Retain: told, inferred · Recall: implicit adaptation · Revise: update, summarisation</sub>
1. **A unified agentic retrieval-augmented generation architecture for context-adaptive therapeutic coaching of children with attention deficit hyperactivity disorder**. Drira et al. *Network Modeling Analysis in Health Informatics and Bioinformatics*, 2026. [[link]](https://doi.org/10.1007/s13721-026-00906-0)
   <br><sub>Retain: told, inferred · Recall: implicit adaptation · Revise: update, summarisation, deletion · Regulate: delete</sub>
1. **From Getting Acquainted to Reflective Discussion: A Multi-Session Architecture for Dialogic Educational Child-Robot Interaction**. Malnatsky et al. *2026 IEEE 35th International Conference on Robot and Human Interactive Communication (RO-MAN)*, 2026. [[link]](https://doi.org/10.1109/ro-man72286.2026.11714782)
   <br><sub>Retain: told · Recall: explicit reference, implicit adaptation · Revise: update</sub>
1. **Known by the Machine: Building Relational Presence with AI NPCs for Stigma-Free Mental Health Literacy in Games**. Anvari et al. *Proceedings of the ACM on Human-Computer Interaction*, 2026. [[link]](https://doi.org/10.1145/3831287)
   <br><sub>Retain: told · Recall: explicit reference, implicit adaptation, proactive mention · Revise: summarisation, no-retrieval</sub>
1. **Longitudinal behavioral change coaching with multi LLM agents: Multi-scale summaries and automated dialogue steering**. Zhou et al. *Smart Health*, 2026. [[link]](https://doi.org/10.1016/j.smhl.2026.100694)
   <br><sub>Retain: told · Recall: explicit reference, proactive mention, follow-up question · Revise: update · Regulate: inspect</sub>
1. **Tailored to you: longitudinal effects of personalising language models**. Akbulut et al. *arXiv:2609.20077*, 2026. [[link]](https://doi.org/10.48550/arXiv.2609.20077)
   <br><sub>Retain: told · Recall: explicit reference, implicit adaptation · Revise: update, summarisation</sub>
1. **Back to School - Sustaining Recurring Child-Robot Educational Interactions After a Long Break**. Ligthart et al. *Proceedings of the 2024 ACM/IEEE International Conference on Human-Robot Interaction*, 2024. [[link]](https://doi.org/10.1145/3610977.3635001)
   <br><sub>Retain: told, co-experienced · Recall: explicit reference, implicit adaptation, proactive mention</sub>
1. **Memory with Meaning: Enabling Value-Centric Long-Term Human-Agent Dialogue**. Saveur et al. *Proceedings of the ACM International Conference on Intelligent Virtual Agents*, 2024. [[link]](https://doi.org/10.1145/3652988.3673925)
   <br><sub>Retain: told, inferred · Recall: explicit reference, follow-up question · Revise: update · Regulate: inspect</sub>
1. **Design Specifications for a Social Robot Math Tutor**. Ligthart et al. *Proceedings of the 2023 ACM/IEEE International Conference on Human-Robot Interaction*, 2023. [[link]](https://doi.org/10.1145/3568162.3576957)
   <br><sub>Retain: told, observed, co-experienced · Recall: explicit reference, implicit adaptation, proactive mention · Revise: update</sub>
1. **Emotion and Memory Model to Promote Mathematics Learning - An Exploratory Long-term Study**. Ahmad and Mubin. *Proceedings of the 6th International Conference on Human-Agent Interaction*, 2018. [[link]](https://doi.org/10.1145/3284432.3284451)
   <br><sub>Retain: observed, co-experienced · Recall: explicit reference, implicit adaptation · Revise: update</sub>
1. **Children views' on social robot's adaptations in education**. Ahmad et al. *Proceedings of the 28th Australian Conference on Computer-Human Interaction - OzCHI '16*, 2016. [[link]](https://doi.org/10.1145/3010915.3010977)
   <br><sub>Retain: observed, co-experienced · Recall: explicit reference</sub>
1. **I remember you! Interaction with memory for an empathic virtual robotic tutor**. Hastie et al. *Proceedings of the International Joint Conference on Autonomous Agents and Multiagent Systems, AAMAS*, 2016.
   <br><sub>Retain: observed, co-experienced · Recall: explicit reference</sub>
1. **Building long-term relationships with virtual and robotic characters: the role of remembering**. Kasap and Magnenat-Thalmann. *The Visual Computer*, 2012. [[link]](https://doi.org/10.1007/s00371-011-0630-7)
   <br><sub>Retain: observed, co-experienced · Recall: explicit reference, implicit adaptation · Revise: decay, deletion</sub>

### Social conversation partner (10)

1. **Remembering Is Not the Same as Feeling Personal: Evaluating Memory Architectures for LLM-Driven VR Embodied Conversational Agents**. Hwang et al. *Proceedings of the 32nd ACM Symposium on Virtual Reality Software and Technology*, 2026. [[link]](https://doi.org/10.1145/3822517.3848656)
   <br><sub>Retain: told · Recall: explicit reference, follow-up question</sub>
1. **How to express social presence: a comparison of perceptions of social robots' cognitive abilities**. Sievers and Russwinkel. *Frontiers in Robotics and AI*, 2026. [[link]](https://doi.org/10.3389/frobt.2026.1938840)
   <br><sub>Retain: told · Recall: explicit reference</sub>
1. **Not Forgotten: Implementation and Evaluation of a Personalized Episodic Memory for the Humanoid Robot Head Kim**. Aschenbrenner et al. *2026 IEEE 35th International Conference on Robot and Human Interactive Communication (RO-MAN)*, 2026. [[link]](https://doi.org/10.1109/ro-man72286.2026.11714800)
   <br><sub>Retain: told · Recall: explicit reference · Revise: decay</sub>
1. **Personalized Human–Robot Interaction through Ontology-Based Knowledge Graphs and Large Language Models**. Toma et al. *Proceedings of the 34th ACM Conference on User Modeling, Adaptation and Personalization*, 2026. [[link]](https://doi.org/10.1145/3774935.3806169)
   <br><sub>Retain: told · Recall: explicit reference, follow-up question · Revise: update, deletion · Regulate: edit</sub>
1. **Arthur and Bella: multi-purpose empathetic AI assistants for daily conversations**. Knob et al. *The Visual Computer*, 2024. [[link]](https://doi.org/10.1007/s00371-023-02994-9)
   <br><sub>Retain: told, observed · Recall: explicit reference, implicit adaptation · Revise: decay, deletion</sub>
1. **I Remember You!: SUI Corpus for Remembering and Utilizing Users' Information in Chat-oriented Dialogue Systems**. Tsunomori and Higashinaka. *Proceedings of the Language Resources and Evaluation Conference*, 2024. [[link]](https://doi.org/10.63317/2uj684ak36tr)
   <br><sub>Retain: told · Recall: explicit reference, proactive mention</sub>
1. **Using an Android Robot to Improve Social Connectedness by Sharing Recent Experiences of Group Members in Human-Robot Conversations**. Fu et al. *IEEE Robotics and Automation Letters*, 2021. [[link]](https://doi.org/10.1109/lra.2021.3094779)
   <br><sub>Retain: told · Recall: explicit reference</sub>
1. **Challenges in Exploiting Conversational Memory in Human-Agent Interaction**. Campos et al. *International Joint Conference on Autonomous Agents and Multiagent Systems*, 2018. [[link]](https://doi.org/10.65109/edza2357)
   <br><sub>Retain: co-experienced · Recall: implicit adaptation</sub>
1. **Persistent Memory in Repeated Child-Robot Conversations**. Leite et al. *Proceedings of the 2017 Conference on Interaction Design and Children*, 2017. [[link]](https://doi.org/10.1145/3078072.3079728)
   <br><sub>Retain: told, observed · Recall: explicit reference, proactive mention</sub>
1. **Let's Get Personal: Assessing the Impact of Personal Information in Human-Agent Conversations**. Mattar and Wachsmuth. *Human-Computer Interaction. Advanced Interaction Modalities and Techniques*, 2014. [[link]](https://doi.org/10.1007/978-3-319-07230-2_43)
   <br><sub>Retain: told · Recall: explicit reference, follow-up question</sub>

### Assistant (10)

1. **What should AI forget? A design and taxonomy for negative space governance in AI memory**. Xu et al. *arXiv:2610.27607*, 2026. [[link]](https://doi.org/10.48550/arXiv.2610.27607)
   <br><sub>Retain: told, inferred · Revise: deletion, no-retrieval · Regulate: inspect, edit, delete, opt-out</sub>
1. **``I Felt Very Seen, But Still Very Alone'': Longitudinal Trajectories of General-Purpose LLM Use for Socioemotional Support**. Ye et al. *arXiv:2609.12314*, 2026. [[link]](https://doi.org/10.48550/arXiv.2609.12314)
   <br><sub>Retain: told, co-experienced · Recall: implicit adaptation</sub>
1. **Robot Character Generation and Adaptive Human-Robot Interaction with Personality Shaping**. Tang et al. *2026 IEEE 35th International Conference on Robot and Human Interactive Communication (RO-MAN)*, 2026. [[link]](https://doi.org/10.1109/ro-man72286.2026.11714523)
   <br><sub>Retain: told, inferred, observed, co-experienced · Recall: explicit reference, implicit adaptation, proactive mention · Revise: update, summarisation</sub>
1. **Exploring AI Memory Behaviors and Anthropomorphism in User Evaluations of Conversational Agents**. Liao and Chang. *Communications in Computer and Information Science*, 2026. [[link]](https://doi.org/10.1007/978-3-032-30836-8_16)
   <br><sub>Retain: told · Recall: explicit reference · Revise: no-retrieval</sub>
1. **MultiSessionCollab: Learning User Preferences with Memory to Improve Long-Term Collaboration**. Mehri et al. *Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing*, 2026. [[link]](https://doi.org/10.18653/2026.emnlp-main.124)
   <br><sub>Retain: told, inferred · Recall: implicit adaptation · Revise: update</sub>
1. **Relational Gains, Privacy Strains: Exploring Users' Perceptions and Experiences with ChatGPT's Memory Feature**. Chen et al. *Proceedings of the 2026 CHI Conference on Human Factors in Computing Systems*, 2026. [[link]](https://doi.org/10.1145/3772318.3791635)
   <br><sub>Retain: told, inferred · Recall: explicit reference, implicit adaptation · Revise: update, deletion · Regulate: inspect, delete, opt-out</sub>
1. **Understanding Users' Privacy Perceptions Towards LLM's RAG-based Memory**. Zhang et al. *Proceedings of the 2025 Workshop on Human-Centered AI Privacy and Security*, 2025. [[link]](https://doi.org/10.1145/3733816.3760750)
   <br><sub>Retain: told, inferred · Recall: implicit adaptation · Revise: update, deletion</sub>
1. **Continual Learning Through Human-Robot Interaction: Human Perceptions of a Continual Learning Robot in Repeated Interactions**. Ayub et al. *International Journal of Social Robotics*, 2025. [[link]](https://doi.org/10.1007/s12369-025-01214-9)
   <br><sub>Retain: told, observed · Recall: explicit reference · Revise: update</sub>
1. **Remembering Things Makes Chatbots Sound Smarter, but Less Trustworthy - A Pilot Study**. Yan et al. *Proceedings of the 7th ACM Conference on Conversational User Interfaces*, 2025. [[link]](https://doi.org/10.1145/3719160.3737617)
   <br><sub>Retain: told · Recall: explicit reference · Revise: update · Regulate: inspect, edit</sub>
1. **Who am I talking to?: Memory of Chatbots and Personalized Chat Interaction**. Ergül et al. *Akdeniz Üniversitesi İletişim Fakültesi Dergisi*, 2025. [[link]](https://doi.org/10.31123/akil.1709303)
   <br><sub>Retain: told · Recall: explicit reference · Regulate: opt-out</sub>

### Service and commerce (6)

1. **Too much memory, too little trust? How AI customer service memory depth violates relational boundaries in retail service**. Dai et al. *Journal of Retailing and Consumer Services*, 2027. [[link]](https://doi.org/10.1016/j.jretconser.2026.105007)
   <br><sub>Retain: told, inferred, observed · Recall: explicit reference, proactive mention</sub>
1. **Remembering or monitoring? Contextual fit of simulated AI memory cues and consumer trust**. Huang et al. *Frontiers in Psychology*, 2026. [[link]](https://doi.org/10.3389/fpsyg.2026.1934857)
   <br><sub>Retain: told, observed · Recall: explicit reference · Regulate: inspect, edit, delete</sub>
1. **When AI Remembers: Investigating the Dual Role of Long-Term Memory in Chatbots**. Parvizian et al. *Psychology & Marketing*, 2026. [[link]](https://doi.org/10.1002/mar.70267)
   <br><sub>Retain: told · Recall: explicit reference · Regulate: opt-out</sub>
1. **ForgetMeNot: What and how users expect intelligent virtual agents to recall and forget personal conversational content**. Richards and Bransky. *International Journal of Human-Computer Studies*, 2014. [[link]](https://doi.org/10.1016/j.ijhcs.2014.01.005)
   <br><sub>Retain: told · Recall: explicit reference, follow-up question · Revise: no-retrieval</sub>
1. **Personalization in HRI: a longitudinal field experiment**. Lee et al. *Proceedings of the seventh annual ACM/IEEE international conference on Human-Robot Interaction*, 2012. [[link]](https://doi.org/10.1145/2157689.2157804)
   <br><sub>Retain: inferred, observed, co-experienced · Recall: explicit reference, proactive mention · Revise: update</sub>
1. **A Communication Robot in a Shopping Mall**. Kanda et al. *IEEE Transactions on Robotics*, 2010. [[link]](https://doi.org/10.1109/tro.2010.2062550)
   <br><sub>Retain: told, co-experienced · Recall: explicit reference, implicit adaptation, proactive mention · Revise: update</sub>

### Play (3)

1. **If My Toy Could Talk: How Young Children Imagine, Design, and Test AI-Enabled Toys**. Xiao et al. *arXiv:2610.06619*, 2026. [[link]](https://doi.org/10.48550/arXiv.2610.06619)
   <br><sub>Retain: told · Recall: explicit reference · Revise: summarisation · Regulate: edit</sub>
1. **Resource-Efficient Narrative Orchestration: A Comprehensive Architecture for Locally Hosted LLM-Driven NPCs with Long-Term Contextual Consistency**. Grzegorek et al. *2026 Signal Processing: Algorithms, Architectures, Arrangements, and Applications (SPA)*, 2026. [[link]](https://doi.org/10.23919/spa70513.2026.11766862)
   <br><sub>Retain: told, inferred · Recall: explicit reference, implicit adaptation · Revise: update, summarisation</sub>
1. **Adaptive Social Robot for Sustaining Social Engagement during Long-Term Children–Robot Interaction**. Ahmad et al. *International Journal of Human–Computer Interaction*, 2017. [[link]](https://doi.org/10.1080/10447318.2017.1300750)
   <br><sub>Retain: told, observed, co-experienced · Recall: explicit reference</sub>

## Data

`data/reports.csv` holds one row per report with its relationship, evidence layer, agent, technology, memory mechanism and 4R codes. Deletion is split by who initiates it: by rule (Revise) or by a person or provider (Regulate). Evidence layers: *fully isolating* (memory alone is varied with people), *partly isolating*, *supporting* (people are studied and memory cannot be separated) and *system-only* (no people).

## Contributing

Suggestions of reports that fit the survey's criteria are welcome as issues or pull requests. Please give the report, the agent, and how it studies the agent's memory of a person in a relational context.
