# 第二章 作业数据处理与事件提取 PRD v1.2

## 目录

1. 产品目标
2. 数据范围
3. 数据处理层级
4. 作业采集与提交版本
5. 作业核心数据关系
6. AI 作答分析与诊断追问
7. Feedback Item 与 Student Task
8. 批改处理决策
9. 作业批改工作流
10. 学生订正工作流
11. 作业事件提取
12. 作业 Skill Evidence（技能证据）
13. AI、数学工具与程序职责
14. 验收标准

## 1. 产品目标

本模块负责记录和处理学生从首次提交作业、AI 初步分析、必要时的诊断追问、AI 初步批改、老师审核并发送批改，到学生完成订正的完整业务流程，并从中提取标准化作业事件。

最终 Homework Event 进入统一 Event Pool，为 Student Skill State（学生技能状态）及 Context 提供事实依据。本章不维护累计技能状态或教学进度，不生成 Planning。

### 1.1 输入、输出与依赖

| 类别     | 内容                                                       |
| -------- | ---------------------------------------------------------- |
| 输入     | 作业题目、学生提交、诊断回答、实际反馈与订正；可选教学目标 |
| 上游依赖 | 数学知识底座 PRD v1.2、题目建模与数学验证模块              |
| 输出     | 标准化 Homework Event（按需内嵌 Skill Evidence）           |
| 下游     | Event Pool、Student Skill State、Context                   |

知识底座使用 `TutorLoop_demo_math_kb_seed_v1.json`。不依赖完整题库；不自行创建正式数学对象 ID。

本模块主要回答：

学生首次提交时实际表现如何（独立性需有证据）；
学生答案和解题过程中有哪些正确部分、错误部分或关键遗漏；
当现有作答数据不足以判断学生具体困难时，是否需要通过 Diagnostic Probe 补充证据；
Diagnostic Probe 后，系统能否更可靠地定位当前可观察问题；
AI 能否可靠完成批改，哪些批改需要老师确认或手动完成；
系统最终向学生发送了什么批改和订正任务；
学生收到批改后是否提交订正，订正前后发生了什么可观察变化；
同一份作业中是否出现具有教学价值的重复表现；
每条作业事件来自哪些作业记录。

### 1.2 整体处理流程

以下为完整业务路径；订正并非所有作业必经环节。首次表现事件可在首次分析及必要追问完成后发布，无需等待订正。

整体处理流程：

```text
老师发布作业，建立作业及题目记录
        ↓
学生首次提交作业
        ↓
获取或动态生成 Question Model
        ↓
AI + 现有数学工具分析实际步骤及技能表现
        ↓
判断诊断证据是否充分
├── 充分 → 使用当前有效 AI Analysis
└── 不足 → 必要时生成 Diagnostic Hypothesis 和 Diagnostic Probe
           → 学生回答（默认1次，单题最多2次）或进入教师兜底
           → 保存 Diagnostic Response、更新 AI Analysis
        ↓
最新有效 AI Analysis
        ├── 首次表现 / 重复模式 Event + Skill Evidence → Event Pool
        ↓
生成 AI 批改草稿及可选 Student Task
        ↓
按 handlingType 处理并完成必要教师审核
        ↓
老师发送整份作业批改，冻结 Sent Version
        ↓
学生按需提交订正（没有订正则不产生订正事件）
        ↓
分析 Correction Submission，比较首次与订正表现
        ↓
反馈响应 Event + 新 Skill Evidence → Event Pool
        ↓
Student Skill State / Context（下游模块）
```

## 2. 数据范围

本模块只处理作业场景数据。

当前包含：

作业及其中的题目；
学生首次提交的答案和解题过程；
学生作答的原始图片、笔迹或结构化输入；
AI / 现有数学工具对学生答案的分析结果；
Diagnostic Hypothesis；
Diagnostic Probe；
学生 Diagnostic Response；
AI 生成的初步批改；
老师确认、修改或手动完成的最终批改；
最终实际发送给学生的批改版本；
可选的学生订正任务；
学生收到批改后的订正提交；
作业处理过程中的状态和版本；
最终作业事件及其内嵌 Skill Evidence。

其中：

学生首次提交不得被后续 Diagnostic Response 或订正覆盖；
AI 作答分析属于中间分析结果，不等于正式作业事件；
Diagnostic Hypothesis 属于中间诊断假设，不等于正式作业事件；
Diagnostic Probe 本身属于系统行为，不是学生表现事件；
学生对 Diagnostic Probe 的实际回答属于可观察业务事实，可以作为后续 Homework Event 的来源；
AI 批改草稿不等于学生实际收到的批改；
涉及反馈的作业事件必须以学生实际收到的最终版本为准；
学生查看批改、打开订正页面等系统操作本身不构成学生表现事件；
最终作业事件需要保留事件来源 sourceRefs。

## 3. 数据处理层级

作业数据分为三个主要层级：

作业业务记录
↓
作答 / 诊断 / 批改分析数据
↓
作业事件

### 3.1 作业业务记录

作业业务记录用于保存真实发生的作业流程。

包括：

作业；
作业中的题目；
某名学生的本次作业；
某名学生本次作业中的某一道题；
学生首次提交；
Diagnostic Probe；
Diagnostic Response；
学生订正提交；
AI 初步批改；
老师最终批改；
Student Task；
作业状态；
最终批改发送记录。

这些记录属于底层业务事实。

### 3.2 作答、诊断和批改分析数据

AI 或现有数学工具可以基于学生提交及 Diagnostic Response 产生中间分析结果，例如：

answerStatus；
正确步骤；
错误步骤；
首个关键错误候选；
可观察问题；
Diagnostic Hypothesis；
跨题重复模式候选；
订正前后变化；
分析置信度；
是否需要继续诊断；
是否需要老师确认。

这些分析用于：

生成 Diagnostic Probe；
更新 Diagnostic Hypothesis；
生成初步批改；
判断批改处理类型；
帮助老师审核；
判断是否形成正式作业事件。

分析结果本身不直接等于正式事件。

### 3.3 作业事件

作业事件是从作业业务记录和分析结果中提取出的、具有教学意义的客观事实。有效技能证据也属于需保留的教学事实，不以错误或异常为唯一筛选条件。

例如：

学生首次提交时将3(x+2)展开为3x+2，括号内第二项未乘3。

学生在第 8、12、15 题中均未确认直角条件便使用勾股定理。

学生首次提交中列式错误；在诊断追问中表示无法判断总价和数量之间应使用何种运算关系。

学生收到相关批改后，在订正中补充了直角条件并重新完成第 12 题。

作业事件可以描述：

学生首次作答中的关键表现（支持程度单独记录）；
学生在 Diagnostic Probe 中实际表达出的可观察回答；
多道题中重复出现的具体表现；
学生收到最终批改后发生的订正变化。

作业事件不得直接描述：

学生已经掌握某个知识点；
学生长期不会某项能力；
学生粗心；
学生不认真；
学生理解能力差；
某个 Diagnostic Hypothesis 已经被证明为长期事实；
本次批改已经证明有效；
某种教学方式应该保留或调整。

因此：

作业事件
= 可观察的作业表现、回答和变化

作业事件
≠ 长期学习判断
≠ Diagnostic Hypothesis
≠ 批改效果结论
≠ 教学策略判断
≠ Lesson Kit 调整建议

## 4. 作业采集与提交版本

### 4.1 平板 / 电子笔作业

系统可以保存：

原题；
正式答案；
草稿；
矢量笔迹；
笔迹顺序；
擦除和撤销；
多次保存或提交；
已发生的 AI 或老师支持记录；
正式提交时间。

只有真实采集到的数据才能用于学生作答过程分析。

### 4.2 结构化在线作答

对于选择题、填空题、结构化数学输入等，可以直接保存：

questionId；
学生答案；
输入过程；
提交版本；
提交时间；
客观判分结果。

### 4.3 纸质拍照作业

系统可以处理：

页面校正；
题目匹配；
解答区域切分；
手写文字识别；
数学公式识别；
图形识别；
最终答案提取；
主要步骤提取；
首次提交与订正版本匹配。

纸质拍照通常无法可靠恢复：

真实书写顺序；
停顿；
擦除过程；
学生是否使用外部帮助。

不得根据不存在的数据强行推断这些行为。

### 4.4 Submission 版本原则

学生每次正式提交都保存为独立 Submission。

当前至少支持：

initial
correction

业务关系为：

Initial Submission
↓
必要时 Diagnostic Probe
↓
老师发送最终批改
↓
Correction Submission

Diagnostic Response 不属于 Submission。

首次提交不得被 Diagnostic Response 或订正版本覆盖。

当前版本不包含：

首次提交
→ Feedback
→ 再提交
→ 再 Feedback
→ 再提交

这类多轮支持流程。

Diagnostic Probe 属于首次提交后的诊断补充，不属于多轮订正。

## 5. 作业核心数据关系

### 5.1 数据层级

系统以以下四个核心层级组织作业数据：

assignment
作业

↓

assignmentQuestion
作业中的一道题

↓

studentAssignment
某名学生的本次作业

↓

studentAssignmentQuestion
某名学生本次作业中的某一道题

整体关系：

Assignment
├── AssignmentQuestion
│
└── StudentAssignment
└── StudentAssignmentQuestion
├── Initial Submission
├── AI Analysis
├── Diagnostic Hypothesis
├── Diagnostic Probe
├── Diagnostic Response
├── Feedback Item
├── Student Task
├── Correction Submission
└── Homework Events

studentAssignmentQuestion 是关联某名学生一次具体作业题全过程的核心业务对象。

### 5.2 assignmentQuestion

老师发布作业时，需要保存本次作业中的具体题目。

```json
{
  "assignmentQuestionId": "assignment_question_012",
  "assignmentId": "assignment_001",
  "questionId": "question_012",
  "questionModelId": null,
  "questionOrder": 12,
  "score": 5,
  "requiresProcess": true,
  "targetTopicIds": ["solving_linear_equation"],
  "targetSkillIds": ["expand_parentheses"]
}
```

其中：

questionId 指向具体题目实例，可由老师上传或运行时登记，不要求预先存在于题库；
questionModelId（可为空）关联已生成的题目模型，新题调用上游运行时题目建模；
questionOrder 表示本题在本次作业中的位置；
requiresProcess 表示本次作业是否要求评价解题过程；
targetTopicIds 表示本次作业该题关联的目标 Topic；
targetSkillIds 表示本次作业希望重点观察的 Skill，不代表学生实际使用过这些技能。旧 knowledgePointIds / capabilityIds 须按数学含义重新映射，不能直接改名复用旧值。

同一道题可以出现在不同作业中，因此本次作业特有的要求应保存在 assignmentQuestion 中。

### 5.3 studentAssignment

每名学生对应一份独立的作业记录。

```json
{
  "studentAssignmentId": "student_assignment_001",
  "assignmentId": "assignment_001",
  "studentId": "student_001",
  "courseId": "course_001",
  "status": "teacher_review_pending",
  "firstSubmittedAt": "datetime",
  "feedbackSentAt": null,
  "correctionCompletedAt": null,
  "createdAt": "datetime",
  "updatedAt": "datetime"
}
```

studentAssignment 管理整份学生作业的业务状态。

### 5.4 studentAssignmentQuestion

系统以：

学生

- 本次作业
- 题目

为范围建立唯一的学生作业题目记录。

唯一标识：

studentAssignmentQuestionId

例如：

```json
{
  "studentAssignmentQuestionId": "saq_001_012",
  "studentAssignmentId": "student_assignment_001",
  "assignmentQuestionId": "assignment_question_012",
  "questionId": "question_012",
  "firstSubmissionId": "submission_012_v1",
  "latestSubmissionId": "submission_012_v2",
  "latestAnalysisRecordId": "analysis_012_v2",
  "diagnosticProbeIds": ["probe_001"],
  "feedbackItemIds": ["feedback_012"],
  "studentTaskIds": ["task_012"],
  "relatedHomeworkEventIds": ["homework_event_001"],
  "createdAt": "datetime",
  "updatedAt": "datetime"
}
```

产品要求是：

同一名学生在同一次作业中对同一道题产生的提交、分析、诊断追问、Diagnostic Response、批改、学生任务、订正和事件，必须能够通过同一个 studentAssignmentQuestionId 关联。

### 5.5 Submission

Initial Submission

```json
{
  "submissionId": "submission_012_v1",
  "studentAssignmentQuestionId": "saq_001_012",
  "submissionType": "initial",
  "versionNumber": 1,
  "answerContent": {
    "finalAnswer": "13/3",
    "steps": [
      {
        "stepId": "step_001",
        "content": "3(x+2)=15"
      },
      {
        "stepId": "step_002",
        "content": "3x+2=15"
      },
      {
        "stepId": "step_003",
        "content": "3x=13"
      }
    ]
  },
  "rawAssetRefs": [
    {
      "type": "handwriting_image",
      "id": "asset_012_v1"
    }
  ],
  "submittedAt": "datetime"
}
```

Correction Submission

```json
{
  "submissionId": "submission_012_v2",
  "studentAssignmentQuestionId": "saq_001_012",
  "submissionType": "correction",
  "versionNumber": 2,
  "previousSubmissionId": "submission_012_v1",
  "triggerFeedbackItemIds": ["feedback_012"],
  "answerContent": {
    "finalAnswer": "3",
    "steps": []
  },
  "submittedAt": "datetime"
}
```

Correction Submission 必须关联：

订正前的 Submission；
触发此次订正的最终 Feedback Item。

## 6. AI 作答分析与诊断追问

### 6.1 作答分析目标

学生首次提交后，先获取有效 Question Model，再由 AI 与现有数学工具分析每道题。新题动态建模并复用有效模型；无法建模、验证或映射时保留原始内容，不阻断作业流程。

至少包括：

判断答案状态；
识别主要解题步骤；
判断本题是否要求展示完整过程；
识别已经正确完成的部分；
识别错误、遗漏或无法判断的部分；
在能够可靠判断时定位首个关键错误候选；
识别可用于同一份作业内跨题比较的具体模式候选；
输出分析置信度；
判断当前证据是否足以描述关键问题；
证据不足时生成 Diagnostic Hypothesis；
判断是否需要 Diagnostic Probe。

答案状态至少包括：

correct
partially_correct
incorrect
unanswered
unable_to_judge

### 6.1.1 题目建模、数学验证与技能映射

- 调用上游 Question Model 获取题意、候选解法及步骤；新题运行时建模，合法替代解法动态验证，不要求与参考解法一致。
- 解析学生实际步骤，优先用 SymPy 等现有数学工具验证表达式、运算及方程等价性；不自研完整数学引擎。
- 将已观察操作映射到有效 Skill、Task Feature；出现错误时匹配 Error Pattern。无法可靠映射时保留描述与未映射状态，不创建正式 ID。
- 区分首个关键错误、后续衍生错误及前序错误基础上的局部正确操作。不能因整题错误将所有技能标为错误，也不能因答案正确推断全部中间步骤正确。
- 题目涉及技能、作业目标技能与学生实际表现三者分开。数学验证状态与技能映射可靠性分开；验证失败或无法验证时不强行输出确定结论。
- 根据真实支持记录判定 supportLevel；没有提示记录不等于独立，纸质作业无法确认帮助情况时使用 unknown。

### 6.2 AI Analysis Record

AI / 现有数学工具的分析结果需要单独保存。

```json
{
  "analysisRecordId": "analysis_012_v1",
  "studentAssignmentQuestionId": "saq_001_012",
  "submissionId": "submission_012_v1",
  "answerStatus": "incorrect",
  "supportLevel": "unknown",
  "stepAnalysis": [
    {
      "stepId": "step_001",
      "status": "valid"
    },
    {
      "stepId": "step_002",
      "status": "invalid",
      "validationStatus": "invalid",
      "skillIds": ["expand_parentheses"],
      "taskFeatureIds": ["positive_outer_coefficient"],
      "errorPatternIds": ["distribution_term_omitted"],
      "observableIssue": "将 3(x+2) 展开为 3x+2"
    }
  ],
  "firstCriticalErrorCandidate": {
    "stepId": "step_002",
    "observableIssue": "括号内第二项未乘以 3"
  },
  "knowledgeBaseVersion": 1,
  "questionModelId": "qm_012",
  "questionModelVersion": 1,
  "candidateErrorPatternIds": ["distribution_term_omitted"],
  "diagnosticEvidenceStatus": "sufficient",
  "confidence": 0.95,
  "analysisVersion": 1,
  "createdAt": "datetime"
}
```

分析记录可以包含：

整体答案状态；
正确步骤；
错误步骤；
首个关键错误候选；
可观察问题；
已映射 Error Pattern ID 或未分类错误描述；
候选 Skill Evidence（见第12章）；
Diagnostic Hypothesis；
判断置信度；
当前诊断证据是否充分；
是否建议 Diagnostic Probe；
模型或现有数学工具版本。

`candidateSkillEvidence` 可按第12.3节公共字段保存候选证据；证据未确认前不得进入累计状态统计。候选 ID 应根据实际行为与 Skill 保持稳定，正式事件发布时确认其有效版本。

分析结果属于中间数据，不直接等于正式 Homework Event。每个版本应保留原始行为引用；教师修正分析时形成新有效版本，不能改写原始提交。题目模型不可保存学生的作答或诊断结论。

### 6.3 诊断证据充分性判断

完成首次 AI Analysis 后，系统判断：

当前已有作答数据是否足以支持后续批改和教学分析。

输入可以包括：

最终答案；
解题步骤；
正确 / 错误步骤；
首个关键错误候选；
尝试次数；
Hint 使用；
作答时间；
同一份作业内相关题目表现；
近期相关 Homework Event。

输出至少包括：

sufficient
insufficient
sufficient

表示现有证据已经足以描述当前可观察问题。

例如：

学生正确建立方程，但展开括号时未将 3 乘到第二项。

此时不需要额外追问。

insufficient

表示当前错误存在多个合理解释，已有数据不足以判断关键问题。

例如：

学生最终列式错误，但无法判断是没有识别数量关系，还是在设未知量时已经出现偏差。

此时可以进入 Diagnostic Probe。

### 6.4 Diagnostic Hypothesis

当诊断证据不足时，系统可以生成一个或多个候选 Diagnostic Hypothesis。

Diagnostic Hypothesis 用于表示：

系统当前认为可能存在的若干解释。

例如：

```json
{
  "hypothesisId": "hypothesis_001",
  "studentAssignmentQuestionId": "saq_001_012",
  "analysisRecordId": "analysis_012_v1",
  "hypothesisType": "quantity_relationship_issue",
  "description": "学生可能未正确识别题目中的数量关系",
  "confidence": 0.42
}
```

第一版可以支持：

reading_comprehension_issue
unknown_variable_issue
quantity_relationship_issue
equation_setup_issue
condition_identification_issue
calculation_issue
insufficient_evidence
other

具体枚举后续可按学科扩展。

Diagnostic Hypothesis：

属于中间分析结果；
可以被 Diagnostic Response 更新；
不等于正式 Homework Event；
不直接写入 Context；
不允许被描述成长期学生能力结论。

### 6.5 Diagnostic Probe 触发条件

满足以下情况之一时，可以触发 Diagnostic Probe：

当前错误存在多个合理解释；
同类问题重复出现，但关键原因仍无法定位；
当前判断会明显影响后续 Feedback 内容；
当前判断可能明显影响后续 Planning；
当前分析置信度不足以生成可靠 Feedback；
需要区分两个或多个 Diagnostic Hypothesis。

以下情况默认不触发：

明确的简单计算错误；
已有解题步骤足以定位问题；
明显笔误或格式问题；
低价值错误；
当前题已完成 Diagnostic Probe；
学生已经达到本次最多追问次数。

系统不得因为“学生答错”本身自动触发 Diagnostic Probe。

### 6.6 Diagnostic Probe 定义

Diagnostic Probe 用于：

当已有作答数据不足时，通过最少的额外交互补充诊断证据。

Diagnostic Probe：

不是 AI Tutor 长对话；
不是 Feedback；
不是 Student Task；
不是 Correction；
不用于重新教学整道题；
不直接告诉学生答案。

一次 Probe 默认只问 1 个问题。

单题最多追问 2 次。

### 6.7 Diagnostic Probe 类型

第一版支持：

self_report_choice

用于快速获得学生主观感受。

例如：

你刚刚最不确定的是哪一步？

读题；
找数量关系；
列方程；
计算；
我不确定。
concept_check

用于验证具体数学概念或关系。

例如：

这道题中，总价和数量之间是什么关系？

用于区分：

数量关系理解问题；
后续列式问题；
计算问题。
short_explanation

用于学生简单解释自己的思路。

例如：

你为什么把这个量设成 x？

只在选择式问题不足以区分候选 Hypothesis 时使用。

### 6.8 Probe 问题选择原则

系统不应随机生成追问。

应该优先选择：

对当前候选 Diagnostic Hypothesis 具有最高区分价值的问题。

例如当前候选：

unknown_variable_issue
quantity_relationship_issue
equation_setup_issue

系统应选择能够区分“未知量定义”和“数量关系识别”的问题。

不建议生成：

你为什么做错了？

这类泛化问题。

### 6.9 Diagnostic Probe Record

```json
{
  "diagnosticProbeId": "probe_001",
  "studentAssignmentQuestionId": "saq_001_012",
  "analysisRecordId": "analysis_012_v1",
  "probeSequence": 1,
  "probeType": "concept_check",
  "prompt": "总价和数量之间是什么关系？",
  "targetHypothesisIds": ["hypothesis_001", "hypothesis_002"],
  "status": "answered",
  "createdAt": "datetime",
  "answeredAt": "datetime"
}
```

状态至少包括：

generated
shown
answered
skipped
expired

### 6.10 Diagnostic Response

学生完成追问后，需要保存实际回答。

```json
{
  "diagnosticResponseId": "diagnostic_response_001",
  "diagnosticProbeId": "probe_001",
  "studentAssignmentQuestionId": "saq_001_012",
  "responseType": "multiple_choice",
  "responseContent": "不知道是乘法还是加法",
  "submittedAt": "datetime"
}
```

Diagnostic Response：

属于真实作业业务记录；
不属于 Submission；
不覆盖 Initial Submission；
可以作为后续 AI Analysis 的输入；
可以作为正式 Homework Event 的 sourceRefs；
不得单独被解释为长期学生能力结论。

### 6.11 Diagnostic Probe 结束条件

满足任一条件时结束：

当前证据已经足够区分主要 Hypothesis；
已完成 2 次追问；
学生连续回答“不确定”；
学生跳过追问；
继续追问信息价值较低；
当前问题已经需要教师进一步判断。

### 6.12 Diagnostic Probe 后重新分析

收到 Diagnostic Response 后，系统重新分析当前题目。

推荐保存新的 Analysis Version，而不是覆盖旧版本。

例如：

AI Analysis v1
↓
Diagnostic Probe
↓
Diagnostic Response
↓
AI Analysis v2

新的 Analysis 可以更新：

Diagnostic Hypothesis；
Hypothesis confidence；
firstCriticalErrorCandidate；
observableIssue；
diagnosticEvidenceStatus；
Feedback 生成条件；
是否需要教师确认。

例如：

Probe 前：

quantity_relationship_issue 0.38
equation_setup_issue 0.34
calculation_issue 0.28

Probe 后：

quantity_relationship_issue 0.84
equation_setup_issue 0.10
calculation_issue 0.06

后续 Feedback 必须使用：

最新有效 AI Analysis。

追问只补充证据，不覆盖首次作答。自我报告可以成为 Event 内容，但不等于数学操作正确或错误的技能证据；实际数学回答经验证后可形成独立证据，作答类型为 diagnostic_response。追问中的提示影响支持程度，不能当作新题独立作答。

### 6.13 教师确认兜底

如果完成最多 2 次 Diagnostic Probe 后仍无法可靠判断，可以标记：

teacher_confirmation_required = true

系统可以向老师展示：

当前已经确认的事实；
当前仍无法区分的候选问题；
学生的 Diagnostic Response；
建议老师进一步询问的问题。

例如：

当前无法区分“数量关系识别问题”和“列式表达问题”。

建议老师下次课确认：

“你做这道题时，为什么先写这个式子？”

系统不得为了避免教师确认而强行选择某个 Diagnostic Hypothesis。

## 7. Feedback Item 与 Student Task

### 7.1 Feedback Item

系统基于：

最新有效 AI Analysis

为学生生成一个或多个 feedbackItem。

一个 Feedback Item 表示：

针对学生一个具体作业问题，系统最终准备向学生反馈什么。

一个 Feedback Item 可以关联：

一道题；
多道出现相同具体问题的题目。

例如：

```json
{
  "feedbackItemId": "feedback_001",
  "studentAssignmentQuestionIds": ["saq_001_008", "saq_001_012", "saq_001_015"],
  "sourceAnalysisRecordIds": ["analysis_012_v2"],
  "handlingType": "teacher_confirmation",
  "status": "pending_confirmation",
  "aiDraft": {
    "feedbackContent": "使用勾股定理前，需要先确认当前三角形是否为直角三角形。",
    "studentTask": {
      "required": true,
      "taskType": "retry_question",
      "instruction": "请标出第 12 题中的直角条件，并重新完成本题。"
    }
  }
}
```

### 7.2 Feedback Content

Feedback Content 用于告诉学生：

哪个位置需要关注；
当前答案具体存在什么问题；
哪个条件、步骤或依据需要检查；
哪些部分已经正确；
哪些过程仍需要补充。

例如：

使用勾股定理前，需要先确认当前三角形是否为直角三角形。

Feedback 可以对应文字、手写、语音、标记等不同表现形式，但本章不规定具体 UI。

### 7.3 Student Task

Student Task 用于告诉学生：

收到 Feedback 后，需要完成什么具体订正动作。

Student Task 为可选内容。

当前版本可以支持：

correct_from_step
retry_question
supplement_reasoning
answer_guiding_question

例如：

请标出题目中的直角条件，并重新完成本题。

不是每一个 Feedback Item 都必须包含 Student Task。

### 7.4 Diagnostic Probe 与 Student Task 区别

二者必须明确区分。

Diagnostic Probe

发生在：

Initial Submission
↓
AI Analysis
↓
Diagnostic Probe

目的：

补充诊断证据。

特点：

发生在正式 Feedback 之前；
默认 1 次，最多 2 次；
不负责教学和订正；
不进入 Correction Submission 流程。
Student Task

发生在：

Feedback Sent
↓
Student Task
↓
Correction Submission

目的：

让学生根据正式 Feedback 完成订正动作。

因此：

Diagnostic Probe
≠ Student Task

### 7.5 Feedback 与 Student Task 的业务关系

Feedback Content 和可选 Student Task 共同组成一个完整 Feedback Item。

老师处理一个需要确认的 Feedback Item 时，同时决定：

最终 Feedback Content；
是否包含 Student Task；
Student Task 的具体内容。

### 7.6 Student Task 生成原则

当前版本 Student Task 只服务于本次作业订正。

常见情况包括：

从错误步骤继续订正

当能够明确定位影响后续解答的错误步骤时，可以要求学生从该位置继续订正。

重新完成整题

当解题方向、数学模型、公式或关键起点存在明确问题，局部修改不足以完成当前题目时，可以要求重新完成整题。

补充关键过程

当：

最终答案可能正确；
本题要求展示过程；
当前提交缺少必要步骤、条件或推理依据；

可以要求补充关键过程。

回答关键条件后订正

当学生使用公式、定理或判定方法，但当前解答没有体现必要条件时，可以要求学生先确认条件，再完成订正。

多题存在相同具体问题

当同一学生在多道题中出现相同具体问题时：

不为每道题机械生成相同 Student Task；
可以形成一个关联多道题的 Feedback Item；
可以选择一道或少量代表题要求学生订正。

无法可靠判断时，不强制生成 Student Task。

## 8. 批改处理决策

每一个需要反馈的 Feedback Item 都具有一个 handlingType。

第一版包括：

auto
teacher_confirmation
manual

### 8.1 auto

表示 AI 可以可靠完成该 Feedback Item，老师无需逐项确认。

典型情况包括：

明确计算错误；
明确符号错误；
去括号、移项、通分等程序性错误；
漏写单位；
简单步骤缺失；
标准答案唯一且过程明确的基础题。

业务规则：

AI 生成 aiDraft；
系统可以直接形成待发送 finalVersion；
老师在整份作业发送前仍然可以修改或删除；
不需要老师逐项执行确认动作；
不会因为属于 auto 而提前发送给学生。

### 8.2 teacher_confirmation

表示 AI 已经形成完整 Feedback Item，但该内容需要老师确认后才能进入最终发送版本。

典型情况包括：

同一种问题在多道题中重复出现；
涉及本次作业的重要教学目标；
答案正确但关键过程或依据缺失；
学生使用非标准但可能成立的方法；
AI 准备要求学生重新完成重要题目；
Student Task 是否必要存在一定不确定性；
Diagnostic Probe 后仍存在一定诊断不确定性，但 AI 已经能够形成候选 Feedback。

老师处理后可以：

confirm
或
switch_to_manual

### 8.3 manual

表示当前 AI 无法可靠完成正式批改，需要老师处理后才能形成 Final Version。

典型情况包括：

手写、公式或图形识别失败；
学生答案与题目区域无法可靠匹配；
关键内容缺失；
AI 无法确认非标准解法是否成立；
几何证明中的关键推理无法可靠验证；
开放题、多解题缺少明确自动评价依据；
题目或参考答案本身可能存在问题；
AI 无法确定答案状态；
完成 Diagnostic Probe 后仍无法确定应给学生什么 Feedback。

## 9. 作业批改工作流

### 9.1 AI 分析与批改完成

学生完成 Initial Submission 后：

StudentAssignment
↓
ai_grading
↓
逐题 AI Analysis v1
↓
必要时 Diagnostic Probe
↓
Diagnostic Response
↓
最新 AI Analysis
↓
生成 Feedback Item
↓
确定 handlingType

同一份 StudentAssignment 中可以同时存在：

auto
teacher_confirmation
manual

三种 Feedback Item。

### 9.2 老师审核

老师只需要人工处理：

teacher_confirmation
manual

类型的 Feedback Item。

对于 auto：

不要求逐项确认；
在发送前仍允许老师修改；
老师修改后以修改后的版本作为 Final Version。

老师审核的业务目标是：

为所有需要发送的 Feedback Item 确定最终的 Final Version。

### 9.3 AI Draft 与 Final Version

每个 Feedback Item 需要分别保存：

aiDraft
finalVersion

老师修改或删除 AI Draft 后：

后续所有业务流程和事件提取都必须以 Final Version 为准。

不得将已经被老师删除或替换的 AI Draft 当作学生实际收到的内容。

### 9.4 StudentAssignment 状态

整份学生作业至少支持：

not_started
in_progress
submitted
ai_grading
diagnostic_pending
diagnostic_in_progress
teacher_review_pending
teacher_review_in_progress
ready_to_send
feedback_sent
correction_in_progress
correction_completed

其中：

diagnostic_pending
diagnostic_in_progress

仅在存在 Diagnostic Probe 时使用。

核心状态流可以是：

submitted
↓
ai_grading
↓
必要时 diagnostic_pending
↓
diagnostic_in_progress
↓
继续 ai_grading
↓
teacher_review_pending
↓
teacher_review_in_progress
↓
ready_to_send
↓
feedback_sent
↓
correction_in_progress
↓
correction_completed

并不是所有 StudentAssignment 都必须实际经过每个中间状态。

### 9.5 ready_to_send 判定

StudentAssignment 只有满足以下条件才能进入：

ready_to_send

条件包括：

所有需要完成的 Diagnostic Probe 已完成、跳过或进入教师兜底；
所有 teacher_confirmation Feedback Item 已完成确认或转为 manual 后完成处理；
所有 manual Feedback Item 已完成老师处理；
所有最终需要发送的 Feedback Item 已存在 Final Version；
当前作业不存在阻止发送的未完成人工处理项。

ready_to_send 表示：

这份学生作业已经具备发送条件。

不表示：

批改已经发送。

### 9.6 批改发送

批改必须经过一个独立的发送动作。

业务关系：

Feedback Item 被确认
≠
Feedback 被发送

只有老师执行整份作业发送后：

ready_to_send
↓
send_feedback
↓
feedback_sent

学生才能收到本次作业的正式 Feedback。

### 9.7 发送版本冻结

发送发生时，需要保存：

学生本次实际收到的 Feedback Version。

至少需要区分：

AI Draft
↓
Final Version
↓
Sent Version

其中：

aiDraft = AI 最初生成内容；
finalVersion = 发送前老师最终确定的内容；
sentVersion = 某次实际已经发送给学生的不可变版本。

## 10. 学生订正工作流

### 10.1 Student Task 记录

Student Task 和 Feedback Item 一起确认和发送，但任务执行状态单独保存。

```json
{
  "studentTaskId": "task_012",
  "feedbackItemId": "feedback_012",
  "studentAssignmentQuestionIds": ["saq_001_012"],
  "taskType": "retry_question",
  "instruction": "请写出支持使用勾股定理的条件，再重新完成本题。",
  "status": "completed",
  "assignedAt": "datetime",
  "completedAt": "datetime",
  "resultSubmissionId": "submission_012_v2"
}
```

状态至少包括：

draft
assigned
viewed
in_progress
completed
cancelled

业务规则：

查看 Student Task 不等于完成；
没有 Student Task 时不创建空任务记录；
Student Task 本身不是学生表现 Event；
Task 只有关联实际 Correction Submission 后，才能视具体任务要求而判定是否完成。

### 10.2 Correction Submission

学生根据 Feedback 完成订正后：

新建 correction Submission；
不覆盖 Initial Submission；
通过 previousSubmissionId 关联订正前版本；
通过 triggerFeedbackItemIds 关联触发本次订正的 Feedback。

当前处理链路：

Initial Submission
↓
Diagnostic Probe（可选）
↓
Sent Feedback
↓
Correction Submission

### 10.3 订正比较

系统对：

Initial Submission
↔
Correction Submission

进行比较。

重点判断：

最终答案是否变化；
关键步骤是否变化；
Feedback 所针对的问题是否发生变化；
是否出现新的可观察问题。

订正提交须重新分析其真实步骤，使用同一 Question Model（或有效更新版本），生成新的候选 Skill Evidence。比较时以实际 Sent Version 为准，订正证据不覆盖首次证据。

当前版本只做一次：

Initial
→
Feedback
→
Correction

不自动继续形成新一轮提示和订正。

## 11. 作业事件提取

### 11.1 事件提取输入

作业事件提取可以使用：

Initial Submission；
Initial Submission 的 AI Analysis；
Diagnostic Response；
Probe 后更新的 AI Analysis；
同一份作业内其他题目的 Initial Submission 和 Analysis；
学生实际收到的 Sent Feedback；
学生实际收到的 Student Task；
Correction Submission；
Initial 与 Correction 的可观察差异；
assignmentQuestion 的目标 Topic 和 Skill；
Question Model、数学验证结果及知识底座。

不直接使用：

课堂原始数据；
Classroom Event；
Context；
Lesson Kit Planning。

跨课堂、跨作业的技能证据聚合由 Student Skill State 完成；相关事件的教学语境整合由 Context 完成。

以下行为本身不构成学生表现 Event：

AI 生成 Diagnostic Hypothesis；
系统生成 Diagnostic Probe；
AI 生成 Feedback；
老师确认 Feedback；
老师修改 Feedback；
老师发送 Feedback；
学生查看 Feedback；
学生打开订正页面；
Student Task 被系统设置为 assigned。

学生实际提交的 Diagnostic Response 可以作为学生表现证据来源。

### 11.2 正式作业事件类型

当前版本仍只提取三类正式 Homework Event：

homework_initial_performance
homework_repeated_pattern
homework_response_to_feedback

不单独新增：

homework_diagnostic_response

Diagnostic Response 作为业务记录和 sourceRefs 使用。

当前不包含：

homework_verification_performance

也不生成迁移、多轮支持或验证类 Event。

### 11.3 homework_initial_performance

事件定义

记录学生在收到本次作业 Feedback 之前，Initial Submission 及必要 Diagnostic Response 中具有后续教学价值的关键表现。

它回答：

学生首次提交及必要诊断补充中，出现了什么可观察表现？

不要求每道题单独生成该 Event，但所有可用技能证据必须被最终 Event 承载，包括普通正确表现。

可以生成的情况

例如：

题目对应本次作业的重要教学目标；
能够识别影响后续解答的关键问题；
Diagnostic Response 补充了重要的可观察信息；
学生部分正确，且正确部分具有教学价值；
学生采用了具有代表性的解题方式；
同一学生在相关题目中的表现存在明显差异；
该表现本身具有足够后续分析价值。

以下情况若存在有效技能证据，仍须进入承载该证据的 Event；若没有有效技能证据且无其他教学价值，可只保存底层结果：

普通单题正确；
单次简单计算错误；
轻微格式问题；
不影响后续分析的单位或书写问题；
无法明确描述问题的低置信度分析。
Event 示例 1

```json
{
  "eventId": "homework_event_001",
  "eventSource": "homework",
  "eventType": "homework_initial_performance",
  "studentIds": ["student_001"],
  "courseId": "course_001",
  "lessonId": "lesson_001",
  "topicIds": ["solving_linear_equation"],
  "skillIds": ["expand_parentheses"],
  "knowledgeBaseVersion": 1,
  "questionIds": ["question_012"],
  "observableSummary": "学生首次提交中将3(x+2)展开为3x+2，括号内第二项未乘3。",
  "sourceRefs": [
    {
      "sourceType": "homework_submission",
      "sourceId": "submission_012_v1"
    },
    {
      "sourceType": "homework_analysis",
      "sourceId": "analysis_012_v1"
    }
  ],
  "occurredAt": "datetime",
  "confidence": 0.95,
  "eventPayload": {
    "skillEvidence": [
      {
        "evidenceId": "se_hw_012_001",
        "studentId": "student_001",
        "questionId": "question_012",
        "skillId": "expand_parentheses",
        "performance": "incorrect",
        "supportLevel": "unknown",
        "taskFeatureIds": ["positive_outer_coefficient"],
        "errorPatternIds": ["distribution_term_omitted"],
        "attemptType": "initial",
        "observableBehavior": "将3(x+2)展开为3x+2",
        "evaluationBasis": "original_task",
        "validationStatus": "invalid",
        "observedAt": "datetime",
        "sourceRefs": [
          {
            "sourceType": "homework_submission",
            "sourceId": "submission_012_v1",
            "submissionVersion": 1,
            "stepId": "step_002"
          }
        ]
      }
    ]
  }
}
```

Event 示例 2：包含 Diagnostic Response（应用题建模技能未覆盖，仅保留事实事件）

```json
{
  "eventId": "homework_event_004",
  "eventSource": "homework",
  "eventType": "homework_initial_performance",
  "studentIds": ["student_001"],
  "courseId": "course_001",
  "topicIds": ["linear_equation_applications"],
  "skillIds": [],
  "knowledgeBaseVersion": 1,
  "questionIds": ["question_018"],
  "observableSummary": "学生首次提交中未正确建立数量关系；在诊断追问中表示无法判断题目中的总价和数量应使用加法还是乘法关系。",
  "sourceRefs": [
    {
      "sourceType": "homework_submission",
      "sourceId": "submission_018_v1"
    },
    {
      "sourceType": "diagnostic_response",
      "sourceId": "diagnostic_response_018_001"
    },
    {
      "sourceType": "homework_analysis",
      "sourceId": "analysis_018_v2"
    }
  ],
  "occurredAt": "datetime",
  "confidence": 0.89
}
```

可以写：

学生在诊断追问中表示无法判断两个数量之间应使用何种运算关系。

不能直接写：

学生不理解数量关系。

### 11.4 homework_repeated_pattern

事件定义

记录同一学生在同一份作业的多道独立题目中，重复出现的相同可观察表现。

表现可以包括：

相同错误；
相同关键遗漏；
相同解题策略；
重复出现的有效方法；
多道题中稳定完成的关键步骤。

它回答：

某个具体表现是否在多道题中重复出现？

生成要求

至少满足：

关联两道独立题目；
每道题都有可回溯的 Initial Submission；
不能仅因为几道题都错误就判断为同一模式；
不能仅因为几道题都正确就判断为同一模式；
必须能够描述相同的具体步骤、条件、策略或行为；
Diagnostic Response 可以辅助判断，但不得单独替代多题实际表现；
该重复表现具有形成正式 Event 的价值。

对于已覆盖错误，优先使用稳定 Error Pattern ID 聚合，并核对实际操作和 Task Feature；未分类模式可保留描述，但不得创建正式 Error Pattern ID。

当前第二章只要求处理：

同一份作业内的重复模式。

第二章不负责跨作业聚合。

### 11.5 homework_response_to_feedback

事件定义

记录学生收到本次实际发送的 Feedback 后，Initial Submission 与 Correction Submission 之间发生的关键变化。

它回答：

学生收到此次 Feedback 后，原来的目标问题在订正中发生了什么变化？

当前只比较：

Initial Submission
→
Sent Feedback
→
Correction Submission

Diagnostic Probe 发生在 Sent Feedback 之前，不属于 Feedback Response。

生成条件

至少满足：

Feedback 已经实际发送；
学生提交了 Correction Submission；
Initial 和 Correction 可以进行有效比较；
系统能够识别 Feedback 针对的问题是否发生变化；
该变化具有形成正式 Event 的价值，或订正产生有效技能证据（即使表现未变化也应保留）。

学生只查看 Feedback 而没有提交 Correction 时，不生成该 Event。

学生未完成订正时：

可以保留 Student Task 状态。

不能生成：

学生仍然不会。

学生成功完成原题订正，只能说明：

学生能够根据本次 Feedback 完成原题订正。

不能直接说明：

学生已经能够在新的题目中独立应用。

### 11.6 最终作业事件确认规则

普通题目结果不机械转换为 Event

底层可以保存所有题目的：

correct
incorrect
partially_correct

但不要求每道题单独生成正式 Event。所有可用技能证据必须进入最终 Event；没有有效技能证据且无教学价值的普通结果可仅保留底层记录。

Diagnostic Hypothesis 不直接转换为 Event

例如系统内部存在：

quantity_relationship_issue = 0.78

不能因此直接生成：

学生不理解数量关系。

必须有可观察的 Submission、Diagnostic Response 或其他业务事实支持。

Diagnostic Probe 本身不转换为 Event

系统问了：

“总价和数量之间是什么关系？”

这是系统行为，不是学生表现。

Diagnostic Response 可以作为 Event 来源

学生实际回答：

“我不知道是加还是乘。”

属于可观察业务事实。

可以作为正式 Homework Event 的 sourceRefs。

同一事实不得重复形成多个正式 Event

如果一个具体重复表现已经被完整表达为：

homework_repeated_pattern

不应再机械生成多条表达完全相同事实的 homework_initial_performance。若重复模式 Event 承载原始技能证据，必须保留逐题 evidenceId 及来源；不能只保留重复模式摘要而丢失单次证据。若多个 Event 引用同一行为，使用同一 evidenceId，下游只计一次。

系统操作不转换为学生表现 Event

以下行为不属于学生表现：

AI 生成 Diagnostic Hypothesis；
AI 生成 Diagnostic Probe；
AI 生成 Feedback；
老师确认 Feedback；
老师编辑 Feedback；
老师发送 Feedback；
学生查看 Feedback。
不建立未经观察支持的长期判断

单次错误不能转换为：

学生不会这个知识点。

单次 Diagnostic Response 也不能转换为：

学生长期存在该能力缺陷。

Correction 成功也不能转换为：

学生已经掌握这个知识点。

低置信度分析不强制生成 Event

当：

手写识别不可靠；
解题步骤无法恢复；
非标准解法无法判断；
首个关键错误无法确定；
Diagnostic Probe 后仍存在较大不确定性；
跨题模式只是弱相似；

可以只保留 Analysis Record，不生成正式 Event。

### 11.7 sourceRefs

所有最终 Homework Event 都应尽可能保存事件来源。

第一版可以包括：

homework_submission
homework_analysis
diagnostic_response
feedback_sent_version
student_task
other

例如：

```json
{
  "sourceRefs": [
    {
      "sourceType": "homework_submission",
      "sourceId": "submission_012_v1"
    },
    {
      "sourceType": "diagnostic_response",
      "sourceId": "diagnostic_response_012_001"
    }
  ]
}
```

系统不建立独立 Evidence 数据实体。Skill Evidence 保存于最终 Homework Event 的 `eventPayload.skillEvidence` 数组；AI Analysis 可保存候选证据，但不直接进入技能状态统计。

完整关系：

作业业务记录 / Analysis
↓
sourceRefs
↓
Homework Event（内嵌 Skill Evidence）
↓
Event Pool
├── Student Skill State
└── Context（同时读取技能状态及相关事件）

## 12. 作业 Skill Evidence（技能证据）

### 12.1 作用、输入与输出

将学生每次实际数学表现映射到统一 Skill，供跨课堂和作业的 Student Skill State 聚合。Event 描述一次或一组可观察事实，Skill Evidence 描述其中某名学生在某项技能上的具体表现；两者不等同。

| 类别   | 内容                                                                                                                           |
| ------ | ------------------------------------------------------------------------------------------------------------------------------ |
| 输入   | Initial Submission、Diagnostic Response、Correction Submission、最新有效 AI Analysis、实际支持及 Sent Feedback、Question Model |
| 处理   | 数学验证、技能与任务特征映射、错误匹配、支持程度确认、证据去重                                                                 |
| 输出   | `eventPayload.skillEvidence` 数组                                                                                              |
| 使用方 | Student Skill State、Context                                                                                                   |

### 12.2 证据生成及发布时机

| 阶段               | 处理方式                                                                                                         |
| ------------------ | ---------------------------------------------------------------------------------------------------------------- |
| 首次提交           | 分析实际步骤，生成 initial 候选证据                                                                              |
| 诊断追问           | 数学回答可生成 diagnostic_response 证据；主观自述只记录事实，不判数学表现                                        |
| 首次分析完成       | 必要追问完成、跳过或兜底后，将有效证据写入 homework_initial_performance 或承载该行为的重复模式事件，无需等待订正 |
| 作业重复模式       | 关联至少两道不同题目；保留各题原始 evidenceId，不从模式摘要新增证据                                              |
| 正式订正           | 保存 correction 新证据，按实际反馈及表现生成 homework_response_to_feedback；不覆盖首次证据                       |
| 重新分析或教师纠错 | 保留历史版本及替代关系；只发布当前有效证据，通知下游重新聚合                                                     |

首次分析及重复模式可以分阶段发布，重复模式后续形成时不得重复统计此前已发布的证据。学生没有订正、跳过追问或仅查看反馈，不生成虚假表现。

### 12.3 核心字段及分类

沿用第一章 12.3 的 Skill Evidence 公共结构。

| 字段               | 含义                                 |
| ------------------ | ------------------------------------ |
| evidenceId         | 同一原始行为与 Skill 的稳定标识      |
| studentId          | 实际作答学生                         |
| questionId         | 题目引用，可为空（例如独立概念追问） |
| skillId            | 已确认映射的技能                     |
| performance        | 当前观察到的表现                     |
| supportLevel       | 当前行为获得的支持程度               |
| taskFeatureIds     | 实际操作涉及的任务特征               |
| errorPatternIds    | 已可靠匹配的错误模式                 |
| attemptType        | 作答类型                             |
| observableBehavior | 可观察的实际行为                     |
| evaluationBasis    | 原任务或前序学生步骤的局部判断依据   |
| validationStatus   | 数学验证状态                         |
| observedAt         | 实际行为时间                         |
| sourceRefs         | 原始提交、步骤或诊断回答引用         |

- performance：`correct`、`incorrect`、`partial`、`uncertain`。未观察不创建有效证据；uncertain 不计入确定正确或错误次数。
- supportLevel：`independent`（确认独立）、`hinted`（提示）、`guided`（逐步引导）、`demonstrated`（示范后模仿）、`unknown`（未知）。仅有首次提交或订正记录不能确认支持程度；实际反馈内容明确提供提示时才可标记 hinted 等。未知时保留 unknown。
- attemptType：`initial`、`diagnostic_response`、`correction`、`retry`（公共枚举，本章不新增多轮订正流程）。同题追问和订正不计为不同新题。
- evaluationBasis：`original_task` 或 `prior_student_step`；后者记录前序错误基础上的局部操作。
- validationStatus：`validated`、`partially_validated`、`invalid`、`unverified`。invalid 表示数学操作经验证不成立，不表示技能证据无效。概念回答无法用工具验证时保留 unverified，不伪造工具验证结果；其可用性由可靠的实际内容及审核决定，证据不足则为 uncertain。

### 12.4 示例：首次错误与订正正确

以下为独立的模拟测试作答（订正版本含实际步骤，不是5.5中仅有最终答案的示例），假设数学变形已验证。首次作答的外部支持未知；实际发送的反馈明确提示括号内每项都要乘3，学生订正步骤正确，因此记录提示后完成。

```json
[
  {
    "evidenceId": "se_hw_012_001",
    "studentId": "student_001",
    "questionId": "question_012",
    "skillId": "expand_parentheses",
    "performance": "incorrect",
    "supportLevel": "unknown",
    "taskFeatureIds": ["positive_outer_coefficient"],
    "errorPatternIds": ["distribution_term_omitted"],
    "attemptType": "initial",
    "observableBehavior": "将3(x+2)展开为3x+2",
    "evaluationBasis": "original_task",
    "validationStatus": "invalid",
    "observedAt": "datetime",
    "sourceRefs": [
      {
        "sourceType": "homework_submission",
        "sourceId": "submission_012_v1",
        "submissionVersion": 1,
        "stepId": "step_002"
      }
    ]
  },
  {
    "evidenceId": "se_hw_012_002",
    "studentId": "student_001",
    "questionId": "question_012",
    "skillId": "expand_parentheses",
    "performance": "correct",
    "supportLevel": "hinted",
    "taskFeatureIds": ["positive_outer_coefficient"],
    "errorPatternIds": [],
    "attemptType": "correction",
    "observableBehavior": "将3(x+2)正确展开为3x+6",
    "evaluationBasis": "original_task",
    "validationStatus": "validated",
    "observedAt": "datetime",
    "sourceRefs": [
      {
        "sourceType": "homework_submission",
        "sourceId": "submission_012_v2",
        "submissionVersion": 2,
        "stepId": "step_002"
      },
      {
        "sourceType": "feedback_sent_version",
        "sourceId": "sent_feedback_012"
      }
    ]
  }
]
```

两条证据分别属于首次和订正行为，可由不同 Event 承载；订正成功不证明新题独立完成。

### 12.5 证据边界与去重

| 情况                      | 处理                                         |
| ------------------------- | -------------------------------------------- |
| 最终答案正确但没有步骤    | 保留整题结果，不虚构中间技能证据             |
| 合法替代解法              | 验证真实步骤，不按参考步骤机械判错           |
| 首步错误、后续局部正确    | 分别记录对应技能，标记 prior_student_step    |
| 未匹配错误模式            | 保留错误描述，errorPatternIds 为空           |
| 未覆盖 Skill 或识别不充分 | 保留事件或分析，不进入确定性技能统计         |
| 普通正确步骤              | 有效证据必须保留，避免仅记录错误造成统计偏差 |
| 自述、空白、未提交        | 不推断具体技能正确或错误                     |

去重依据是学生实际行为与 Skill，而不是 Event ID 或分析版本。相同 Submission 版本及步骤、相同 Diagnostic Response 被多个 Event 或 AI Analysis 引用时，共用稳定 evidenceId。不同 Skill 可各有证据，同一次操作匹配多个错误模式不增加错误次数。

同一行为的更新应保留 evidenceId 或明确替代关系，保存历史版本，下游只使用当前有效版本。跨场景聚合规则留给 Student Skill State PRD。

### 12.6 与最终 Homework Event 的接口

最终 Homework Event 使用与第一章 12.6 一致的公共字段：eventId、eventSource、eventType、studentIds、courseId、lessonId（可选）、lessonStepIds（可选）、topicIds、skillIds、questionIds、observableSummary、sourceRefs、relatedEventIds（可选）、occurredAt、confidence、teachingScopeId（已知时）、knowledgeBaseVersion 及 eventPayload。

`topicIds` / `skillIds` 是事件关联，不等于实际技能表现。`eventPayload.skillEvidence` 为有效证据数组，无相关证据时可为空或省略。作业不产生 Teaching Coverage；布置、批改或学生作答均不能证明老师实际讲授过某内容，`teachingCoverage` 为空或省略。

Event 可以覆盖多个题目或多个行为，但各证据须保留独立来源。首次及订正事件与重复模式事件可通过 relatedEventIds 关联，不要求复制证据；若复制，保持同一 evidenceId。每条证据至少由一个当前有效 Event 承载。

本接口与新版第一章保持一致；第三章 Event Pool 和 Student Skill State 仍需迁移，不假定旧接口已兼容。

## 13. AI、数学工具与程序职责

| 能力                                      | 执行方式                  |
| ----------------------------------------- | ------------------------- |
| Assignment / Student / Question 关系保存  | 程序                      |
| studentAssignmentQuestionId 建立和关联    | 程序                      |
| Submission 版本保存                       | 程序                      |
| 结构化客观题基础判分                      | 程序 / 现有数学工具       |
| 手写文字、公式和图形识别                  | OCR / 数学 OCR / 视觉模型 |
| 学生解题步骤分析                          | 现有数学工具 + AI         |
| 正确 / 错误步骤分析                       | 现有数学工具 + AI         |
| 首个关键错误候选                          | 现有数学工具 + AI         |
| 跨题重复模式候选                          | AI / 规则                 |
| Diagnostic Evidence 是否充分              | 规则 + AI                 |
| Diagnostic Hypothesis 生成                | AI / 现有数学工具         |
| Diagnostic Probe 是否触发                 | 规则 + AI                 |
| Diagnostic Probe 问题生成                 | AI                        |
| Probe 次数和状态控制                      | 程序                      |
| Diagnostic Response 保存                  | 程序                      |
| Probe 后 Analysis 更新                    | 现有数学工具 + AI         |
| 是否需要教师进一步确认                    | 规则 + AI                 |
| AI Draft Feedback 生成                    | AI                        |
| Student Task 候选生成                     | AI / 规则                 |
| handlingType 判断                         | 规则 + AI                 |
| AI Draft 保存                             | 程序                      |
| 老师处理结果保存                          | 程序                      |
| Final Version 保存                        | 程序                      |
| Sent Version 冻结                         | 程序                      |
| StudentAssignment 状态管理                | 程序                      |
| Student Task 状态管理                     | 程序                      |
| Correction Submission 保存                | 程序                      |
| Initial / Correction 比较                 | 现有数学工具 + AI         |
| Homework Event 候选生成                   | AI / 现有数学工具         |
| 正式 Event 判定和去重                     | 规则 + AI                 |
| 最终 Event 标准化                         | 程序                      |
| Event Pool 写入                           | 程序                      |
| 运行时题目建模                            | 调用上游模块              |
| Skill / Task Feature / Error Pattern 映射 | AI + 知识底座检索及规则   |
| 支持程度确认                              | AI + 实际提示及反馈记录   |
| 技能证据去重、ID 校验、版本管理           | 程序                      |

## 14. 验收标准

### 14.1 原有流程验收（含接口更新）

- 本模块只处理作业场景的数据和 Homework Event。
- Classroom Event 与 Homework Event 的关联不在本章完成。
- Context 不在本章生成。
- Lesson Kit Planning 不在本章生成。
- 每名学生每道作业题必须能够通过唯一 studentAssignmentQuestionId 关联。
- Initial Submission、AI Analysis、Diagnostic Probe、Diagnostic Response、Feedback、Student Task、Correction 和 Event 必须能够关联到对应 studentAssignmentQuestionId。
- Initial Submission 不得被 Diagnostic Response 或 Correction Submission 覆盖。
- 每次正式订正必须保存为独立 Submission。
- 当前 Submission 至少支持 initial 和 correction。
- Diagnostic Response 不属于 Submission。
- 当前版本不包含多轮 Feedback 后的重复订正。
- AI Analysis Record 不得直接等同于正式 Homework Event。
- Diagnostic Hypothesis 不得直接等同于正式 Homework Event。
- AI Analysis 完成后，系统应能够判断当前诊断证据是否充分。
- 诊断证据不足时允许触发 Diagnostic Probe。
- 系统不得因为单纯答错自动触发 Diagnostic Probe。
- 明确的简单计算错误默认不应触发 Diagnostic Probe。
- Diagnostic Probe 默认 1 次，单题最多 2 次。
- Diagnostic Probe 的问题应服务于区分当前候选 Diagnostic Hypothesis。
- Diagnostic Probe 不应发展成开放式长对话。
- Diagnostic Probe 本身不是学生表现 Event。
- 学生实际 Diagnostic Response 必须保存为独立业务记录。
- Diagnostic Response 可以作为 Homework Event 的来源。
- Diagnostic Response 不得直接被解释为长期学生能力结论。
- Diagnostic Probe 完成后，应生成新的 Analysis Version 或其他可追踪的更新分析结果。
- 后续 Feedback Item 必须使用最新有效 AI Analysis。
- 完成最多 2 次 Diagnostic Probe 后仍无法可靠判断时，应允许进入教师确认或 manual 处理。
- 老师应能够查看必要的 Diagnostic Response 和当前仍无法确认的问题。
- AI Draft、Final Version 和学生实际收到的版本必须能够区分。
- 老师修改或删除 AI Draft 后，不得继续把原 AI Draft 作为学生实际收到的 Feedback。
- Feedback Content 和可选 Student Task 作为一个完整 Feedback Item 处理。
- Student Task 不是每个 Feedback Item 的必填内容。
- Diagnostic Probe 与 Student Task 必须区分。
- Diagnostic Probe 服务于提交后的诊断补充。
- Student Task 服务于正式 Feedback 后的订正。
- 当前 Student Task 只服务于本次订正，不包含验证和迁移任务。
- Feedback Item 的 handlingType 至少支持 auto、teacher_confirmation 和 manual。
- 同一 StudentAssignment 中允许同时存在三类 Feedback Item。
- teacher_confirmation 类型必须经老师处理后才能形成可发送 Final Version。
- manual 类型必须经老师完成处理后才能形成可发送 Final Version。
- auto 类型不需要老师逐条确认，但老师在发送前仍可以修改或删除。
- 确认单个 Feedback Item 不等于发送该 Feedback。
- 只有所有必须完成的 Diagnostic Probe 和人工处理项处理完成后，StudentAssignment 才能进入 ready_to_send。
- ready_to_send 不等于已经发送。
- 批改必须经过独立发送动作后才能进入 feedback_sent。
- 已实际发送的 Feedback 版本必须被冻结，不能被后续修改覆盖。
- Student Task 的 viewed 不得视为任务完成。
- Student Task 完成应能够关联实际 Correction Submission。
- 当前正式 Homework Event 只包含 homework_initial_performance、homework_repeated_pattern 和 homework_response_to_feedback。
- 当前不新增独立 homework_diagnostic_response Event。
- Diagnostic Response 应通过已有 Homework Event 的 sourceRefs 进入证据链。
- 普通单题结果不要求单独生成 Event，但所有可用技能证据（含普通正确表现）必须由最终 Event 承载；无有效证据且无教学价值时可只保留底层结果。
- firstCriticalError 只作为 Analysis 或 Event 可选字段，不单独作为正式 Event。
- homework_repeated_pattern 必须至少关联两道独立题目。
- 重复模式不能只依据多个题目的最终正确或错误状态判断。
- Diagnostic Response 不得单独替代跨题重复表现证据。
- 当前第二章只要求识别同一份作业内的重复模式。
- homework_response_to_feedback 必须存在实际 Sent Feedback 和 Correction Submission。
- Diagnostic Probe 不属于 Sent Feedback。
- 学生仅查看 Feedback 不得生成 homework_response_to_feedback。
- 学生未提交 Correction 不得自动生成“问题仍未解决”事件。
- 原题订正成功不得记录为独立迁移成功。
- 同一可观察事实不得重复形成多个正式 Homework Event。
- 低置信度分析允许只保留在 Analysis 层，不生成正式 Event。
- 单个 Diagnostic Hypothesis 不得直接转换成 Context。
- 最终 Homework Event 必须包含 eventId、eventSource、eventType 和 observableSummary。
- 最终 Homework Event 应尽可能包含课程、学生、Topic、Skill 和题目关联，并记录实际使用的知识底座版本。
- 最终 Homework Event 必须尽可能保存 sourceRefs。
- sourceRefs 应支持 diagnostic_response。
- 系统不建立独立 Evidence 数据实体。Skill Evidence 保存于最终 Homework Event 的 `eventPayload.skillEvidence` 数组；AI Analysis 可保存候选证据，但不直接进入技能状态统计。
- 最终 Homework Event 必须符合第三章 Event Pool 的统一输入规范。
- 本模块只负责输出 Homework Event 及内嵌技能证据，不负责决定哪些 Event 最终进入 Context，也不维护累计 Student Skill State。

### 14.2 新增功能验收（Demo 一元一次方程）

使用 `TutorLoop_demo_math_kb_seed_v1.json`，以下为模拟测试，不代表真实学生数据。

| 场景                             | 预期结果                                                                       |
| -------------------------------- | ------------------------------------------------------------------------------ |
| 老师上传未建模的新方程           | 动态生成 Question Model，不依赖预置题库                                        |
| 学生将3(x+2)写为3x+2             | 映射 expand_parentheses、positive_outer_coefficient、distribution_term_omitted |
| 两道题分别出现漏乘               | 形成重复模式事件，保留两条原始证据，不重复计数                                 |
| 多道普通正确题                   | 有效技能证据进入 Event Pool，不只记录错误                                      |
| 纸质作答未确认帮助               | supportLevel=unknown                                                           |
| 首次错误、提示后订正             | 保存不同 evidenceId，订正不计为独立新题                                        |
| 诊断追问回答数学问题             | 生成 diagnostic_response 证据；主观自述不冒充数学表现                          |
| 学生只提交正确答案               | 不凭空生成各中间技能正确证据                                                   |
| 首步错误但后续局部正确           | 按实际步骤记录，并标记 evaluationBasis                                         |
| 学生采用合法替代解法             | 动态验证，不机械按参考步骤判错                                                 |
| 不匹配现有错误模式或超出底座     | 保留未分类或未映射事实，不创建正式 ID                                          |
| 重复处理同一次提交或更新分析版本 | 同一行为不重复计数，下游读取当前有效版本                                       |
| 未提交订正或没有 Student Task    | 首次有效证据仍能进入 Event Pool，不等待订正                                    |
| 作业发布、发送批改               | 不生成实际教学覆盖记录，不更新 Teaching Progress                               |

验收只检查本章的作业业务流程、事实事件及技能证据输出。累计技能状态判断和教学效果验证不在本章范围。
