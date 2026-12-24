# ukkhnn · Hyunuk Yang

Computer Science @ Sogang University · [한국어](https://github.com/ukkhnn/ukkhnn) · [Email](mailto:hyunuk200202@gmail.com)

I build document retrieval systems and AI agents, and I test robot navigation in a simulated warehouse. Two questions came up in my recent projects. Where does evidence get lost between search and answer generation? How can a robot come to a stop and still get hit?

## 🔧 Recent projects

### OptiDocu · Reviewing automotive quote requests

**Technical lead** · 5-person industry capstone · Sogang University × 겁쟁이사자들 · Fall 2026

If a customer forecasts 30,000 parts a year, can a supplier count on that order? One of our synthetic requests for quotation explicitly said **the forecast was not a purchase commitment**. We put the source passage and its surrounding context beside the answer so the person preparing the quote could check both the number and the caveat.

- We grouped departmental replies **by customer requirement**. If Quality says five samples and Production Engineering says seven, the tool flags the discrepancy for review. In a separate test of 24 pairs of replies, it detected 8 of 9 quantity conflicts (88.9% recall).
- To compare packaging terms across two quotes, a reviewer needs evidence from both transactions. I designed **separate searches for the current request and past replies**, then combined the results so one source couldn’t crowd out the other.
- In our earlier chatbot project, 예봄24, we wrote evaluation questions first and sometimes found that the passages we chose didn’t fully support the answers. For OptiDocu, I **selected the passages first** and wrote questions they could answer. We used the passages to check both what reached the model and what reviewers could verify in the citations.

Our team evaluated both pipelines on synthetic requests for quotation (RFQs) held out from development.

| Pipeline | Final test set | Results |
| --- | --- | --- |
| A · Quote review and response | 16 RFQs | **93.06% requirement coverage** (67/72). The review checklist captured 58 customer requirements in full and 9 in part. |
| B · Q&A over documents and past transactions | 8 RFQs, 150 questions | **88.6% mean evidence recall** across questions. The answer model received all required evidence for **85.3%** of questions (128/150). |

For A, we excluded one of the original 73 requirements because a citation error by the generative model alone caused the omission.

[Project repository](https://github.com/sogang-opticore/opticore-optidocu) · [Citation study](https://github.com/sogang-opticore/opticore-optidocu/blob/dev/experiments/b-retrieval/results/citation-exp4/tally.md) · [Final results and scoring criteria](https://github.com/sogang-opticore/opticore-optidocu/blob/bdaafb088102b643a661f89cf84552c919a935c1/experiments/final-evaluation/RESULTS.md)

### Opticore AMR Autonomy · Learning to avoid obstacles in a warehouse

**Project lead · Systems integration** · 5-person Opticore team · Sep–Dec 2026

In our simulated warehouse, a robot would sometimes stop at a corner because the side wall was close, even when the path ahead was clear. Each change to the avoidance rules meant another run through that corner. I proposed training the robot to avoid obstacles using data from simulated runs.

- **We kept A\* for route planning** and trained a model to choose how fast to move and which way to turn near obstacles. Before connecting the model, I proposed testing the existing controller with and without the command relay so we could isolate the relay’s effect.
- The controller calculates velocity twice for every LiDAR scan. We fed the model the four latest scans with distinct timestamps in both the training simulator and ROS 2 so it wouldn’t see the same scan twice in one observation.
- We tested the learned controller on eight new routes in Gazebo. In **412 of 520 runs**, the robot came within 25 cm of its goal without contact before the 120-second deadline. In 16 runs, it stopped in the path of an oncoming obstacle and got hit. That failed our safety criteria, so we kept the original controller.

[Project repository](https://github.com/sogang-opticore/opticore-amr-autonomy) · [50-second demo](https://github.com/sogang-opticore/opticore-amr-autonomy/blob/dev/media/m6-warehouse/README.md) · [Final comparison and decision](https://github.com/sogang-opticore/opticore-amr-autonomy/blob/2a1e24f9aa7031af020abe5a5dc1ab72fed48d45/docs/closeout/README.md)

## 📌 Selected work

### 4MATION / 예봄24 · A chatbot for deposit insurance services

**Project lead · Retrieval and conversation design** · 4 developers · LIKELION × ClaBi · Jul–Sep 2026, with continued development

One person wants an overview of how to recover a mistaken bank transfer. Another needs the exact form to file on behalf of a company. In building a chatbot for six services offered by the Korea Deposit Insurance Corporation, we had to decide **when a follow-up question was worth asking**.

- Staff used to track down and edit individual answers whenever the agency changed its guidance. We built the chatbot around the agency’s documents and forms so staff could review changes and update the sources it searches.
- I designed Q-Form to ask **only questions that could change the guidance or the form**. By default, it asks at most twice. Once someone says they represent a company, “What should I bring?” is enough to find the relevant forms. They can also skip the questions and get an answer immediately.
- Changing the size of document chunks can give the same sentence a new chunk ID. I proposed marking **the supporting passages in the original text** and checking for them in the search results so we could compare retrieval settings against the same evidence.

The top five results met the evidence requirements for **89.5%** of the 430 questions with annotated passages (Hit@5).

[Project repository](https://github.com/likelion-4MATION/4MATION) · [Passage-based evaluation](https://github.com/likelion-4MATION/4MATION/blob/dev/crawler/data/eval_chunk_report.md#L170-L193) · [Paired retrieval results](https://github.com/likelion-4MATION/4MATION_archive/blob/dev/crawler/data/pair_report.md) · [Evaluation changes](https://github.com/likelion-4MATION/4MATION/pull/8)

### Opticore AMR · Four robots in one warehouse

**Project lead · A\* path planning · Fleet coordination** · 5-person capstone · Sogang University · Mar–Jun 2026

When two robots meet in a narrow aisle, each can end up waiting for the other to move. I built the A\* route planner and fleet coordination software in ROS 2 and Gazebo. The fleet controller sets a temporary waypoint so the lower-priority robot **retraces part of its route**. Once the other robot passes, it resumes its original trip. When we ran four robots together, I also traced a localization error to Gazebo publishing all four LiDAR streams on one topic and separated them at launch. All four robots reached their assigned goals in one recorded run.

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
