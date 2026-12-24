# ukkhnn · 양현욱

Computer Science @ Sogang University · [English](https://github.com/ukkhnn/ukkhnn/blob/main/README.en.md) · [Email](mailto:hyunuk200202@gmail.com)

문서 검색 시스템과 AI 에이전트를 만들고, 가상 창고에서 로봇 주행을 실험합니다. 최근에는 검색한 근거가 답변 모델에 전달되기까지 어디서 빠지는지, 멈춰 선 로봇이 왜 장애물과 부딪히는지 추적했습니다.

## 🔧 Recent projects

### OptiDocu · 자동차 부품사의 견적 검토

**개발 리드** · 서강대 캡스톤디자인 II × 겁쟁이사자들 · 5인 · 2026년 2학기

견적요청서에 “연 3만 개 예상”이라고 쓰여 있다면, 고객이 그만큼 주문하기로 한 걸까요? 팀이 만든 가상 견적요청서에는 <strong>“발주 확약 아님”</strong>이라는 단서가 붙어 있었습니다. 자동차 부품사의 견적 담당자가 수량과 조건을 함께 확인할 수 있도록 답변 옆에 근거 문장과 앞뒤 문맥을 표시했습니다.

- 여러 부서의 회신을 **고객 요구사항별로** 모았습니다. 품질팀은 시편 5개, 생산기술팀은 7개라고 답하면 담당자가 해당 항목을 다시 확인하도록 표시합니다. 별도로 준비한 부서 회신 24쌍에서 수량이 엇갈린 9쌍 중 8쌍을 찾아냈습니다(재현율 88.9%).
- “지난번과 포장 조건이 어떻게 달라졌나요?”에 답하려면 두 거래의 자료가 모두 필요합니다. 한쪽 자료만 검색 결과를 채우지 않도록 이번 요청서와 과거 회신을 **따로 검색한 뒤 근거를 합치는 방식**을 설계했습니다.
- 앞서 만든 예봄24에서는 질문에 맞춰 고른 구절만으로 답을 설명하기 어려울 때가 있었습니다. 이번에는 **원문 근거를 먼저 고르고** 그 구절로 답할 수 있는 평가 질문을 만들었습니다. 팀은 이 구절을 기준으로 모델에 전달된 근거와 담당자에게 보이는 인용문을 각각 검토했습니다.

팀은 개발용 데이터와 분리해 둔 가상 견적요청서로 두 파이프라인을 최종 평가했습니다.

| 파이프라인 | 최종 테스트셋 | 평가 결과 |
| --- | --- | --- |
| A · 견적 검토와 회신 | 견적요청서 16건 | **요구사항 반영률 93.06%** (67/72). 고객 요구 58개는 전부, 9개는 일부를 회신 대상에 반영했습니다. |
| B · 문서와 거래 이력 질의응답 | 견적요청서 8건, 150문항 | **문항별 평균 근거 재현율 88.6%**. 150문항 중 128문항(85.3%)에서 필요한 근거를 모두 답변 모델에 전달했습니다. |

A는 전체 요구사항 73개 중 생성 모델의 인용 오류만으로 누락된 1개를 채점에서 제외했습니다.

[프로젝트 코드](https://github.com/sogang-opticore/opticore-optidocu) · [인용 범위 비교](https://github.com/sogang-opticore/opticore-optidocu/blob/dev/experiments/b-retrieval/results/citation-exp4/tally.md) · [최종 평가 결과와 채점 기준](https://github.com/sogang-opticore/opticore-optidocu/blob/bdaafb088102b643a661f89cf84552c919a935c1/experiments/final-evaluation/RESULTS.md)

### Opticore AMR Autonomy · 창고 로봇의 장애물 회피 학습

**후속 프로젝트 제안 · PM · 시스템 통합** · Opticore 5인 · 2026.09–12

가상 창고의 모퉁이에서 로봇은 앞이 트여 있어도 옆 벽이 가까우면 멈추곤 했습니다. 회피 규칙을 고칠 때마다 같은 구간을 다시 달리면서, 이 주행 경험으로 장애물을 피하는 법을 학습시키자고 팀에 제안했습니다.

- 목적지까지의 경로는 기존 A\*로 계획하고, 모델은 **가까운 장애물 앞에서 속도와 회전 방향을 정하는 법**을 학습했습니다. 저는 모델을 연결하기 전에 기존 제어기의 명령을 로봇에 직접 보낼 때와 중계기를 거칠 때를 비교하자고 제안했습니다. 그래야 전달 방식이 주행에 미치는 영향을 따로 볼 수 있었습니다.
- 주행 제어기는 LiDAR가 한 번 측정하는 동안 속도를 두 번 계산합니다. 같은 측정값이 중복되지 않도록 경량 학습 환경과 ROS 2 모두에서 측정 시각이 다른 최근 네 번의 관측값을 모델에 넣었습니다.
- Gazebo 창고의 새 경로 8개에서 학습형 제어기를 시험했습니다. **520회 중 412회**는 충돌 없이 120초 안에 목표 지점 25cm 이내에 도착했습니다. 다만 16회는 로봇이 멈춘 뒤에도 정면에서 다가오는 장애물과 부딪혔습니다. 팀은 안전 기준에 따라 기존 제어기를 유지했습니다.

[프로젝트 코드](https://github.com/sogang-opticore/opticore-amr-autonomy) · [50초 주행 시연](https://github.com/sogang-opticore/opticore-amr-autonomy/blob/dev/media/m6-warehouse/README.md) · [최종 비교와 채택 결정](https://github.com/sogang-opticore/opticore-amr-autonomy/blob/2a1e24f9aa7031af020abe5a5dc1ab72fed48d45/docs/closeout/README.md)

## 📌 Selected work

### 4MATION / 예봄24 · 예금보험 업무 안내 챗봇

**PM · RAG 및 대화 설계** · 멋쟁이사자처럼 × ClaBi · 개발 4인 · 2026.07–09, 이후 자율 개선

착오송금 반환 절차만 궁금한 사람도 있고, 법인을 대신해 제출할 서식을 찾는 사람도 있습니다. 예금보험공사의 6개 업무를 안내하는 챗봇을 만들면서 **어디까지 되물어야 이용자에게 도움이 될지** 고민했습니다.

- 업무 안내가 바뀔 때마다 담당자가 미리 작성한 답변을 일일이 고쳐야 했습니다. 팀은 공사 문서와 첨부 서식을 검색해 답하도록 만들고, 담당자가 변경 사항을 검토해 검색 자료에 반영할 수 있게 했습니다.
- 저는 **대답에 따라 안내나 서식이 달라질 때만** 되묻도록 대화 흐름(Q-Form)을 설계했습니다. 법인을 대신해 신청한다고 했다면 “준비물도 알려줘”라고만 해도 그 조건으로 서식을 찾습니다. 추가 질문은 기본 두 번으로 제한하고, 이용자가 원하면 바로 답하도록 했습니다.
- 관리자가 문서를 나누는 크기를 바꾸면 같은 문장도 다른 번호의 조각에 들어갑니다. 이전 번호로 채점하면 정답을 찾고도 틀릴 수 있어, **답을 뒷받침하는 원문 구절**을 표시하고 검색 결과에 그 구절이 있는지 확인하자고 제안했습니다.

원문 근거를 표시한 430문항에서 상위 5개 검색 결과가 문항별 근거 조건을 충족한 비율(Hit@5)은 <strong>89.5%</strong>였습니다.

[프로젝트 코드](https://github.com/likelion-4MATION/4MATION) · [원문 구절로 채점한 결과](https://github.com/likelion-4MATION/4MATION/blob/dev/crawler/data/eval_chunk_report.md#L170-L193) · [질문 표현별 검색 결과](https://github.com/likelion-4MATION/4MATION_archive/blob/dev/crawler/data/pair_report.md) · [평가 방식 개선 PR](https://github.com/likelion-4MATION/4MATION/pull/8)

### Opticore AMR · 네 대의 로봇이 함께 쓰는 창고

**PM · A\* 전역 경로계획 · 다중 로봇 관제** · 서강대 캡스톤디자인 I · 5인 · 2026.03–06

좁은 통로에서 두 로봇이 마주치면 둘 다 상대가 비켜 주길 기다릴 수 있습니다. 저는 ROS 2와 Gazebo에서 A\* 경로 계획과 다중 로봇 관제를 맡았습니다. 우선순위가 낮은 로봇이 **지나온 길로 잠시 물러나도록** 임시 목적지를 지정했습니다. 상대가 지나가면 원래 목적지로 다시 출발합니다. 네 대를 함께 띄웠을 때는 Gazebo가 같은 통신 채널로 보내던 LiDAR 측정값을 로봇별로 분리했습니다. 한 차례 동시 주행에서 네 대 모두 각자의 목적지에 도착했습니다.

[프로젝트 코드](https://github.com/sogang-opticore/opticore-amr) · [4대 주행 기록](https://github.com/sogang-opticore/opticore-amr/blob/e8c9197ac2801c2770c83a7ee696b2b992d473b8/docs/fleet_f1/report.md)

### Side projects & hackathons

- **[ContextWeld](https://github.com/ukkhnn/PAC2026/blob/dev/docs/runs/WELD_PIPELINE.md)** · 선박 부재 사진에서 읽은 표기를 작업지시·도면·용접절차서와 연결하는 도구입니다. 2인 해커톤 이후 혼자 개발을 이어가며 모호한 판독을 사람이 수정하는 흐름을 추가했고, 확인된 작업 명세를 현대·두산 형식으로 변환해 모의 수신기까지 전달했습니다.
- **[Agent Workspace](https://github.com/ukkhnn/personal-ai/blob/main/agent-workspace/README.md)** · Mac mini에서 코딩 에이전트를 실행하고 웹에서 추가 지시와 명령 승인을 처리하는 개인 도구입니다. 작업마다 Git worktree를 분리하고, 재접속 후 같은 요청 ID로 지시를 다시 보내도 중복 실행되지 않도록 했습니다. Ollama로 실행한 Qwen 모델 3종의 응답과 평가를 저장하고 다시 불러오는 기능도 검증했습니다.
- **[VeriFlow](https://github.com/ukkhnn/upstage_hackathon_team19)** · Upstage 해커톤 3인 팀에서 PM·백엔드를 맡았습니다. 고객상담 챗봇이 답을 보내기 전에 정책 원문과 대조해 발송·수정·상담원 연결로 나누는 흐름을 n8n과 Upstage API로 구현했습니다.

## 🎓 Background

- **서강대학교** · 컴퓨터공학과 심화단일전공 · 2027.02 졸업 예정
- **SQL개발자(SQLD)** · 한국데이터산업진흥원 · 2026.12 취득
- **학부 조교** · 서강대 알고리즘설계와분석 수업 운영 및 시험 감독·채점 · 2026년 2학기
- **멋쟁이사자처럼** · 기업 연계 AI·자연어처리 심화과정 343시간 수료 · 2026.06–09

**공창진** · 2026년 9월부터 공동 운영하는 자율 개발 모임입니다. 관심 있는 기술을 각자 작게 구현해 보고 결과를 비교합니다. 단일 에이전트와 전문 에이전트에 일을 넘기는 구조를 같은 도구 사용 과제 20개에서 비교했을 때는 둘 다 20개를 통과했습니다. 위임 구조에서 응답 시간 중앙값이 1.28초에서 2.08초로 늘고 비용도 약 32% 높아, 이 과제에는 단일 에이전트를 선택했습니다. [실험 기록](https://github.com/GongChangJin/hands-on/blob/dev/experiments/01-agent-evaluation/README.md)

### Toolbox

| 분야 | 프로젝트에서 사용한 기술 |
| --- | --- |
| Retrieval & Agents | Python, BM25, FAISS, BGE-M3, multilingual-e5, OpenAI Agents SDK, Ollama, n8n |
| Backend & Evaluation | FastAPI, Node.js, JavaScript, TypeScript, SQL, SQLite, pytest |
| Robotics & Learning | ROS 2, Gazebo, LiDAR, C/C++, PyTorch, Stable-Baselines3 |

<details>
<summary><strong>전공 과제 · 학습 기록 · 다른 저장소</strong></summary>

**전공 과제**

- [운영체제 · Pintos](https://github.com/ukkhnn/CSE4070_25FW_OS/tree/refactor/coursework-cleanup)에서 우선순위 스케줄링, 시스템 호출, 가상 메모리를 구현했습니다. 후속 정리본은 회귀 테스트 4개를 포함해 [QEMU 테스트 226개](https://github.com/ukkhnn/CSE4070_25FW_OS/blob/refactor/coursework-cleanup/docs/TEST_RESULTS.md)를 모두 통과했습니다.
- [컴퓨터시스템 · 캐시 시뮬레이터](https://github.com/ukkhnn/CSE3030_26SS_ICS) · [임베디드시스템 · OpenSSD](https://github.com/ukkhnn/CSE4116_26SS_ESS) · [컴퓨터그래픽스 · C++와 OpenGL](https://github.com/ukkhnn/CSE4170_26SS_BCG)

**AI 학습 기록**<br>
[AI/NLP 부트캠프 실습](https://github.com/ukkhnn/LikeLion_26S_BootCamp_AI_NLP) · [CS231n PyTorch 구현](https://github.com/ukkhnn/CS231n-Pytorch-Implementation) · [딥러닝 자율 학습](https://github.com/ukkhnn/Self_Study_Deep_Learning)

**팀 저장소**<br>
[4MATION 초기 구현](https://github.com/likelion-4MATION/4MATION_archive) · [공창진 Hands-on](https://github.com/GongChangJin/hands-on) · [공창진 프로젝트](https://github.com/GongChangJin/projects) · [프로젝트 템플릿](https://github.com/GongChangJin/project-template)

**개인 계정의 프로젝트 사본**<br>
[OptiDocu](https://github.com/ukkhnn/opticore-optidocu-on-ukkhnns-repo) · [4MATION](https://github.com/ukkhnn/4MATION-on-ukkhnns-repo) · [4MATION archive](https://github.com/ukkhnn/4MATION_archive-on-ukkhnns-repo) · [Opticore AMR](https://github.com/ukkhnn/opticore-amr-on-ukkhnns-repo) · [AMR Autonomy](https://github.com/ukkhnn/opticore-amr-autonomy-on-ukkhnns-repo) · [GCJ Hands-on](https://github.com/ukkhnn/GCJs-hands-on-on-ukkhnns-repo)

</details>
