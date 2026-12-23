# ukkhnn · 양현욱

Computer Science @ Sogang University · [English](https://github.com/ukkhnn/ukkhnn/blob/main/README.en.md) · [Email](mailto:hyunuk200202@gmail.com)

문서 검색 시스템과 AI 에이전트를 만들고, 가상 창고에서 로봇 주행을 실험합니다. 최근에는 검색한 근거가 답변 모델에 전달되기까지 어디서 빠지는지, 멈춰 선 로봇이 왜 장애물과 부딪히는지 추적했습니다.

## 🔧 Recent projects

### OptiDocu · 자동차 부품사의 견적 검토

**개발 리드** · 서강대 캡스톤디자인 II × 겁쟁이사자들 · 5인 · 2026년 2학기

“이번 포장 조건은 지난번과 뭐가 달라졌나요?” 자동차 부품사가 견적요청서(RFQ)를 검토할 때 이런 질문에 답하려면 이번 요청서와 지난 거래의 회신을 함께 봐야 합니다. 한쪽 자료가 다른 쪽을 검색 결과에서 밀어내지 않도록 두 출처를 따로 검색한 뒤 근거를 모으는 방식을 설계했습니다.

- 문서 처리용 작업 큐와 워커를 구현했습니다. 담당자는 회신 초안의 근거를 PDF 페이지나 엑셀 셀에서 확인하고, 수정한 뒤에도 원래 초안과 비교할 수 있습니다.
- 월요일에 접수한 견적을 검토할 때 목요일에 온 부서 회신을 미리 볼 수는 없습니다. 가상 견적 24건을 접수·회신 취합·제출 전으로 나눠 **평가용 입력 72개**를 만들고, 각 시점까지 도착한 자료만 담았습니다.
- 팀의 최종 평가에서 검색기는 **150문항 중 139문항**에 필요한 근거를 모두 찾았습니다. 답변 모델에 보낼 문장을 고르는 과정에서 11문항의 근거가 일부 빠져, **128문항**에서만 근거가 온전히 전달됐습니다.

[프로젝트 코드](https://github.com/sogang-opticore/opticore-optidocu) · [단계별 평가 결과](https://github.com/sogang-opticore/opticore-optidocu/blob/bdaafb088102b643a661f89cf84552c919a935c1/experiments/final-evaluation/RESULTS.md)

### Opticore AMR Autonomy · 창고 로봇의 장애물 회피 학습

**후속 프로젝트 제안 · PM · 시스템 통합** · Opticore 5인 · 2026.09–12

캡스톤에서 만든 가상 창고에는 로봇이 자주 멈추는 모퉁이가 있었습니다. 앞은 비어 있어도 옆 벽이 가까우면 멈췄습니다. 회피 규칙을 조정하며 같은 구간을 여러 번 시험하다가, 시뮬레이터에서 쌓은 주행 경험으로 회피 동작을 학습시키자고 팀에 제안했습니다.

- 경량 학습 환경과 ROS 2에서 최근 네 번의 LiDAR 측정값을 같은 순서로 모델에 넣도록 맞췄습니다. 제어기만 바꿔 비교할 수 있도록 두 제어기의 속도 명령을 같은 중계기에 연결했습니다.
- 팀은 Gazebo 창고의 새 경로 8개에서 기존 제어기와 학습형 제어기를 같은 조건으로 비교했습니다. 학습형 제어기로 주행한 로봇은 **520회 중 412회** 충돌 없이 120초 안에 목표 반경 25cm 이내에 도착했습니다.
- 로봇이 멈춘 뒤에도 정면에서 다가오던 장애물과 부딪힌 경우가 **16회** 있었습니다. 팀은 사전에 정한 안전 기준에 따라 기존 제어기를 유지했습니다.

[프로젝트 코드](https://github.com/sogang-opticore/opticore-amr-autonomy) · [50초 주행 시연](https://github.com/sogang-opticore/opticore-amr-autonomy/blob/dev/media/m6-warehouse/README.md) · [최종 비교와 채택 결정](https://github.com/sogang-opticore/opticore-amr-autonomy/blob/2a1e24f9aa7031af020abe5a5dc1ab72fed48d45/docs/closeout/README.md)

## 📌 Selected work

### 4MATION / 예봄24 · 예금보험 업무 안내 챗봇

**PM · RAG 및 대화 설계** · 멋쟁이사자처럼 × ClaBi · 개발 4인 · 2026.07–09, 이후 자율 개선

“준비물도 알려줘.” 착오송금 반환을 신청하는 대화에서 이 한마디에 답하려면, 앞서 사용자가 **법인의 대리인**이라고 말한 사실을 기억해야 합니다. 예봄24는 예금보험공사의 공개 자료를 바탕으로 6개 업무의 절차와 서식을 안내합니다.

- 신청 주체와 자격이 빠지면 되묻는 대화 양식(Q-Form)을 설계했습니다. 확인한 조건은 다음 질문의 검색어와 첨부 서식 선택에도 이어집니다.
- BM25 키워드 검색과 FAISS 벡터 검색을 결합했습니다. 같은 정답 문서를 가진 질문 150쌍을 비교했을 때, 상위 3개 결과에 정답 문서가 포함된 비율은 원래 질문에서 <strong>85.3%</strong>, 일상적인 표현으로 바꾼 질문에서 <strong>75.3%</strong>였습니다.
- 후속 개발에서는 평가할 때 챗봇이 직접 예측한 업무 분류를 쓰도록 바꿨습니다. 관리자가 검색 설정을 바꾸면 이전 점수가 그대로 표시되던 문제도 고쳤습니다.

[프로젝트 코드](https://github.com/likelion-4MATION/4MATION) · [질문 표현별 검색 결과](https://github.com/likelion-4MATION/4MATION_archive/blob/dev/crawler/data/pair_report.md) · [평가 방식 개선 PR](https://github.com/likelion-4MATION/4MATION/pull/8)

### Opticore AMR · 네 대의 로봇이 함께 쓰는 창고

**PM · A\* 전역 경로계획 · 다중 로봇 관제** · 서강대 캡스톤디자인 I · 5인 · 2026.03–06

ROS 2와 Gazebo로 만든 물류 창고에서 로봇마다 목적지를 배정하고 A\*로 경로를 계산했습니다. 한 대씩 띄울 때는 괜찮았는데, 여러 대를 함께 띄우자 로봇의 추정 위치가 어긋났습니다. 원인을 따라가 보니 센서 메시지와 좌표계가 로봇 사이에 섞이고 있었습니다. 로봇별 토픽과 좌표계를 분리하고, 한 차례 창고 시연에서 **네 대가 각자의 목적지에 도착**하는 것을 확인했습니다.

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
