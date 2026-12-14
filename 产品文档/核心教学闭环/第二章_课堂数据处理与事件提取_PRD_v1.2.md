# 第一章 课堂数据处理与事件提取 PRD v1.2

## 目录

1. 产品目标
2. 数据范围
3. 数据处理层级
4. 课堂音频与转写数据
5. Candidate Cut 粗切与事件化调整
6. 从 Final Cut 提取初步课堂事件
7. 学生课堂系统答案及事件提取
8. PPT / 课件数据
9. 课堂板书数据
10. 多来源对齐与课堂事件二次确认
11. 实际教学内容提取（Teaching Coverage）
12. 课堂 Skill Evidence（技能证据）
13. AI 与程序职责
14. 验收标准

## 1. 产品目标

本模块负责采集和处理课堂场景中的原始数据，并将课堂中具有教学意义的行为和学生表现提取为标准化课堂事件。

最终课堂事件进入统一 Event Pool，为 Teaching Progress（实际教学进度）、Student Skill State（学生技能状态）及 Context 提供事实依据。

本章负责提取事实和证据，不负责维护累计教学进度、判断长期技能状态或生成教学规划。

本模块主要回答：

1. 课堂中实际发生了什么；
2. 老师实际进行了哪些讲解、提问、提示、演示、活动和反馈；
3. 学生在课堂中进行了哪些回答、提问、修正和独立作答；
4. 学生通过系统完成课堂题目时表现如何；
5. PPT、板书等课堂材料实际如何被使用；
6. 每条课堂事件来自哪些课堂原始记录；
7. 本次课堂实际覆盖了哪些数学内容、开展了哪些练习；
8. 每名学生在具体 Skill 上有哪些可观察表现。

### 1.1 输入、输出与依赖

| 类别 | 内容 |
|---|---|
| 输入 | 课堂原始记录、可选 Teaching Context、可选 Lesson Kit |
| 上游依赖 | 数学知识底座、题目建模与数学验证模块 |
| 输出 | 标准化 Classroom Event，包含实际教学覆盖记录及 Skill Evidence（如有） |
| 下游 | Event Pool、Teaching Progress、Student Skill State、Context |

Teaching Context 仅作为计划教学内容的参考；没有教案或 Lesson Kit 时，本模块仍可运行。数学知识底座使用 `TutorLoop_demo_math_kb_seed_v1.json`，不得自行生成正式对象 ID。

整体处理流程：

```text
课堂原始数据采集
↓
课堂数据标准化
↓
课堂转写 Candidate Cut 粗切
↓
AI 调整 Cut
↓
从 Final Cut 提取初步转写事件
↓
学生课堂系统答案独立分析并提取事件
↓
学生答案与课堂转写对齐
↓
PPT / 板书 / 转写 / 学生事件多来源对齐
↓
AI 二次确认课堂事件
↓
提取并确认实际教学覆盖记录 / Skill Evidence
↓
生成最终标准化课堂事件
↓
进入 Event Pool
├── Teaching Progress：聚合实际教学覆盖记录
├── Student Skill State：聚合有效技能证据
└── Context：读取相关事件及上述状态
```

## 2. 数据范围

本模块只处理课堂场景数据。

当前包含：

1. 课堂音频及转写数据；
2. 课堂使用的 PPT / 课件；
3. PPT 实际展示记录；
4. 课堂板书数据；
5. 学生在课堂中通过系统提交的答案和解题过程；
6. 不同课堂数据之间的对齐结果；
7. 初步课堂事件；
8. 最终课堂事件；
9. 实际教学覆盖记录及课堂 Skill Evidence（作为事件内嵌字段）。

其中：

- 课堂音频转写用于提取老师教学行为和师生口头互动事件；
- 学生课堂系统答案独立分析并提取学生课堂表现事件；
- PPT 不独立生成课堂事件；
- 板书不独立生成课堂事件；
- PPT 和板书用于确认和丰富已有课堂事件；
- 不同来源之间的对齐结果属于中间处理结果，不属于独立课堂事件；
- 最终课堂事件需要保留其事件来源 `sourceRefs`。

## 3. 数据处理层级

课堂数据分为三个层级：

```text
课堂原始记录
↓
标准化课堂数据
↓
课堂事件
```

### 3.1 课堂原始记录

课堂原始记录是系统直接采集或接收到、尚未被总结为事件的数据。

包括：

- 课堂音频和录像；
- 带时间戳和说话人的课堂转写；
- PPT / 课件原文件；
- PPT 实际展示页面和翻页时间；
- 电子板书原始笔迹；
- 板书截图或视频；
- 学生课堂答案；
- 学生正式解答；
- 学生草稿；
- 学生电子笔笔迹；
- 学生多次提交；
- 课堂中的老师或 AI 提示记录。

原始记录用于：

- 课堂事件生成；
- 事件来源回溯；
- AI 识别结果复核；
- 模型升级后的重新处理；
- 老师查看课堂事件对应的原始内容。

### 3.2 标准化课堂数据

系统对不同来源的课堂数据进行结构化处理，使不同来源可以按统一维度进行关联。

根据数据类型，尽量关联：

- `courseId`；
- `lessonId`；
- `lessonStepIds`；
- `studentId` / `teacherId`；
- 时间范围；
- `questionId`；
- `topicIds`；
- `skillIds`；
- 原始记录 ID；
- 数据来源类型；
- 识别置信度。

并不是所有数据源都必须包含全部字段。

例如课堂转写在刚完成 ASR 时，可能还不知道对应的 `questionId`，可以在后续多来源对齐时补充。

`topicIds`、`skillIds` 必须引用当前知识底座有效对象；未覆盖内容保留文本和映射状态，不创建虚假 ID。事件的 `skillIds` 表示相关技能，不等于学生已经使用该技能。原 `knowledgePointIds` / `capabilityIds` 迁移时需按实际数学含义重新映射，不能直接改名复用旧值。

### 3.3 课堂事件

课堂事件是从课堂原始记录中提取出的、具有教学意义的客观事实。

它回答：

> **课堂中发生了什么值得后续教学继续关注的事情。**

例如：

> 老师通过比较多条线段，引导学生判断点到直线的最短距离。

> 学生首次判断 M 应位于 BC 中点，在老师提示比较不同线段长度后修正答案。

> 学生在课堂独立练习中将已知距离 4 直接作为三角形的高。

课堂事件可以描述：

- 老师实际进行了什么教学行为；
- 学生实际做出了什么回答或行为；
- 学生在提示前后发生了什么变化；
- 学生系统作答中实际出现了什么结果；
- 一次完整教学互动实际如何展开。

课堂事件不得直接描述：

- 学生已经掌握某个知识点；
- 学生长期不会某项能力；
- 学生粗心；
- 学生不认真；
- 学生缺乏兴趣；
- 某种教学方法导致学生错误；
- 某种教学方法有效或无效。

这些结论不能由单条课堂事件直接得出。

因此：

```text
课堂事件
= 可观察事实

课堂事件
≠ 长期学习判断
≠ 教学效果判断
≠ Lesson Kit 调整建议
```

## 4. 课堂音频与转写数据

### 4.1 采集方式

#### 在线课堂

TutorLoop 在线课堂优先保存分离音轨：

```text
老师音轨
学生 A 音轨
学生 B 音轨
```

第三方在线课堂可以通过以下方式获得课堂音频：

- 平台接口；
- 系统音频录制；
- 课后上传录像或录音。

#### 线下课堂

根据实际教室条件采用：

- 一对一或小班：老师手机、平板或电脑录音；
- 普通教室：老师领夹麦克风 + 教室麦克风；
- 已有录播设备的学校：接入学校录播系统。

课堂音频和录像的采集需要满足实际使用场景中的授权和隐私要求。

### 4.2 转写结构

每条 ASR 转写片段至少保存：

```json
{
  "segmentId": "segment_201",
  "courseId": "course_001",
  "lessonId": "lesson_001",
  "startMs": 1510000,
  "endMs": 1514000,
  "speakerRole": "teacher",
  "speakerId": "teacher_001",
  "text": "什么时候 AM 最短？",
  "transcriptionConfidence": 0.95
}
```

ASR Segment 只是语音识别结果：

```text
Segment ≠ Cut ≠ Event
```

## 5. Candidate Cut 粗切与事件化调整

### 5.1 目标

课堂转写通常是一段连续、较长的对话，不适合直接作为事件分析输入。

因此系统首先将转写切分为 Candidate Cut，再由 AI 调整边界。

目标是：

> 一个 Final Cut 尽量覆盖一个完整的主要教学或学习过程。

处理流程：

```text
Transcript Segment
↓
规则粗切 Candidate Cut
↓
AI 保留 / 合并 / 拆分 / 丢弃
↓
Final Cut
```

### 5.2 Candidate Cut 粗切

Candidate Cut 主要用于：

- 控制单次 AI 输入长度；
- 提供初步语义边界；
- 降低长课堂转写的处理难度。

粗切可以参考：

- 老师使用“下一题”“接下来”“现在练习”等转换语句；
- `questionId` 变化；
- 教学从讲解切换为练习；
- 教学从练习切换为讲评；
- 课堂内容主题明显改变；
- 出现较长停顿；
- Candidate Cut 超过最大长度。

第一版建议：

```text
Candidate Cut 最大长度：2—3 分钟
前后上下文重叠：20—30 秒
```

具体参数由技术测试确定。

以下信号不能单独作为 Final Cut 边界：

- PPT 翻页；
- 板书新增内容；
- 说话人发生变化；
- 老师说“好”“对”；
- 短暂停顿。

Candidate Cut 允许偏细，后续由 AI 合并。

### 5.3 AI 调整 Cut

AI 读取：

- 前一个 Candidate Cut 的结尾；
- 当前 Candidate Cut；
- 后一个 Candidate Cut 的开头；
- 已知 `questionId`；
- 当前上下文中的课堂内容。

AI 可以执行以下操作。

#### 保留

当前 Candidate Cut 已经覆盖一个完整主要过程。

#### 合并

多个相邻 Candidate Cut 实际属于同一连续过程。

例如：

```text
老师提问
↓
学生回答错误
↓
老师提示
↓
学生修正
↓
老师确认
```

应优先保留为一个完整 Final Cut。

#### 拆分

一个 Candidate Cut 中包含两个明显独立的教学过程。

例如：

```text
老师完成例题讲解
↓
学生开始独立练习
```

应拆分为两个 Final Cut。

#### 丢弃

以下内容可以丢弃：

- 点名；
- 签到；
- 设备调试；
- 与教学无关的闲聊；
- 无法形成明确课堂事实的零散语言；
- 内容严重缺失且无法判断主体。

### 5.4 Final Cut 判断原则

通常属于同一个 Final Cut：

- 围绕同一道题的一次完整互动；
- 一次连续知识讲解；
- 一次“回答—提示—修正”过程；
- 一次完整学生提问和老师回应；
- 一次课堂练习指令；
- 一次练习后的集中讲评；
- 一次课堂总结。

通常需要开始新的 Final Cut：

- 开始新题或新小问；
- 教学内容发生明显变化；
- 数学内容发生明显变化；
- 从讲解切换为学生独立练习；
- 从学生练习切换为统一讲评；
- 学生提出与当前内容独立的新问题；
- 进入课堂总结；
- 进入作业布置。

### 5.5 Final Cut 结构

```json
{
  "cutId": "cut_001",
  "courseId": "course_001",
  "lessonId": "lesson_001",
  "startMs": 1510000,
  "endMs": 1557000,
  "topic": "判断 AM 最短时 M 的位置",
  "cutType": "teacher_student_interaction",
  "questionId": "question_006",
  "sourceSegmentIds": ["segment_201", "segment_202", "segment_203"],
  "candidateCutIds": ["candidate_cut_012", "candidate_cut_013"],
  "adjustmentOperation": "merge",
  "confidence": 0.94
}
```

第一版 `cutType` 包括：

```text
teacher_explanation
teacher_student_interaction
student_question
classroom_practice_instruction
answer_review
lesson_transition
lesson_summary
other
```

`cutType` 只是辅助后续事件提取的 Cut 分类，不等同于最终 `eventType`。

## 6. 从 Final Cut 提取初步课堂事件

### 6.1 转写事件提取规则

本节规则只作用于：

> **从 Final Cut 中提取初步课堂事件这一处理阶段。**

第一版遵循以下规则。

#### 一个 Final Cut 最多提取一个主要事件

一个 Final Cut 可以包含多个连续子行为。

例如：

```text
学生首次回答错误
→ 老师提供概念提示
→ 学生修正
```

优先生成一个主要事件：

> 学生首次判断错误，在老师提供相关概念提示后修正答案。

不机械拆成：

```text
学生回答错误
老师提示
学生回答正确
```

#### 保留完整互动过程

如果多个行为共同组成一个有意义的教学过程，应保留过程关系。

例如：

```text
提问
→ 回答
→ 提示
→ 修正
```

比单独记录四个动作更有价值。

#### 只描述转写能够支持的事实

仅根据课堂转写无法确认的信息不得强行补充。

例如，仅听到：

> “大家看这个图。”

如果当前还无法确认具体展示的图是什么，则初步事件不能自行描述图片内容。

相关信息可以在后续 PPT / 板书对齐后补充。

#### 不从口头表现直接推导长期判断

例如学生说：

> “懂了。”

只能记录学生做出了理解表达。

不能直接转换成：

> 学生已经掌握。

### 6.2 转写事件类型

#### 老师教学事件

第一版包括：

- `teacher_explanation`
- `teacher_questioning`
- `teacher_hinting`
- `teacher_demonstration`
- `teacher_activity`
- `teacher_feedback`

#### 师生互动 / 学生口头表现事件

第一版包括：

- `student_answered_independently`
- `student_answered_after_support`
- `student_revised_after_support`
- `student_could_not_complete_after_support`
- `student_asked_question`
- `student_expressed_confusion`
- `student_expressed_understanding`

#### 其他课堂过程事件

第一版包括：

- `classroom_practice_started`
- `classroom_practice_reviewed`

事件类型由 TutorLoop 统一维护。

AI 不得自行创建新的正式 `eventType`。

### 6.3 初步事件结构

以下保留原几何课堂示例，用于说明通用事件结构。该内容超出本次 Demo 知识底座，故 Topic / Skill ID 留空，不影响事件成立。

```json
{
  "eventId": "classroom_event_001",
  "eventSource": "classroom",
  "eventType": "teacher_explanation",
  "eventStage": "preliminary",
  "courseId": "course_001",
  "lessonId": "lesson_001",
  "studentIds": [],
  "topicIds": [],
  "skillIds": [],
  "questionIds": [],
  "observableSummary": "老师讲解垂线段最短的概念及应用条件",
  "sourceRefs": [
    {
      "sourceType": "transcript_segment",
      "sourceId": "segment_101"
    },
    {
      "sourceType": "transcript_segment",
      "sourceId": "segment_102"
    }
  ],
  "confidence": 0.9,
  "eventPayload": {}
}
```

初步事件允许部分字段为空。

后续可以通过 PPT、板书、学生答案等信息进行补充。

## 7. 学生课堂系统答案及事件提取

学生通过 TutorLoop 在课堂中提交的答案，与课堂转写属于不同数据来源。

因此：

> 学生课堂系统答案需要独立分析并独立生成课堂事件。

之后再与课堂转写、PPT 和板书进行关联。

### 7.1 采集内容

系统保存：

- `questionId`；
- 学生身份；
- 开始作答时间；
- 每次提交时间；
- 每次提交版本；
- 最终答案；
- 正式解答；
- 草稿；
- 电子笔笔迹；
- 擦除；
- 撤销；
- 已发生的老师或 AI 提示；
- 提交前是否已经获得支持。

### 7.2 学生答案分析结果

首先获取 Question Model；新题调用运行时题目建模模块。根据学生真实步骤进行数学验证、Skill / Task Feature 映射和 Error Pattern 匹配，保存候选技能证据。不能将参考解法的技能列表直接作为学生证据。数学验证优先复用 SymPy 等现有工具，不自研完整数学引擎。


学生的每次课堂提交首先形成底层作答分析结果。

可以包括：

- `answerStatus`；
- 步骤分析；
- 正确步骤；
- 错误步骤；
- 首个关键错误候选；
- 是否修改答案；
- 是否经过提示；
- 作答次数。

这些底层分析结果不要求全部转换成正式事件，但所有可用的独立技能表现（包括正确步骤）应在最终事件中保留，避免只记录错误导致后续统计偏差。多来源确认后再确定支持程度与最终技能证据。

### 7.3 学生课堂答案事件

第一版重点支持以下事件：

- `classroom_answer_correct`
- `classroom_answer_incorrect`
- `classroom_answer_partially_correct`
- `classroom_answer_revised`
- `classroom_answer_completed_after_support`
- `classroom_answer_not_completed`
- `classroom_repeated_attempt`

`firstCriticalError` 不单独作为正式事件类型，作为答案分析结果或相关事件中的可选字段保存。

例如：

```json
{
  "eventId": "classroom_event_021",
  "eventSource": "classroom",
  "eventType": "classroom_answer_incorrect",
  "studentIds": ["student_001"],
  "courseId": "course_001",
  "lessonId": "lesson_001",
  "questionIds": ["question_006"],
  "topicIds": [],
  "skillIds": [],
  "observableSummary": "学生独立作答时将 M 判断为 BC 中点",
  "sourceRefs": [
    {
      "sourceType": "classroom_answer",
      "sourceId": "answer_021"
    }
  ],
  "occurredAt": "datetime",
  "confidence": 0.97,
  "eventPayload": {
    "answerStatus": "incorrect",
    "firstCriticalError": "将线段中点判断为最短距离位置",
    "receivedSupportBeforeSubmission": false
  }
}
```

`firstCriticalError` 无法可靠判断时允许为空。

### 7.4 学生答案与课堂转写对齐

系统尝试建立：

```text
学生课堂答案事件
↔
课堂练习 Cut
↔
老师提示 / 讲评 Cut
```

用于确定学生提交发生时的课堂上下文。

例如课堂转写中可能出现：

- “大家现在做第六题”；
- “给大家两分钟完成”；
- “小明说一下你的答案”；
- “我们看刚刚这道题”；
- “先不要算，你看这里是什么角”。

主要对齐信号包括：

- `questionId`；
- 学生提交时间；
- Cut 时间范围；
- 老师语言；
- 题目内容；
- 讲评发生时间。

例如：

```json
{
  "classroomAnswerEventId": "classroom_event_021",
  "relatedPracticeCutId": "cut_practice_006",
  "relatedReviewCutIds": ["cut_review_006"],
  "relatedTeacherEventIds": ["classroom_event_teacher_017"],
  "alignmentConfidence": 0.94
}
```

在没有有效课堂对话的独立练习阶段：

- 学生答案事件仍然成立；
- 不要求必须找到对应的课堂转写 Cut。

## 8. PPT / 课件数据

### 8.1 作用

PPT 不独立生成课堂事件。

PPT 主要用于：

- 确认课堂实际展示了什么；
- 补充老师教学事件中的视觉内容；
- 帮助还原教学活动实际如何呈现；
- 帮助事件关联Topic、Skill 和题目；
- 作为最终课堂事件的 `sourceRefs` 之一。

### 8.2 采集方式

支持：

- 老师上传 PPTX；
- PDF 课件；
- 图片课件；
- TutorLoop 生成的课件；
- TutorLoop 编辑后的课件。

老师通过 TutorLoop 展示时，系统直接记录页面展示日志。

使用外部展示软件时，可以通过：

- 屏幕录制；
- 页面识别；
- 页面匹配；

恢复实际展示情况。

### 8.3 区分“课件存在”和“课堂实际展示”

系统必须区分：

```text
课件中存在第 8 页
```

和：

```text
本次课堂实际展示了第 8 页
```

只有课堂实际展示过的内容，才可以作为本次课堂事件的来源或补充信息。

### 8.4 页面标准化

每页可以提取：

- 标题；
- 正文；
- 公式；
- 图片；
- 几何图；
- 题目；
- Topic；
- Skill；
- 实际展示时间。

例如：

```json
{
  "slideId": "slide_008",
  "materialId": "ppt_001",
  "pageNumber": 8,
  "title": "垂线段最短",
  "topicIds": [],
  "displayStartMs": 600000,
  "displayEndMs": 720000,
  "displayedInLesson": true
}
```

## 9. 课堂板书数据

### 9.1 作用

板书不独立生成课堂事件。

板书主要用于：

- 还原老师实际书写内容；
- 确认实际讲解过程；
- 补充数学公式和图形；
- 识别老师实际使用的解题步骤或讲解方式；
- 丰富老师教学事件；
- 作为最终课堂事件的 `sourceRefs` 之一。

### 9.2 网课采集

优先支持：

- TutorLoop 电子白板原始矢量笔迹；
- 第三方白板接口；
- 屏幕录制；
- 定时截图；
- 摄像头拍摄纸面书写。

### 9.3 线下课堂采集

优先级：

1. 互动大屏 / 电子白板数据；
2. 学校已有录播系统；
3. 固定黑板摄像头；
4. 老师课后拍摄最终板书。

传统黑板视频可以处理：

- 透视校正；
- 老师遮挡；
- 内容新增；
- 内容擦除；
- 关键帧提取。

老师课后拍摄的最终板书照片只能说明：

> 课堂结束时板书上存在什么。

不能据此恢复真实书写顺序。

### 9.4 板书标准化

板书可以提取：

- 文字；
- 数学公式；
- 几何图形；
- 辅助线；
- 箭头；
- 表格；
- 新增内容；
- 擦除内容；
- 时间范围。

例如：

```json
{
  "boardBlockId": "board_block_006",
  "lessonId": "lesson_001",
  "startMs": 640000,
  "endMs": 730000,
  "recognizedContent": ["S△ABC = 1/2 × AC × 4", "S△ABC = 1/2 × BC × AM"],
  "confidence": 0.91
}
```

## 10. 多来源对齐与课堂事件二次确认

### 10.1 目的

完成前面的处理后，系统已经拥有：

- 从课堂转写提取的初步事件；
- 从学生系统答案独立提取的学生课堂事件；
- PPT 实际展示记录；
- 板书数据。

本阶段负责：

> 将这些来源按照时间、题目和教学内容进行关联，并在此基础上对课堂事件进行二次确认和丰富，最终形成标准化课堂事件。

整体流程：

```text
Transcript Cuts ─────────┐
初步转写事件 ────────────┤
学生课堂答案事件 ────────┤
实际展示 PPT ────────────┤
课堂板书 ────────────────┘
                         ↓
                    多来源对齐
                         ↓
                  AI 二次确认事件
                         ↓
                   最终课堂事件
```

### 10.2 多来源对齐

系统尽可能建立：

```text
课堂教学内容
├── Transcript Cuts
├── Preliminary Events
├── Classroom Answer Events
├── Displayed PPT Slides
└── Board Blocks
```

主要对齐信号包括：

- 时间范围；
- `questionId`；
- `topicIds`；
- `skillIds`；
- 可明确关联的 `lessonStepIds`；
- PPT 页面内容；
- 板书内容；
- 老师语言；
- 学生答案提交时间；
- 题目内容相似度。

例如：

```text
课堂内容：判断 AM 最短的位置

├── cut_021
│   老师提出“什么时候 AM 最短？”
│
├── classroom_event_031
│   学生回答“BC 中点”
│
├── slide_008
│   展示不同位置的 AM
│
└── board_block_006
    老师画出垂线并标记最短距离
```

对齐结果需要保存置信度。

不同来源的信息不足或发生冲突时，不强制建立高确定性关联。

当课堂事件能够明确关联到本次课堂中实际使用的 Lesson Kit 教学内容时，可以记录对应的 `lessonStepIds`。

`lessonStepIds` 仅表示：

> 该课堂事件与学生实际经历过的相关 Lesson Kit 教学内容存在上下文关联。

该关联用于后续 Context 和 Lesson Kit Planning 回溯历史教学内容。

`lessonStepIds` 不用于：

- 判断老师是否严格按照 Lesson Kit 执行；
- 比较计划教学内容与课堂实际执行差异；
- 判断某个 Lesson Step 导致了某个学生表现；
- 自动判断某种教学方法有效或无效。

无法可靠关联时，`lessonStepIds` 可以为空，不影响课堂事件成立。

### 10.3 AI 二次确认操作

AI 获得多来源信息后，可以：

- 保留事件；
- 修改事件摘要；
- 调整事件类型；
- 补充实际讲授内容及活动事实；
- 补充实际使用的 PPT；
- 补充实际板书内容；
- 修正 Topic / Skill 关联；
- 修正题目关联；
- 补充或修正 `lessonStepIds` 关联；
- 调整事件时间范围；
- 合并重复事件；
- 拆分包含多个独立事实的事件；
- 删除多来源确认后发现无教学意义的候选事件；
- 建立相关事件之间的 `relatedEventIds`。

例如初步事件：

> 老师讲解利用三角形面积求 AM。

对齐板书后可以更新为：

> 老师通过板书同一三角形的两种面积表达建立方程，讲解如何求 AM。

同时存在学生答案事件：

> 学生随后独立提交时，将已知距离 4 直接作为 AM。

两者应继续保持为两个独立事件：

```text
老师教学事件
↕ relatedEventIds
学生课堂答案事件
```

不得直接合并为：

> 老师通过两种面积表达讲解，但学生仍然做错，所以该教学方法无效。

因为后一种表达已经包含未经本模块验证的因果和教学效果判断。

### 10.4 最终事件确认规则

本节规则作用于：

> **最终课堂事件生成阶段。**

#### 同一事实不得因多个来源重复生成

例如：

- 转写中识别到老师讲解某公式；
- 板书中识别到同一公式；
- PPT 中也展示同一公式。

不应因此形成三条相同的老师讲解事件。

PPT 和板书应作为同一事件的来源或补充信息。

#### 不同主体的独立事实原则上保持独立

例如：

> 老师讲解一种解法。

和：

> 学生随后独立作答错误。

属于两个不同主体的事实。

应分别保存，并通过 `relatedEventIds` 建立关系。

#### 不建立未经观察支持的因果关系

可以记录：

```text
老师进行了 A
学生随后进行了 B
```

不能直接记录：

```text
因为老师进行了 A
所以学生发生了 B
```

#### 低置信度内容不得强行形成高确定性事件

对于：

- 转写识别质量低；
- 无法确定说话人；
- 数学内容识别不完整；
- 多来源信息冲突；

允许：

- 降低事件 `confidence`；
- 不补充相关字段；
- 不生成最终事件。

### 10.5 最终课堂事件结构

最终课堂事件必须符合更新后的第三章 Event Pool 统一输入规范（接口迁移要求见12.6）。以下几何示例用于说明通用结构，超出当前 Demo 底座的数学 ID 留空。

老师事件示例：

```json
{
  "eventId": "classroom_event_001",
  "eventSource": "classroom",
  "eventType": "teacher_explanation",
  "studentIds": [],
  "courseId": "course_001",
  "lessonId": "lesson_001",
  "lessonStepIds": ["lesson_step_003"],
  "topicIds": [],
  "skillIds": [],
  "questionIds": ["question_006"],
  "observableSummary": "老师通过板书同一三角形的两种面积表达建立方程，讲解如何求 AM。",
  "sourceRefs": [
    {
      "sourceType": "transcript_segment",
      "sourceId": "segment_101"
    },
    {
      "sourceType": "transcript_segment",
      "sourceId": "segment_102"
    },
    {
      "sourceType": "ppt_slide",
      "sourceId": "slide_008"
    },
    {
      "sourceType": "board_block",
      "sourceId": "board_block_006"
    }
  ],
  "relatedEventIds": ["classroom_event_021"],
  "occurredAt": "datetime",
  "confidence": 0.95,
  "eventPayload": {
    "teachingCoverage": [
      {
        "coverageId": "coverage_001",
        "teachingScopeId": null,
        "observedAt": "datetime",
        "topicIds": [],
        "skillIds": [],
        "contentSummary": "通过两种三角形面积表达建立方程",
        "activityType": "demonstration",
        "mappingStatus": "unmapped",
        "sourceRefs": [{"sourceType": "transcript_segment", "sourceId": "segment_101"}]
      }
    ]
  }
}
```

学生事件示例：

```json
{
  "eventId": "classroom_event_021",
  "eventSource": "classroom",
  "eventType": "classroom_answer_incorrect",
  "studentIds": ["student_001"],
  "courseId": "course_001",
  "lessonId": "lesson_001",
  "lessonStepIds": ["lesson_step_003"],
  "topicIds": [],
  "skillIds": [],
  "questionIds": ["question_006"],
  "observableSummary": "学生独立提交时将题目中的已知距离 4 直接作为 AM。",
  "sourceRefs": [
    {
      "sourceType": "classroom_answer",
      "sourceId": "answer_021"
    }
  ],
  "relatedEventIds": ["classroom_event_001"],
  "occurredAt": "datetime",
  "confidence": 0.97,
  "eventPayload": {
    "answerStatus": "incorrect",
    "receivedSupportBeforeSubmission": false
  }
}
```

### 10.6 `sourceRefs`

所有最终课堂事件都应尽可能保存其事件来源。

`sourceRefs` 表示：

> 这条课堂事件是根据哪些原始课堂记录生成的。

第一版来源类型包括：

```text
transcript_segment
classroom_answer
ppt_slide
board_block
video_segment
other
```

例如：

```json
{
  "sourceRefs": [
    {
      "sourceType": "classroom_answer",
      "sourceId": "answer_021"
    }
  ]
}
```

系统不建立独立 Evidence 数据实体。Skill Evidence 作为最终 Classroom Event 的结构化内嵌字段保存，引用实际学生行为；作答分析可保留候选结果，但不重复进入技能状态统计。

完整来源关系为：

```text
课堂原始记录
↓
sourceRefs
↓
Classroom Event
↓
Event Pool
↓
Context
```

## 11. 实际教学内容提取（Teaching Coverage）

### 11.1 作用、输入与输出

为 Teaching Progress 提供本次课堂实际教过什么的证据，区分讲授、示范、练习与讲评。不在本模块计算累计教学进度，也不评价教法。

| 类别 | 内容 |
|---|---|
| 输入 | Final Cut、初步事件、多来源对齐结果、知识底座、可选 Teaching Context |
| 处理 | 识别实际教学内容、活动类型，映射 Topic / Skill，确认事实来源 |
| 输出 | `eventPayload.teachingCoverage` 数组 |
| 使用方 | Teaching Progress、Context |

### 11.2 提取规则

在第10章二次确认过程中，从具有教学覆盖事实的老师事件、练习指令及讲评事件提取记录。一条事件可以涉及多项内容；每项内容独立映射并保留来源。

| activityType | 判定依据 |
|---|---|
| mentioned | 实际提及或简单介绍内容，尚无实质讲解 |
| explained | 实际讲解概念、原理或规则 |
| demonstration | 实际展示解法或操作过程 |
| practice_assigned | 实际布置课堂练习，不代表学生已经完成 |
| practice_observed | 有实际课堂练习发生的证据，不代表全体学生都参与或答对 |
| reviewed | 实际讲评、复习或纠正相关内容 |

以上为活动事实，不是互斥的累计进度状态。一次活动可产生多条覆盖记录；不得根据未出现的事件认定内容尚未讲授。

- Teaching Context、教材目录、Lesson Kit 只提供候选内容；不能直接生成实际覆盖记录。
- PPT 实际展示和板书用于补充与确认已有事件，不单独生成教学覆盖事件。
- 老师说“下节课学去分母”只表示未来安排，不属于本次去分母实际教学覆盖。
- 老师讲解错误的数学规则时，应如实保留原始内容并标记数学验证异常，不当作正确内容已完成讲授的证据。
- 单个学生接受个别提示不代表全班已讲授，覆盖记录须明确实际教学对象；不明时保留待确认，不写入班级累计状态。
- 同一活动因转写、PPT、板书或学生答案多来源出现时只保留一次；不同时间真实发生的复习或练习分别保留。

### 11.3 数据结构

以下为模拟课堂：老师讲解并示范如何去括号。所有数学对象 ID 来自 Demo 初始化数据。

```json
{
  "coverageId": "coverage_101",
  "teachingScopeId": "scope_001",
  "topicIds": ["solving_linear_equation"],
  "skillIds": ["expand_parentheses"],
  "contentSummary": "老师示范将3(x-2)展开为3x-6",
  "activityType": "demonstration",
  "mappingStatus": "mapped",
  "observedAt": "datetime",
  "sourceRefs": [
    {"sourceType": "transcript_segment", "sourceId": "segment_301"},
    {"sourceType": "board_block", "sourceId": "board_031"}
  ]
}
```

`teachingScopeId` 继承已确认的课堂教学对象；个别辅导需使用对应学生或小组范围。`mappingStatus` 支持 `mapped`、`partially_mapped`、`unmapped`。无法确定覆盖范围或数学内容时，不强制赋予正式技能 ID。

`coverageId` 为同一课堂实际活动与内容的稳定标识，重复处理应保留原标识或明确替代关系，避免重复聚合。

### 11.4 输出边界

Teaching Progress 从最终事件读取覆盖记录，按教学对象、内容和时间维护累计进度。状态枚举、老师确认机制和更新规则由后续 PRD 定义。本章只记录实际事实；不以学生作答正确或错误推断老师是否教过该内容。

## 12. 课堂 Skill Evidence（技能证据）

### 12.1 作用、输入与输出

将学生真实课堂表现映射到统一 Skill，为跨课堂及作业的 Student Skill State 聚合提供证据。

| 类别 | 内容 |
|---|---|
| 输入 | 学生口头回答、系统作答及步骤、提示记录、Question Model、多来源对齐结果 |
| 处理 | 验证实际数学操作，映射 Skill / Task Feature，匹配 Error Pattern，识别支持程度 |
| 输出 | `eventPayload.skillEvidence` 数组 |
| 使用方 | Student Skill State、Context |

### 12.2 证据提取流程

```text
学生实际行为（口头 / 系统作答）
↓
获取或动态生成 Question Model（有题目时）
↓
解析实际步骤或概念解释
↓
数学验证 + Skill / Task Feature 映射
↓
匹配 Error Pattern（出现错误时）
↓
结合提示、讲评及提交时间确认支持程度
↓
多来源去重及确认
↓
写入最终课堂事件的 skillEvidence
```

概念解释等不依赖具体题目的行为，可以直接基于实际内容与知识底座进行分析；`questionId` 可为空。必要时保留 Diagnostic Hypothesis（诊断假设），不将其视为事实；V1 不强制在真实课堂插入自动诊断追问。老师实际提出的诊断问题及学生回答可作为新行为记录。

### 12.3 核心字段及分类

| 字段 | 含义 |
|---|---|
| evidenceId | 同一原始行为与 Skill 的稳定标识 |
| studentId | 实际作答学生，身份未知时不进入个人技能状态 |
| questionId | 题目引用，可为空 |
| skillId | 已确认映射的技能 |
| performance | 当前观察到的表现结果 |
| supportLevel | 当前行为获得的支持程度 |
| taskFeatureIds | 实际执行或尝试的操作所涉及的任务特征 |
| errorPatternIds | 已可靠匹配的错误模式 |
| attemptType | 首次作答、诊断回答、订正或再次尝试 |
| observableBehavior | 实际行为描述 |
| evaluationBasis | 相对于原任务还是学生上一错误步骤进行判断 |
| validationStatus | 数学验证状态，采用知识底座 PRD 约定 |
| observedAt | 实际观察时间 |
| sourceRefs | 原始行为引用，尽可能定位到提交版本、步骤或转写片段 |

表现结果：`correct`（正确）、`incorrect`（错误）、`partial`（部分正确）、`uncertain`（无法可靠判断）。没有观察到某技能时不创建该技能的有效证据；`not_observed` 仅用于表达无观察的状态，不计入作答次数。

支持程度：`independent`（确认独立）、`hinted`（提示后完成）、`guided`（逐步引导）、`demonstrated`（示范后模仿）、`unknown`（未知）。没有记录到提示不等于确认独立；不得仅从答案正确推断支持程度。

作答类型：`initial`、`diagnostic_response`、`correction`、`retry`。同题的诊断回答和订正属于新行为，但不计为不同新题。

### 12.4 示例

模拟学生独立作答，将 `3(x-2)=4x+5` 错写成 `3x-2=4x+5`：

```json
{
  "evidenceId": "se_101",
  "studentId": "student_001",
  "questionId": "question_101",
  "skillId": "expand_parentheses",
  "performance": "incorrect",
  "supportLevel": "independent",
  "taskFeatureIds": ["positive_outer_coefficient", "negative_inner_term"],
  "errorPatternIds": ["distribution_term_omitted"],
  "attemptType": "initial",
  "observableBehavior": "括号内第二项未乘以3",
  "evaluationBasis": "original_task",
  "validationStatus": "invalid",
  "observedAt": "datetime",
  "sourceRefs": [
    {"sourceType": "classroom_answer", "sourceId": "answer_101", "submissionVersion": 1, "stepId": "step_001"}
  ]
}
```

这里 `invalid` 表示学生数学变形经验证不成立，而不是该证据无效。示例假设已经完成数学验证并确认独立作答；实际值须依据真实记录及工具结果。

如果老师提示“括号内每项都乘3”，学生随后正确订正，生成新的证据，`performance=correct`、`supportLevel=hinted`、`attemptType=correction`，引用新的行为；不覆盖首次错误。

### 12.5 证据边界与去重

| 情况 | 处理 |
|---|---|
| 仅有正确最终答案 | 可记录整体任务结果，不推断每个中间技能均正确 |
| 学生说“懂了”、点头或沉默 | 保留相关事件（如有），不产生数学正确证据 |
| 老师讲解或示范 | 教学覆盖事实，不直接成为学生技能证据 |
| 合法替代解法 | 动态验证实际步骤，不按参考步骤机械判错 |
| 前序步骤错误、后续操作局部正确 | 后续局部技能可记正确，`evaluationBasis=prior_student_step`；整体任务仍可错误 |
| 错误形式无法可靠匹配 | 保留原始错误描述，`errorPatternIds=[]`；不强制匹配 |
| 技能未覆盖或学生身份不明 | 保留普通事件或未映射分析，不进入个人正式技能聚合 |
| 识别或验证不充分 | 保留不确定性，不作为确定的正确或错误次数 |

去重以实际学生行为为准，而不是 Event ID。口头复述、系统提交、作答分析和重复事件可能指向同一次操作；确认是同一行为时共用稳定 `evidenceId`，汇总来源，不重复计数。不同技能可各有一条证据，但同一技能的同一次行为不得因匹配多个错误模式而增加错误次数。

事件重新处理时保留原始记录及证据版本或替代关系，下游只使用当前有效版本。具体跨课堂和作业的聚合规则由 Student Skill State PRD 定义。

### 12.6 与最终课堂事件的接口

最终事件沿用第10章统一结构，`eventPayload` 中按需增加 `teachingCoverage` 和 `skillEvidence`，没有相关事实时使用空数组或省略字段。`topicIds` / `skillIds` 是事件关联，内嵌证据才是技能表现统计输入。

最终事件应增加可追溯的 `teachingScopeId`（已知时）及 `knowledgeBaseVersion`（实际映射使用的版本）。未知对象、未映射内容和非技能事件仍可进入 Event Pool。

本次修改后的事件接口须在第二章作业 PRD、第三章 Event Pool 规范及 Student Skill State PRD 中统一；在下游完成迁移前，不应假定旧接口已经兼容。

## 13. AI 与程序职责

| 能力                       | 执行方式                  |
| -------------------------- | ------------------------- |
| 保存课堂音频               | 程序                      |
| 保存分离音轨               | 程序                      |
| 音频转写                   | ASR                       |
| 说话人识别                 | 分离音轨 / 说话人识别模型 |
| Candidate Cut 粗切         | 程序规则                  |
| Cut 保留、合并、拆分、丢弃 | AI                        |
| 初步转写事件提取           | AI                        |
| 保存学生课堂答案           | 程序                      |
| 结构化题基础判分           | 程序 / 现有数学工具           |
| 手写和复杂数学过程分析     | 现有数学工具 + AI             |
| 学生课堂答案事件提取       | 规则 + AI                 |
| 学生答案与课堂转写对齐     | 规则 + AI                 |
| PPT 结构解析               | 程序 / OCR / 视觉模型     |
| PPT 实际展示记录           | 程序                      |
| 电子板书保存               | 程序                      |
| 传统板书识别               | OCR / 数学 OCR / 视觉模型 |
| 多来源对齐                 | 规则 + AI                 |
| 课堂事件二次确认           | AI                        |
| 最终事件标准化             | 程序                      |
| Event Pool 写入            | 程序                      |
| 新题建模与数学验证 | 调用上游题目建模模块 / SymPy 等现有工具 |
| 实际教学覆盖提取 | AI + 规则 |
| Skill / Task Feature / Error Pattern 映射 | AI + 知识底座检索及规则 |
| 支持程度确认 | AI + 时间及提示记录校验 |
| 覆盖及技能证据去重、ID 校验、版本管理 | 程序 |

## 14. 验收标准

### 14.1 原有流程验收

1. 本模块只处理课堂场景数据和课堂事件。
2. 作业数据不得进入本章处理流程。
3. Context 不在本章生成。
4. Lesson Kit Planning 不在本章生成。
5. 第一章不依赖计划教学环节才能运行。
6. 第一章不负责比较计划教学内容与课堂实际执行差异。
7. 系统能够保存课堂音频和转写。
8. Transcript Segment 不得直接等同于 Event。
9. 系统能够通过规则生成 Candidate Cut。
10. AI 能够对 Candidate Cut 进行保留、合并、拆分和丢弃。
11. Final Cut 应尽量对应一个完整主要课堂过程。
12. 完整“提问—回答—提示—修正”不得因为机械时间切分而被无意义拆散。
13. 从 Final Cut 提取初步事件时，每个 Final Cut 最多生成一个主要事件。
14. 初步转写事件只能包含当前转写能够支持的事实。
15. 学生课堂系统答案必须独立保存。
16. 学生课堂系统答案必须能够独立分析。
17. 学生课堂系统答案能够独立生成课堂事件。
18. 学生答案事件不依赖课堂转写才能成立。
19. 系统应尝试将学生答案与相关练习、提示和讲评 Cut 对齐。
20. PPT 不得独立生成课堂事件。
21. 板书不得独立生成课堂事件。
22. 系统必须区分课件“存在”与课堂“实际展示”。
23. PPT 和板书可以作为课堂事件的来源和补充信息。
24. 系统能够对转写、学生答案、PPT 和板书进行多来源对齐。
25. AI 二次确认能够修正事件摘要、事件类型、Topic、Skill 和题目关联。
26. 同一事实不得因为多个课堂来源重复生成多个最终事件。
27. 不同主体的独立事件原则上应分别保存。
28. 老师事件和学生事件可以通过 `relatedEventIds` 建立关联。
29. 系统不得根据事件之间的时间关系直接建立未经验证的因果关系。
30. 学生说“懂了”只能记录为学生自我表达。
31. 学生沉默、点头、没有提问不得被解释为理解。
32. 系统不得根据单次课堂行为直接判断长期掌握状态。
33. 系统不得输出学生心理、态度和性格判断。
34. 低质量或冲突的原始数据不得强制生成高置信度事件。
35. 最终课堂事件必须包含 `eventId`、`eventSource`、`eventType` 和 `observableSummary`。
36. 最终课堂事件应尽可能包含课程、学生、Topic、Skill 和题目关联。
37. 最终课堂事件必须尽可能保存 `sourceRefs`。
38. 系统不建立独立 Evidence 数据实体。
39. 最终事件必须符合第三章 Event Pool 的统一输入规范。
40. 本模块输出课堂事件及内嵌覆盖记录、技能证据，不负责决定哪些事件最终进入 Context，也不维护累计状态。
41. 当课堂事件能够明确关联到学生实际经历过的 Lesson Kit 教学内容时，可以保存对应的 `lessonStepIds`。
42. `lessonStepIds` 为可选关联，无法可靠关联时不得影响课堂事件成立。
43. `lessonStepIds` 只表示历史教学上下文关联，不得用于自动推断教学方法与学生表现之间的因果关系。
44. 系统不得根据 `lessonStepIds` 自动判断某种教学方法有效或无效。


### 14.2 新增功能验收（Demo 一元一次方程）

以下为模拟测试场景，使用 `TutorLoop_demo_math_kb_seed_v1.json` 作为数据范围，不代表真实学生结果。

| 场景 | 预期结果 |
|---|---|
| 教案计划讲去分母，但课堂只讲移项 | 仅记录移项实际覆盖，不将去分母标为已讲授 |
| 教师实际讲解并示范去括号，PPT及板书重复出现 | 保留实际讲解/示范事实，不因多来源重复计数 |
| 老师布置去括号练习，尚未收到作答 | 记录 practice_assigned，不认定学生完成练习 |
| 学生将3(x-2)写成3x-2 | 匹配 expand_parentheses、distribution_term_omitted 及相应 Task Feature |
| 提示后正确订正同一道题 | 保留首次错误与新订正证据，不计为独立新题正确 |
| 未确认是否获得帮助 | supportLevel=unknown |
| 首步错误，后续移项和系数化为1局部正确 | 分别记录局部表现，不将整题错误传播给所有技能 |
| 仅提交最终答案或采用合法替代解法 | 不虚构中间步骤；验证实际解法 |
| 口头回答和系统答案经确认是同一行为 | 共用证据标识，不重复聚合 |
| 新题或错误超出底座覆盖范围 | 保留事件及未映射内容，不创建正式 ID |
| 重新处理同一课堂 | 有效覆盖记录及技能证据不重复计数 |
| 无法确认学生或实际教学对象 | 不更新对应个人或班级累计状态 |

验收仅要求本章正确输出事实、有效引用及可追溯的结构化证据；Teaching Progress、Student Skill State 的累计判断及 Lesson Kit 生成由后续模块验收。
