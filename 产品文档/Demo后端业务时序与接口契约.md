# Learning OS 融资 Demo 后端业务时序与接口契约

> 文档状态：Draft v0.1  
> 目标版本：融资 Demo  
> 适用范围：Java 后端、前端联调、AI 工作流联调  
> 更新时间：2026-11-29

## 1. 文档目的

本文档把现有 PRD 转换成可以直接指导后端开发的业务时序和接口契约。

它用于回答：

1. 谁在什么时候触发什么操作；
2. 每次交互的输入和输出是什么；
3. 每一步需要保存哪些数据；
4. 失败时如何处理；
5. 成功后业务对象进入什么状态；
6. 后续应据此拆分实体、接口、Service、测试和开发任务。

本文档描述的是融资 Demo 的最小闭环，不等同于完整产品范围。

### 1.1 需求依据与优先级

本文档主要依据：

1. `产品文档/核心教学闭环/第二章作业数据做里和事件提取.md`；
2. `产品文档/核心教学闭环/第三章_Context生成与LessonKit生成_整合版_v2.md`；
3. `技术架构方案.md`；
4. `团队协作与开发文档.md`；
5. 当前仓库代码，仅用于判断可复用能力，不用于覆盖新版 PRD。

发生冲突时，先以核心教学闭环 PRD 的新版业务语义为准；本文档明确标注的 Demo 技术约定只约束融资 Demo。仍无法确定的内容应在开发前由产品负责人确认，并回写本文档。

---

## 2. Demo 产品故事

Demo 只证明一件事：

> 学生的一次真实作业表现，经过 AI 分析和老师确认，能够改变下一节课的教学设计，并最终生成老师可以直接使用的 Lesson Kit。

Demo 固定为：

- 一个老师；
- 一个学生；
- 一份初中数学作业；
- 一个核心知识点；
- 一次 Diagnostic Probe 分支；
- 一次老师批改确认；
- 一次学生订正；
- 一次 Context、Planning 和 Lesson Kit 生成；
- 一次 Lesson Kit 局部修改。

### 2.1 Demo 主链路

```text
学生首次提交作业
→ AI 分析作答
→ 证据不足时生成 Diagnostic Probe
→ 学生回答追问
→ AI 生成新的分析版本
→ AI 生成批改草稿
→ 老师确认最终批改并发送
→ 学生完成一次订正
→ 系统提取标准化 Homework Event
→ 老师填写下一节课信息
→ 系统生成 Context
→ 系统生成 Planning
→ 老师确认 Planning
→ 系统生成 Lesson Kit
→ 老师局部修改 Lesson Kit
```

### 2.2 Demo 不包含

- 课堂录音、ASR 和转写切片；
- PPT、板书、录音的多来源对齐；
- 纸质作业 OCR；
- 多轮订正；
- 班级、机构和家长端；
- 完整 RAG、向量数据库和知识图谱；
- 真正的 PPT 文件渲染；
- 任意开放式 Agent 自主执行。

---

## 3. 参与者与系统边界

| 参与者 | 职责 |
|---|---|
| 学生端 | 提交首次答案、回答诊断追问、查看正式批改、提交订正 |
| 教师端 | 审核批改、发送批改、填写备课信息、审核 Planning、查看和修改 Lesson Kit |
| Learning OS API | 鉴权、业务状态校验、事务控制、版本管理、持久化和流程编排 |
| AI Gateway | 统一调用模型，要求结构化输出，处理超时、解析、重试和降级 |
| 作业分析任务 | 分析学生作答，判断证据充分性，生成诊断假设和追问 |
| Event 提取任务 | 从作业事实中提取标准化 Homework Event |
| 备课生成任务 | 生成 Context、Planning、Lesson Kit 及局部变更 |
| MySQL | 保存业务事实、AI 版本、状态、来源关系和生成物版本 |

### 3.1 责任边界

Java 代码负责：

- 身份和数据访问权限；
- 状态能否流转；
- 首次提交不可覆盖；
- 版本号和幂等；
- `sourceRefs` 是否真实存在；
- AI 输出的 Schema 校验；
- Planning 总时长等硬规则校验；
- 正式发送版本冻结；
- 失败重试和降级。

AI 负责：

- 作答内容分析；
- 诊断证据充分性判断；
- Diagnostic Hypothesis 和 Probe 内容生成；
- Feedback 草稿生成；
- 标准化 Event 候选提取；
- Context、Planning 和 Lesson Kit 内容生成；
- 语义校验和自然语言修改指令解析。

AI 不得直接访问数据库，也不得自行改变业务状态。

---

## 4. 总体业务时序图

下图展示融资 Demo 从学生作业到下一节课 Lesson Kit 的完整主链路。箭头上的 `Axx` 是交互编号，详细契约见后续章节。

```mermaid
sequenceDiagram
    autonumber
    actor Student as 学生
    participant SUI as 学生端
    participant API as Learning OS API
    participant DB as MySQL
    participant AI as AI Gateway
    actor Teacher as 老师
    participant TUI as 教师端

    Student->>SUI: 完成分步作答
    SUI->>API: A01 提交首次作业答案
    API->>DB: A02 保存不可变 Initial Submission
    API->>AI: A03 请求作答分析 v1
    AI-->>API: A04 返回 Analysis v1
    API->>DB: A05 保存分析并更新作业状态

    alt 诊断证据不足
        API->>AI: A06 请求生成 Diagnostic Probe
        AI-->>API: A07 返回 Probe
        API->>DB: A08 保存 Probe，状态置为 diagnostic_pending
        API-->>SUI: A09 返回待回答 Probe
        Student->>SUI: 回答追问
        SUI->>API: A10 提交 Diagnostic Response
        API->>DB: A11 保存 Response，不覆盖首次提交
        API->>AI: A12 请求重新分析 v2
        AI-->>API: A13 返回 Analysis v2
        API->>DB: A14 保存新分析版本
    else 诊断证据充分
        API->>DB: A15 标记无需 Probe
    end

    API->>AI: A16 基于最新分析生成 Feedback Draft
    AI-->>API: A17 返回批改草稿和处理类型
    API->>DB: A18 保存 Feedback Item
    TUI->>API: A19 查询待审核作业
    API-->>TUI: A20 返回证据、分析和批改草稿
    Teacher->>TUI: 确认或修改最终批改
    TUI->>API: A21 提交 Final Version
    API->>DB: A22 保存最终批改并判断 ready_to_send
    TUI->>API: A23 发送整份作业批改
    API->>DB: A24 冻结 Sent Version
    API-->>SUI: A25 学生查询到正式批改和订正任务
    Student->>SUI: 完成订正
    SUI->>API: A26 提交 Correction Submission
    API->>DB: A27 保存订正版本及关联关系
    API->>AI: A28 请求比较首次提交与订正并提取 Event
    AI-->>API: A29 返回 Homework Event 候选
    API->>DB: A30 校验并写入 Event Pool

    Teacher->>TUI: 填写下一节课信息
    TUI->>API: A31 创建备课请求
    API->>DB: A32 查询相关 Event 和参考资料
    API->>AI: A33 请求生成 Context 与 Planning
    AI-->>API: A34 返回结构化 Context 与 Planning v1
    API->>DB: A35 校验并保存待审核 Planning
    API-->>TUI: A36 返回 Planning 及来源
    Teacher->>TUI: 确认 Planning
    TUI->>API: A37 确认 Planning
    API->>DB: A38 冻结 Confirmed Planning Snapshot
    API->>AI: A39 请求生成 Lesson Kit
    AI-->>API: A40 返回结构化 Lesson Kit
    API->>DB: A41 校验并保存 AI Generated Version
    API-->>TUI: A42 返回 Lesson Kit
    Teacher->>TUI: 输入局部修改要求
    TUI->>API: A43 提交局部修改指令
    API->>AI: A44 解析并生成 Change Set/目标组件
    AI-->>API: A45 返回修改结果
    API->>DB: A46 保存 Lesson Kit 新版本
    API-->>TUI: A47 返回差异和新版本
```

---

## 5. 阶段一：首次提交、分析与 Diagnostic Probe

### 5.1 子时序图

```mermaid
sequenceDiagram
    actor Student as 学生
    participant UI as 学生端
    participant API as Homework API
    participant DB as MySQL
    participant AI as AI Gateway

    UI->>API: A01 Initial Submission
    API->>DB: A02 保存首次提交
    API->>AI: A03 分析 v1
    AI-->>API: A04 Analysis v1
    API->>DB: A05 保存 Analysis v1
    alt evidenceStatus = insufficient
        API->>AI: A06 生成 Probe
        AI-->>API: A07 Probe Schema
        API->>DB: A08 保存 Probe
        API-->>UI: A09 返回待回答 Probe
        UI->>API: A10 Diagnostic Response
        API->>DB: A11 保存实际回答
        API->>AI: A12 基于回答重新分析
        AI-->>API: A13 Analysis v2
        API->>DB: A14 保存 Analysis v2
    else evidenceStatus = sufficient
        API->>DB: A15 结束诊断阶段
    end
```

### 5.2 逐箭头契约

#### A01 学生端提交首次答案

- 触发方：学生端。
- 建议接口：`POST /api/student-assignments/{studentAssignmentId}/questions/{questionId}/submissions`。
- 输入：`submissionType=initial`、`clientRequestId`、最终答案、分步过程、客户端完成时间；Demo 不上传图片。
- 服务端校验：当前用户必须是作业所属学生；题目状态允许首次提交；同一题只能存在一个 `initial`；步骤结构合法。
- 输出：`submissionId`、`versionNumber=1`、当前题目状态和整份作业状态。
- 落库：`submission`；必要时更新 `student_assignment_question.firstSubmissionId`。
- 失败处理：重复 `clientRequestId` 返回原结果；重复首次提交返回 `409`；参数错误返回 `400`；不得覆盖原提交。
- 成功后状态：题目 `submitted`；整份作业全部首次提交后进入 `ai_grading`。

#### A02 保存不可变 Initial Submission

- 触发方：Homework Service。
- 输入：A01 已校验的提交命令。
- 输出：持久化后的 `submissionId`。
- 落库：一次本地事务内写 `submission`、更新题目关联和审计时间。
- 失败处理：事务整体回滚；不调用 AI。
- 成功后状态：首次提交成为后续所有分析、批改和订正的事实基线。

#### A03 请求作答分析 v1

- 触发方：作业流程编排器。
- 建议实现：提交 `HomeworkAnalysisTask`；HTTP 可先返回 `202 Accepted + taskId`，前端轮询状态。
- 输入：题目、标准答案/评分规则、目标知识点、目标能力、Initial Submission、真实存在的提示使用记录。
- 输出期望：符合 `HomeworkAnalysisSchema` 的 JSON。
- 落库：先保存 AI Task 的 `taskId`、类型、输入摘要、Prompt 版本和 `running` 状态。
- 失败处理：超时或解析失败最多重试一次；仍失败则任务 `failed`，作业进入可重试状态，不伪造分析结论。
- 成功后状态：等待 A04。

#### A04 AI 返回 Analysis v1

- 触发方：AI Gateway。
- 输出至少包含：`answerStatus`、`stepAnalysis`、`firstCriticalErrorCandidate`、`diagnosticEvidenceStatus`、`confidence`、`needDiagnosticProbe`、候选 Hypothesis。
- 服务端校验：JSON Schema、枚举、置信度范围、引用的 `stepId` 必须存在；`needDiagnosticProbe` 与证据状态不得冲突。
- 失败处理：Schema 不合法按 A03 的策略重试或失败。
- 下一步：合法结果进入 A05。

#### A05 保存 Analysis v1

- 触发方：作业分析 Service。
- 输入：合法的 Analysis v1 和对应 `submissionId`。
- 输出：`analysisRecordId`、`analysisVersion=1`。
- 落库：`homework_analysis_record`、AI Task 完成状态、`student_assignment_question.latestAnalysisRecordId`。
- 失败处理：数据库事务失败可安全重试；通过业务唯一键避免重复版本。
- 成功后状态：证据充分走 A15；证据不足走 A06。

#### A06 请求生成 Diagnostic Probe

- 触发方：诊断流程 Service。
- 输入：Analysis v1、候选 Hypothesis、题目上下文、已使用 Probe 次数。
- 输出期望：一个区分价值最高的 Probe；单题默认一次、最多两次。
- 落库：保存 AI Task；尚未创建正式 Probe。
- 失败处理：生成失败时标记 `teacherConfirmationRequired=true`，不能阻塞整份作业，也不能强行选择 Hypothesis。
- 成功后状态：等待 A07。

#### A07 AI 返回 Diagnostic Probe

- 触发方：AI Gateway。
- 输出：`probeType`、`prompt`、选项（如适用）、`targetHypothesisIds`。
- 服务端校验：只允许 `self_report_choice`、`concept_check`、`short_explanation`；不得泄露答案；目标 Hypothesis 必须存在。
- 失败处理：校验不通过按 A06 失败策略处理。
- 下一步：合法结果进入 A08。

#### A08 保存 Probe 并进入待回答状态

- 触发方：诊断流程 Service。
- 输入：合法 Probe。
- 输出：`diagnosticProbeId`。
- 落库：`diagnostic_probe`，初始状态 `generated`；随后标记 `shown` 时记录展示时间。
- 失败处理：事务失败安全重试；同一 Analysis 和序号不得重复生成。
- 成功后状态：题目和整份作业进入 `diagnostic_pending`。

#### A09 学生端获取待回答 Probe

- 触发方：学生端查询作业详情，或 A01 的状态轮询。
- 建议接口：`GET /api/student-assignments/{id}`。
- 输入：`studentAssignmentId`。
- 输出：当前待回答 Probe；不返回内部 Hypothesis 和置信度。
- 落库：首次实际展示时把 Probe 状态更新为 `shown`。
- 失败处理：不存在待回答 Probe 时返回空，不作为异常。
- 成功后状态：`diagnostic_in_progress`。

#### A10 学生提交 Diagnostic Response

- 触发方：学生端。
- 建议接口：`POST /api/diagnostic-probes/{probeId}/responses`。
- 输入：`clientRequestId`、回答类型、回答内容。
- 输出：`diagnosticResponseId`、下一状态。
- 落库：`diagnostic_response`。
- 失败处理：重复请求幂等；已回答、过期或不属于当前学生返回 `409/403`；回答不得写回 Submission。
- 成功后状态：Probe `answered`，整份作业重新进入 `ai_grading`。

#### A11 保存 Diagnostic Response

- 触发方：Diagnostic Service。
- 输入：A10 已校验回答。
- 输出：持久化 ID。
- 落库：Response、Probe 的 `answeredAt/status`、审计信息。
- 失败处理：事务回滚，保持 Probe 可继续回答。
- 成功后状态：允许创建 Analysis v2。

#### A12 请求重新分析 v2

- 触发方：作业流程编排器。
- 输入：Initial Submission、Analysis v1、Probe、Diagnostic Response；不得用 Response 覆盖初始答案。
- 输出期望：新的完整 Analysis，不是对 v1 的局部覆盖。
- 落库：AI Task 及 Prompt 版本。
- 失败处理：同 A03；失败时保留 v1 和真实 Response，并转教师确认兜底。
- 成功后状态：等待 A13。

#### A13 AI 返回 Analysis v2

- 触发方：AI Gateway。
- 输出：更新后的 Hypothesis 置信度、可观察问题、证据状态、是否仍需教师确认。
- 服务端校验：同 A04；必须声明它使用的 Probe 和 Response ID。
- 失败处理：同 A12。
- 下一步：进入 A14。

#### A14 保存新的 Analysis Version

- 触发方：作业分析 Service。
- 输入：合法 Analysis v2。
- 输出：`analysisRecordId`、`analysisVersion=2`。
- 落库：新增记录，不覆盖 v1；更新 `latestAnalysisRecordId`。
- 失败处理：以题目 ID + 版本号或 AI Task ID 保证幂等。
- 成功后状态：诊断结束，进入 Feedback 生成。

#### A15 标记无需 Probe

- 触发方：作业流程编排器。
- 输入：证据充分的 Analysis v1。
- 输出：无 Probe 分支完成结果。
- 落库：记录诊断决策和使用的 Analysis ID。
- 失败处理：可根据 Analysis 重新计算，不依赖 AI 再调用。
- 成功后状态：进入 Feedback 生成。

---

## 6. 阶段二：批改、发送、订正和 Event 提取

### 6.1 子时序图

```mermaid
sequenceDiagram
    actor Teacher as 老师
    participant TUI as 教师端
    participant API as Homework API
    participant DB as MySQL
    participant AI as AI Gateway
    participant SUI as 学生端

    API->>AI: A16 生成 Feedback Draft
    AI-->>API: A17 Draft + handlingType
    API->>DB: A18 保存 Feedback Item
    TUI->>API: A19 查询待审核作业
    API-->>TUI: A20 返回证据与草稿
    TUI->>API: A21 提交 Final Version
    API->>DB: A22 保存并判断 ready_to_send
    TUI->>API: A23 发送整份批改
    API->>DB: A24 冻结 Sent Version
    SUI->>API: A25 查询正式批改
    SUI->>API: A26 提交订正
    API->>DB: A27 保存 Correction Submission
    API->>AI: A28 比较并提取 Events
    AI-->>API: A29 Event 候选
    API->>DB: A30 写入 Event Pool
```

### 6.2 逐箭头契约

#### A16 基于最新分析生成 Feedback Draft

- 触发方：作业流程编排器。
- 输入：每题最新有效 Analysis、题目要求、同份作业跨题候选模式。
- 输出期望：Feedback Content、可选 Student Task、建议 `handlingType`。
- 落库：AI Task；记录输入的 Analysis IDs。
- 失败处理：该题转 `manual`，老师可手工完成；不阻塞其他题生成。
- 成功后状态：等待 A17。

#### A17 AI 返回草稿和处理类型

- 触发方：AI Gateway。
- 输出：`aiDraft`、`studentTaskDraft`、`handlingType=auto|teacher_confirmation|manual`、理由。
- 服务端校验：内容不能直接提供与任务冲突的完整答案；引用的题目和分析必须存在；代码可以提高人工等级，不能擅自降低高风险项。
- 失败处理：校验失败转 `manual`。
- 下一步：进入 A18。

#### A18 保存 Feedback Item

- 触发方：Feedback Service。
- 输入：合法草稿或 manual 占位项。
- 输出：`feedbackItemId`。
- 落库：分别保存 `aiDraft`、处理类型、状态；此时不存在 Sent Version。
- 失败处理：按题目和最新 Analysis ID 幂等保存。
- 成功后状态：存在人工项时整份作业 `teacher_review_pending`；全部 auto 时可直接判断是否 `ready_to_send`，但仍不得自动发送。

#### A19 教师端查询待审核作业

- 触发方：教师端。
- 建议接口：`GET /api/teacher/student-assignments/{id}/review`。
- 输入：`studentAssignmentId`。
- 输出请求：整份作业的审核视图。
- 落库：可选记录首次打开时间，状态进入 `teacher_review_in_progress`。
- 失败处理：非任课老师返回 `403`；不存在返回 `404`。
- 成功后状态：等待 A20。

#### A20 返回证据、分析和批改草稿

- 触发方：Homework API。
- 输出：题目、Initial Submission、Diagnostic Response、最新 Analysis、AI Draft、handlingType、待处理项；不暴露模型内部推理。
- 落库：无必需写入。
- 失败处理：某题数据缺失时明确标记该题不可发送，不能静默省略。
- 成功后状态：老师可以确认、修改或转 manual。

#### A21 老师提交 Final Version

- 触发方：教师端。
- 建议接口：`PUT /api/feedback-items/{feedbackItemId}/final-version`。
- 输入：`expectedVersion`、最终 Feedback Content、可选 Student Task、处理动作。
- 输出：新的 Feedback Item 版本和审核状态。
- 落库：Final Version、老师 ID、修改时间、与 AI Draft 的差异。
- 失败处理：使用乐观锁；版本冲突返回 `409`；内容为空时必须明确表示删除该项。
- 成功后状态：该项 `confirmed` 或 `completed_manual`。

#### A22 判断整份作业是否 ready_to_send

- 触发方：Feedback Service。
- 输入：整份作业的所有 Feedback Item、Probe 状态和人工处理状态。
- 输出：`ready=true|false` 及未完成原因列表。
- 落库：满足条件时将作业置为 `ready_to_send`。
- 失败处理：判定是确定性代码逻辑，不调用 AI；任何阻塞项存在都不能进入 ready。
- 成功后状态：`ready_to_send` 或保持 `teacher_review_in_progress`。

#### A23 老师发送整份作业批改

- 触发方：教师端。
- 建议接口：`POST /api/teacher/student-assignments/{id}/send-feedback`。
- 输入：`expectedAssignmentVersion`、`clientRequestId`。
- 输出：发送批次 ID、发送时间、学生任务数量。
- 落库：创建发送批次。
- 失败处理：非 `ready_to_send` 返回 `409` 和阻塞原因；重复请求返回同一发送结果。
- 成功后状态：进入 A24。

#### A24 冻结 Sent Version

- 触发方：Feedback Service。
- 输入：当前全部 Final Version。
- 输出：不可变 Sent Feedback Snapshot。
- 落库：发送批次、每项 Sent Version、Student Task `assignedAt`；更新作业 `feedback_sent`。
- 失败处理：同一事务整体回滚，避免部分题目已发送。
- 成功后状态：学生可以看到正式批改；后续修改 Final Version 不影响本次 Sent Version。

#### A25 学生获取正式批改和订正任务

- 触发方：学生端。
- 建议接口：`GET /api/student-assignments/{id}/feedback`。
- 输入：作业 ID。
- 输出：本次 Sent Version 和已分配 Student Task。
- 落库：可记录 `viewedAt`，但查看行为不产生 Homework Event。
- 失败处理：尚未发送时返回 `404` 或明确的 `not_sent` 状态，绝不返回 AI Draft。
- 成功后状态：存在任务时进入 `correction_in_progress`。

#### A26 学生提交 Correction Submission

- 触发方：学生端。
- 建议接口：与 A01 共用 Submission 接口，`submissionType=correction`。
- 输入：`clientRequestId`、订正答案、`previousSubmissionId`、`triggerFeedbackItemIds`。
- 输出：Correction Submission ID 和任务完成情况。
- 落库：新 Submission，不覆盖 initial。
- 失败处理：必须引用本学生真实收到的 Sent Feedback；重复请求幂等；无正式批改不能订正。
- 成功后状态：对应 Student Task 可进入 `completed`；全部完成后作业 `correction_completed`。

#### A27 保存订正版本及关联关系

- 触发方：Submission Service。
- 输入：A26 已校验命令。
- 输出：`versionNumber=2` 的 Submission。
- 落库：Correction Submission、`previousSubmissionId`、触发反馈关系、任务结果关系。
- 失败处理：事务失败整体回滚；不允许出现无法追溯到 Initial 和 Sent Feedback 的孤立订正。
- 成功后状态：允许提取 response-to-feedback Event。

#### A28 请求比较并提取 Homework Event

- 触发方：Event Pipeline。
- 输入：Initial Submission、最新有效 Analysis、Diagnostic Response、Sent Feedback、Student Task、Correction Submission、知识点和能力标签。
- 输出期望：零到多条标准化 Event 候选。
- 落库：AI Task 和参与输入的来源 ID。
- 失败处理：不影响已完成的作业；任务可重试；不得因提取失败回滚 Submission。
- 成功后状态：等待 A29。

#### A29 AI 返回 Homework Event 候选

- 触发方：AI Gateway。
- 输出仅允许三种类型：`homework_initial_performance`、`homework_repeated_pattern`、`homework_response_to_feedback`。
- 必需字段：`studentIds`、知识点、能力、题目、`observableSummary`、`sourceRefs`、`occurredAt`、`confidence`。
- 服务端校验：所有 `sourceRefs` 必须存在且属于该学生；重复模式至少关联两道独立题；总结只能描述可观察事实。
- 失败处理：拒绝不合法候选并记录原因；其他合法候选仍可保存。
- 下一步：进入 A30。

#### A30 写入 Event Pool

- 触发方：Event Service。
- 输入：通过代码校验的 Event 候选。
- 输出：正式 `eventId` 列表。
- 落库：标准化 Event、Event 与 sourceRefs 的关联、提取任务版本。
- 失败处理：以来源组合 + 类型建立幂等键；单条失败不影响其他合法 Event。
- 成功后状态：Event 可参与后续 Context 筛选。

---

## 7. 阶段三：Context、Planning 与老师确认

### 7.1 子时序图

```mermaid
sequenceDiagram
    actor Teacher as 老师
    participant UI as 教师端
    participant API as Preparation API
    participant DB as MySQL
    participant AI as AI Gateway

    UI->>API: A31 创建备课请求
    API->>DB: A32 查询 Event Pool/参考资料
    API->>AI: A33 生成 Context + Planning
    AI-->>API: A34 返回结构化结果
    API->>DB: A35 校验并保存 Planning v1
    API-->>UI: A36 返回 Planning 与来源
    UI->>API: A37 确认 Planning
    API->>DB: A38 冻结 Confirmed Snapshot
```

### 7.2 逐箭头契约

#### A31 老师创建备课请求

- 触发方：教师端。
- 建议接口：`POST /api/lesson-preparations`。
- 输入：学生 ID、课程主题、时长、知识点、能力目标、教材范围、必须涵盖内容、特殊要求、设备限制。
- 输出：`lessonPreparationId` 和生成任务 ID。
- 落库：不可变的本次 Lesson Input 快照，状态 `context_generating`。
- 失败处理：老师无学生访问权限返回 `403`；必填字段缺失返回 `400`；同一 `clientRequestId` 幂等。
- 成功后状态：进入 Event 筛选。

#### A32 查询相关 Event 和参考资料

- 触发方：Preparation Service。
- 输入：Lesson Input 中的学生、知识点、能力、课程和时间范围。
- 输出：相关 Event 列表、Reference Unit 和 Teaching Unit 候选。
- 落库：保存本次候选 ID 和排序分数，便于复现。
- 失败处理：没有相关 Event 不是系统异常；可以生成“当前缺少独立表现证据”的 Context。Demo 第一版使用数据库条件查询，不引入向量库。
- 成功后状态：构建精简的 AI 输入。

#### A33 请求生成 Context 与 Planning

- 触发方：Preparation Service。
- 输入：Lesson Input、筛选后的 Events、Top References、老师限制；不传全部历史原文。
- 输出期望：`ContextSchema`、Planning Intent、`PlanningSchema`。
- 落库：AI Task、输入 Event IDs、Prompt 版本。
- 失败处理：Context 和 Planning 可拆成两个可重试任务；Context 失败不得继续生成 Planning；提供固定 Demo fallback JSON。
- 成功后状态：等待 A34。

#### A34 AI 返回结构化 Context 与 Planning v1

- 触发方：AI Gateway。
- Context 输出：事实、变化和历史教学上下文，以及 `sourceEventIds`；不得包含教学建议。
- Planning 输出：步骤、目标、时长、教学形式、老师行为、学生行为、资源策略和来源 ID。
- 服务端校验：Context 来源 Event 必须属于目标学生；Planning 引用的 Context/Reference/Teaching Unit 必须存在。
- 失败处理：Schema 不合法只重试对应任务；不能从自然语言中猜测关键字段。
- 下一步：进入 A35。

#### A35 校验并保存 Context 与 Planning v1

- 触发方：Planning Service。
- 输入：A34 结构化结果。
- 代码校验：Step 总时长、必须涵盖内容、枚举、来源 ID、设备和时长约束。
- AI 语义校验：是否遗漏重要 Context、违反老师要求、环节重复；Validator 只报告问题，不直接修改。
- 落库：Context、Planning v1、校验结果、状态 `teacher_review`。
- 失败处理：只重新生成失败的 Planning Item；超过重试次数后向老师展示校验问题和 fallback 版本。
- 成功后状态：等待老师审核。

#### A36 返回 Planning 及其来源

- 触发方：Preparation API。
- 输出：Context 摘要、Planning v1、每个 Planning Item 的 `sourceContextIds/referenceUnitIds/teachingUnitIds`、校验提示。
- 落库：无必需写入。
- 失败处理：来源缺失的 Item 标记为不可确认。
- 成功后状态：老师可以确认或通过对话生成 Planning v2；Demo 至少实现确认。

#### A37 老师确认 Planning

- 触发方：教师端。
- 建议接口：`POST /api/plannings/{planningId}/confirm`。
- 输入：`expectedVersion`、老师确认动作。
- 输出：Confirmed Planning Snapshot ID。
- 落库：确认人、时间和版本。
- 失败处理：校验未通过、版本冲突或来源失效时返回 `409`；不能确认旧版本。
- 成功后状态：Planning `confirmed`。

#### A38 冻结 Confirmed Planning Snapshot

- 触发方：Planning Service。
- 输入：老师确认的当前 Planning 版本。
- 输出：不可变 Snapshot。
- 落库：完整 Planning 快照及来源关系。
- 失败处理：事务失败不改变 Planning 状态；重复确认返回同一 Snapshot。
- 成功后状态：只有该 Snapshot 可以进入 Lesson Kit 生成。

---

## 8. 阶段四：Lesson Kit 生成与局部修改

### 8.1 子时序图

```mermaid
sequenceDiagram
    actor Teacher as 老师
    participant UI as 教师端
    participant API as Lesson Kit API
    participant DB as MySQL
    participant AI as AI Gateway

    API->>AI: A39 基于 Confirmed Snapshot 生成
    AI-->>API: A40 返回 Lesson Kit Schema
    API->>DB: A41 校验并保存 AI Version
    API-->>UI: A42 展示 Lesson Kit
    UI->>API: A43 提交局部修改指令
    API->>AI: A44 解析 Change Set 并修改目标
    AI-->>API: A45 返回局部结果
    API->>DB: A46 保存新版本
    API-->>UI: A47 返回 Diff 和新版本
```

### 8.2 逐箭头契约

#### A39 请求生成 Lesson Kit

- 触发方：Lesson Kit Service；可由 A38 成功后自动触发或老师点击触发，Demo 建议显式点击。
- 建议接口：`POST /api/planning-snapshots/{snapshotId}/lesson-kits`。
- 输入：Confirmed Planning Snapshot、实际引用的 Reference/Teaching Units、题库候选和执行限制。
- 输出期望：结构化 Lesson Overview、Lesson Steps、Practice、Board Plan、Homework；Visual 只生成规格。
- 落库：生成任务和输入 Snapshot ID。
- 失败处理：按组件独立失败和重试；一个板书任务失败不应丢失已生成的 Lesson Steps。
- 成功后状态：等待组件生成和组装。

#### A40 AI 返回结构化 Lesson Kit

- 触发方：AI Gateway。
- 输出：各组件固定 Schema；每个 Lesson Step 必须有 `sourcePlanningItemIds`。
- 服务端校验：Lesson Kit 不得重新改变 Planning 策略；新题必须先获得正式 `questionId`；资源引用必须存在。
- 失败处理：拒绝不合法组件，只重新生成对应组件。
- 下一步：进入 A41。

#### A41 校验并保存 AI Generated Version

- 触发方：Lesson Kit Service。
- 代码校验：总时长、来源关系、题目和资源 ID、必需内容、verify 环节是否有独立任务。
- 语义校验：是否遗漏 Planning、是否提前泄露学生应独立发现的答案、练习是否对应目标。
- 落库：Lesson Kit、Artifacts、AI Generated Version、校验报告。
- 失败处理：只重新生成失败 Step/Artifact；达到重试上限后用 Demo fallback 组件并明确标记。
- 成功后状态：Lesson Kit `generated`。

#### A42 返回 Lesson Kit

- 触发方：Lesson Kit API。
- 输出：完整 Lesson Kit、组件状态、来源 Planning、当前版本。
- 落库：无必需写入。
- 失败处理：部分组件仍在生成时返回 `partial` 和任务状态，而不是假装全部完成。
- 成功后状态：老师可以查看和提出局部修改。

#### A43 老师提交局部修改指令

- 触发方：教师端。
- 建议接口：`POST /api/lesson-kits/{lessonKitId}/revision-requests`。
- 输入：`expectedVersion`、自然语言指令、可选当前选中的组件 ID。
- 输出：Revision Request ID。
- 落库：原始老师指令、发起人和基线版本。
- 失败处理：版本冲突返回 `409`；不得直接覆盖当前版本。
- 成功后状态：进入影响判断和变更解析。

#### A44 解析 Change Set 并修改目标组件

- 触发方：Lesson Kit Revision Service。
- 输入：老师指令、目标组件、当前 Lesson Kit、Confirmed Planning Snapshot。
- 输出期望：`targetType`、`targetId`、`planningImpact`、结构化 Change Set 和新组件。
- 落库：AI Task 和解析结果。
- 失败处理：无法定位目标时要求老师明确；`planningImpact=true` 时停止 Lesson Kit 修改并返回需要先修改 Planning，不可偷偷改变教学策略。
- 成功后状态：`planningImpact=false` 才进入 A45。

#### A45 AI 返回局部修改结果

- 触发方：AI Gateway。
- 输出：目标组件新内容、变更摘要、未修改组件列表。
- 服务端校验：只允许目标组件变化；仍需通过对应组件的规则和语义校验。
- 失败处理：校验失败不产生新版本，保留旧版本可用。
- 下一步：进入 A46。

#### A46 保存 Lesson Kit 新版本

- 触发方：Lesson Kit Version Service。
- 输入：校验通过的局部修改结果。
- 输出：新版本号和 Diff。
- 落库：增量或完整快照、父版本 ID、修改来源、Change Set；不得覆盖 AI Generated Version。
- 失败处理：使用乐观锁；事务失败保持旧版本为当前有效版本。
- 成功后状态：新版本成为当前老师编辑版本。

#### A47 返回差异和新版本

- 触发方：Lesson Kit API。
- 输出：修改前后 Diff、新版本内容、来源和校验结果。
- 落库：老师最终接受时可标记为 Teacher Final Version；Demo 可先自动应用已通过校验的修改。
- 失败处理：前端应用失败时可重新查询新版本，不能再次触发 AI。
- 成功后状态：Demo 闭环完成。

---

## 9. 核心业务状态机

### 9.1 StudentAssignment

```mermaid
stateDiagram-v2
    [*] --> not_started
    not_started --> in_progress: 学生开始作业
    in_progress --> submitted: 全部首次提交完成
    submitted --> ai_grading: 启动作答分析
    ai_grading --> diagnostic_pending: 需要 Probe
    diagnostic_pending --> diagnostic_in_progress: Probe 已展示
    diagnostic_in_progress --> ai_grading: 学生回答或跳过
    ai_grading --> teacher_review_pending: Feedback Draft 已生成
    teacher_review_pending --> teacher_review_in_progress: 老师打开审核
    teacher_review_in_progress --> ready_to_send: 所有人工项已完成
    ready_to_send --> feedback_sent: 老师执行发送
    feedback_sent --> correction_in_progress: 学生开始订正
    correction_in_progress --> correction_completed: 订正提交完成
    correction_completed --> [*]
```

允许跳过的状态：

- 不需要 Probe 时：`ai_grading → teacher_review_pending`；
- 没有人工项时：`ai_grading → ready_to_send`；
- 没有 Student Task 时：`feedback_sent` 可以作为本次作业终态，但 Demo 固定包含一次订正。

### 9.2 DiagnosticProbe

```text
generated → shown → answered
                  ↘ skipped
                  ↘ expired
```

### 9.3 Planning

```text
generating → validating → teacher_review → confirmed
                         ↘ generation_failed
```

Planning 修改必须产生新版本，只有一个版本可以被冻结为 Confirmed Planning Snapshot。

### 9.4 LessonKit

```text
generating → validating → generated → teacher_editing → teacher_final
          ↘ partial/failed
```

---

## 10. 核心数据对象及不可变规则

| 对象 | 是否可覆盖 | 关键规则 |
|---|---:|---|
| Initial Submission | 否 | 永远保留学生第一次正式提交 |
| Diagnostic Response | 否 | 属于真实业务记录，但不属于 Submission |
| AI Analysis Record | 否 | 每次重新分析新增版本 |
| AI Draft | 否 | 与 Final/Sent Version 分开保存 |
| Final Feedback Version | 版本化 | 老师修改产生新版本 |
| Sent Feedback Version | 否 | 发送时冻结，代表学生实际收到的内容 |
| Correction Submission | 否 | 必须关联 Initial 和触发它的 Sent Feedback |
| Standardized Event | 原则上否 | 修正通过新版本/失效标记完成，保留来源 |
| Context | 版本化 | 必须保存 sourceEventIds |
| Planning | 版本化 | 老师修改产生 v2/v3 |
| Confirmed Planning Snapshot | 否 | Lesson Kit 唯一允许使用的 Planning 输入 |
| Lesson Kit | 版本化 | 局部修改不能覆盖 AI Generated Version |

---

## 11. Demo 必须统一的错误处理原则

1. **AI 失败不能破坏业务事实**：学生提交已经成功后，AI 失败只能让分析任务失败，不能回滚提交。
2. **每个写接口都要幂等**：客户端携带 `clientRequestId`；AI Task 也需要业务幂等键。
3. **不伪造高确定性结论**：证据不足时进入 Probe 或教师确认，不强行输出判断。
4. **分步骤持久化**：Analysis、Probe、Feedback、Event、Planning 和 Lesson Kit 每完成一步立即落库。
5. **结构化输出优先**：核心 AI 任务必须使用 JSON Schema，不能从自由文本猜字段。
6. **局部失败局部重试**：Lesson Kit 某组件失败时，只重试该组件。
7. **保留可演示降级**：融资 Demo 允许基于固定 Demo 数据返回预先校验过的 fallback JSON，但必须经过同一业务校验和落库流程。
8. **可追溯**：每个正式 Event、Context、Planning Item 和 Lesson Step 都必须能找到其来源。

---

## 12. 与当前代码的主要差距

当前项目已经具备 JWT、学习会话、`LearningEvent`、`Observation`、`Pattern`、`InsightCandidate`、Teacher Review 雏形和 Lesson Kit 表，可复用鉴权、AI Gateway 思路及部分页面。

但实现本时序前，需要处理以下差距：

1. 当前 `LearningEvent` 更接近原始行为记录，尚不满足 PRD 的标准化 Event Schema；
2. 当前缺少 Assignment、StudentAssignment、StudentAssignmentQuestion 和 Submission 的完整业务层级；
3. 当前 `HomeworkAttempt` 不足以表达 Initial、Diagnostic、Feedback、Sent Version 和 Correction 的版本关系；
4. 当前 Pipeline 是 `Observation → Pattern → Insight → Decision`，与新版 PRD 的 `Standardized Event → Context → Planning → Lesson Kit` 不完全一致；
5. 当前缺少 Diagnostic Hypothesis、Probe、Response 和 Analysis Version；
6. 当前缺少 Planning Version 与 Confirmed Planning Snapshot；
7. Lesson Kit 需要从“单次生成结果”升级为组件化、可校验、可局部版本化的结构。

在数据库迁移前，应先根据本文档输出 ER 图和字段清单，经团队确认后再修改 `schema.sql` 和 JPA Entity。

---

## 13. PRD 与 Demo 技术约定

以下内容是为了落地 Demo 作出的技术约定，后续可以调整：

1. Demo 第一条数据入口只实现结构化在线作业，不实现课堂原始数据处理；
2. Demo 固定只做一次 Initial 和一次 Correction；
3. 单题默认最多一次 Probe，数据模型仍预留最多两次；
4. Context 生成和 Planning 生成在业务上分为两个任务，界面可以表现为一次“生成备课方案”；
5. 老师在 Demo 中必须审核最终 Feedback 和 Planning；Context 只展示来源，不单独增加确认步骤；
6. Lesson Kit 生成采用组件任务，但第一版可以串行执行；
7. Reference 检索第一版使用数据库字段过滤，不使用向量数据库；
8. AI 调用采用统一 Gateway，模型供应商不能进入领域 Service；
9. 正式 Event 只使用新版 PRD 规定的三种 Homework Event；旧 `Observation/Pattern/Insight` 暂不直接删除，迁移方案另行设计。

---

## 14. 下一份开发文档

本文档确认后，下一步依次产出：

1. 《Demo 后端领域模型与 ER 图》；
2. 《Demo API 清单与请求响应 Schema》；
3. 《数据库迁移方案》；
4. 《第一迭代开发任务拆分与验收用例》；
5. 《AI Task Schema、Prompt 版本与 fallback 规范》；
6. 《端到端 Demo 测试脚本》。

后续代码实现、接口联调和测试用例必须能够映射回本文档中的 `A01-A47`。
