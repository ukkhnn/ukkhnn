# ukkhnn · Hyunuk Yang

Computer Science @ Sogang University · [한국어](https://github.com/ukkhnn/ukkhnn) · [Email](mailto:hyunuk200202@gmail.com)

I build document retrieval systems and AI agents, and I test robot navigation in a simulated warehouse. Two questions came up in my recent projects. Where does evidence get lost between search and answer generation? How can a robot come to a stop and still get hit?

## 🔧 Recent projects

### OptiDocu · Reviewing automotive quote requests

**Technical lead** · 5-person industry capstone · Sogang University × 겁쟁이사자들 · Fall 2026

“How have the packaging requirements changed since our last quote?” An automotive supplier needs both the new request for quotation (RFQ) and the previous reply to answer that question. I designed separate searches for the two sources so that results from one couldn’t crowd out the other.

- I built the job queue and document worker. Reviewers can trace a claim to a PDF page or spreadsheet cell and compare an edited reply with the original AI draft.
- A reply that arrives on Thursday shouldn’t help the model review Monday’s request. I created 24 synthetic RFQs with **72 snapshots** across intake, departmental replies, and final review. Each snapshot contains only the documents available at that point.
- In our team’s final evaluation, the retriever found all the evidence needed for **139 of 150 questions**. The sentence selection step dropped some evidence for 11 of those, leaving **128 questions** with complete evidence in the model’s input.

[Project repository](https://github.com/sogang-opticore/opticore-optidocu) · [Evaluation by stage](https://github.com/sogang-opticore/opticore-optidocu/blob/bdaafb088102b643a661f89cf84552c919a935c1/experiments/final-evaluation/RESULTS.md)

### Opticore AMR Autonomy · Learning to avoid obstacles in a warehouse

**Project lead · Systems integration** · 5-person Opticore team · Sep–Dec 2026

In our capstone warehouse, a robot would sometimes stop at a corner because the side wall was close, even when the path ahead was clear. After rerunning that turn every time we adjusted a rule, I proposed a follow-up project to see whether the robot could learn to avoid obstacles from simulated runs.

- I made the training simulator and ROS 2 feed the model the four most recent LiDAR scans in the same order. I routed velocity commands from both controllers through the same relay so we could compare them under identical conditions.
- We compared the existing controller with a learned controller on eight new routes in Gazebo. With the learned controller, the robot finished **412 of 520 runs** within 25 cm of its goal, without contact and within the 120-second limit.
- In **16 runs**, the robot stopped in the path of an oncoming obstacle and got hit. That failed our safety criteria, so we kept the original controller.

[Project repository](https://github.com/sogang-opticore/opticore-amr-autonomy) · [50-second demo](https://github.com/sogang-opticore/opticore-amr-autonomy/blob/dev/media/m6-warehouse/README.md) · [Final comparison and decision](https://github.com/sogang-opticore/opticore-amr-autonomy/blob/2a1e24f9aa7031af020abe5a5dc1ab72fed48d45/docs/closeout/README.md)

## 📌 Selected work

### 4MATION / 예봄24 · A chatbot for deposit insurance services

**Project lead · Retrieval and conversation design** · 4 developers · LIKELION × ClaBi · Jul–Sep 2026, with continued development

“What documents do I need?” The answer changes if the person asking is acting on behalf of a company. Our chatbot helps people find procedures and forms across six service areas using public guidance from the Korea Deposit Insurance Corporation.

- I designed a conversation flow we called Q-Form. It asks for missing details about who is applying and in what capacity, then uses them to find the right forms when the applicant asks a follow-up question.
- I combined BM25 keyword search with FAISS vector search. Across 150 question pairs with the same reference documents, the hybrid retriever found a correct document in the top three results for **85.3% of the original questions** and **75.3% of their conversational variants**.
- I later updated the evaluation so the chatbot had to identify the relevant service for each question itself. I also fixed a bug that showed old scores after an administrator changed the search settings.

[Project repository](https://github.com/likelion-4MATION/4MATION) · [Paired retrieval results](https://github.com/likelion-4MATION/4MATION_archive/blob/dev/crawler/data/pair_report.md) · [Evaluation changes](https://github.com/likelion-4MATION/4MATION/pull/8)

### Opticore AMR · Four robots in one warehouse

**Project lead · A\* path planning · Fleet coordination** · 5-person capstone · Sogang University · Mar–Jun 2026

I built the global route planner and fleet coordination software for a warehouse simulation in ROS 2 and Gazebo. Localization worked when we launched one robot at a time. With several robots running, their estimated positions started to drift. I traced the problem to sensor messages and coordinate frames getting mixed across robots and isolated them at launch. In one recorded warehouse run, **all four robots reached their assigned goals**.

[Project repository](https://github.com/sogang-opticore/opticore-amr) · [Four-robot run](https://github.com/sogang-opticore/opticore-amr/blob/e8c9197ac2801c2770c83a7ee696b2b992d473b8/docs/fleet_f1/report.md)

### Side projects & hackathons

- **ContextWeld** · A tool that reads markings on ship components and matches them to work orders, drawings, and welding procedures. It started as a two-person hackathon project. I continued independently, adding a review step for ambiguous readings and testing the handoff to mock receivers in Hyundai and Doosan formats. [End-to-end demo](https://github.com/ukkhnn/PAC2026/blob/dev/docs/runs/WELD_PIPELINE.md)
- **Agent Workspace** · I built a web interface to send instructions and approve commands for coding agents on a Mac mini. Each task gets its own Git worktree. Retrying the same request ID after reconnecting won’t queue a duplicate. I also verified that the app saves and restores responses and evaluations for three Qwen models running through Ollama. [Implementation notes](https://github.com/ukkhnn/personal-ai/blob/main/agent-workspace/README.md)
- **VeriFlow** · I led a three-person team and built the backend for an Upstage hackathon project. The n8n workflow checks a customer-support chatbot’s draft against the original policy document before deciding whether to send it, revise it, or hand it to a support agent. [Workflow](https://github.com/ukkhnn/upstage_hackathon_team19)

## 🎓 Background

- **Sogang University** · Computer Science and Engineering · Expected graduation Feb 2027
- **SQL Developer (SQLD)** · Korea Data Agency · Dec 2026
- **Undergraduate Teaching Assistant** · Design and Analysis of Algorithms, Sogang University · Course operations, exam proctoring, and grading · Fall 2026
- **LIKELION** · Advanced AI and Natural Language Processing · 343 hours completed · Jun–Sep 2026

**GongChangJin** · I co-organize a small developer group where we try out ideas and compare what happens. In one experiment, I built a single agent and a version that handed tasks off to specialists. Both passed all 20 tool-use tasks. Handoffs pushed median latency from 1.28 to 2.08 seconds and cost about 32% more, so I kept the single agent for that workload. [Experiment and results](https://github.com/GongChangJin/hands-on/blob/dev/experiments/01-agent-evaluation/README.md)

### Toolbox

| Area | Tools I’ve used in projects |
| --- | --- |
| Retrieval & agents | Python, BM25, FAISS, BGE-M3, multilingual-e5, OpenAI Agents SDK, Ollama, n8n |
| Backend & evaluation | FastAPI, Node.js, JavaScript, TypeScript, SQL, SQLite, pytest |
| Robotics & learning | ROS 2, Gazebo, LiDAR, C/C++, PyTorch, Stable-Baselines3 |

<details>
<summary><strong>Coursework, study notes, and more repositories</strong></summary>

**Coursework**

- In [Pintos](https://github.com/ukkhnn/CSE4070_25FW_OS/tree/refactor/coursework-cleanup), I implemented priority scheduling, system calls, and virtual memory. The revised version passed [all 226 tests under QEMU](https://github.com/ukkhnn/CSE4070_25FW_OS/blob/refactor/coursework-cleanup/docs/TEST_RESULTS.md), including four new regression tests.
- [Computer systems · Cache simulator](https://github.com/ukkhnn/CSE3030_26SS_ICS) · [Embedded systems · OpenSSD](https://github.com/ukkhnn/CSE4116_26SS_ESS) · [Computer graphics · C++ and OpenGL](https://github.com/ukkhnn/CSE4170_26SS_BCG)

**AI study**<br>
[AI/NLP bootcamp exercises](https://github.com/ukkhnn/LikeLion_26S_BootCamp_AI_NLP) · [CS231n PyTorch implementations](https://github.com/ukkhnn/CS231n-Pytorch-Implementation) · [Deep learning study notes](https://github.com/ukkhnn/Self_Study_Deep_Learning)

**Team repositories**<br>
[Early 4MATION implementation](https://github.com/likelion-4MATION/4MATION_archive) · [GongChangJin Hands-on](https://github.com/GongChangJin/hands-on) · [Group projects](https://github.com/GongChangJin/projects) · [Project template](https://github.com/GongChangJin/project-template)

**Project copies on my profile**<br>
[OptiDocu](https://github.com/ukkhnn/opticore-optidocu-on-ukkhnns-repo) · [4MATION](https://github.com/ukkhnn/4MATION-on-ukkhnns-repo) · [4MATION archive](https://github.com/ukkhnn/4MATION_archive-on-ukkhnns-repo) · [Opticore AMR](https://github.com/ukkhnn/opticore-amr-on-ukkhnns-repo) · [AMR Autonomy](https://github.com/ukkhnn/opticore-amr-autonomy-on-ukkhnns-repo) · [GCJ Hands-on](https://github.com/ukkhnn/GCJs-hands-on-on-ukkhnns-repo)

</details>
