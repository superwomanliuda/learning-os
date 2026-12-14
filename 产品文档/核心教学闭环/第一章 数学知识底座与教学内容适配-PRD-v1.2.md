# 数学知识底座与教学内容适配 PRD v1.2

## 目录

1. 产品目标与整体架构
   - 1.1 产品目标
   - 1.2 整体架构
   - 1.3 模块职责与边界
   - 1.4 核心设计原则
   - 1.5 V1 非目标
2. 数学知识底座核心领域模型
   - 2.1 模块作用
   - 2.2 Topic（知识主题）
   - 2.3 Skill（技能）
   - 2.4 Skill Relation（技能关系）
   - 2.5 Task Feature（任务特征）
   - 2.6 Common Error Pattern（常见错误模式）
   - 2.7 核心对象关系
3. 教学内容适配模块
   - 3.1 模块作用
   - 3.2 输入与触发时机
   - 3.3 渐进式教材解析
   - 3.4 Curriculum Mapping（课程映射）
   - 3.5 Learning Objective（教学目标）
   - 3.6 Teaching Context（教学上下文）
   - 3.7 处理流程与输出
   - 3.8 与 Teaching Progress 的关系
4. 题目建模与数学验证模块
   - 4.1 模块作用
   - 4.2 输入与触发时机
   - 4.3 Question Model（题目模型）
   - 4.4 Solution Path（解法路径）
   - 4.5 Solution Step（解题步骤）
   - 4.6 Runtime Question Modeling（运行时题目建模）
   - 4.7 数学验证
   - 4.8 Question Model 数据结构
   - 4.9 异常处理
   - 4.10 与课堂、作业诊断的关系
5. 数学知识底座数据建设与维护
   - 5.1 原始资料准备
   - 5.2 结构化数据产出
   - 5.3 数据生成与审核要求
   - 5.4 数据质量验证
   - 5.5 数据扩展与版本管理
6. V1 数据覆盖范围
   - 6.1 教学内容覆盖范围
   - 6.2 Topic 清单
   - 6.3 Skill 清单
   - 6.4 Skill Relation 清单
   - 6.5 Task Feature 清单
   - 6.6 Error Pattern 清单
   - 6.7 初始化数据交付物
7. 验收标准
   - 7.1 数学知识底座
   - 7.2 教学内容适配模块
   - 7.3 题目建模与数学验证模块
   - 7.4 端到端样例验证

---

# 1. 产品目标与整体架构

## 1.1 产品目标

建立统一的数学知识底座，使 TutorLoop 能够理解不同学校使用的教材、教学资料和数学题目，并将其映射到统一的知识与技能体系。

数学知识底座最终服务于三个核心产品目标：

- Teaching Progress（教学进度）：记录老师实际教过什么、教到什么程度。
- Student Skill State（学生技能状态）：记录学生在各项数学技能上的实际表现及变化。
- Lesson Kit（教学材料）：结合教学进度和学生表现，生成下一节课所需的教学材料。

TutorLoop 适配学校现有教学体系，而不是要求学校适配 TutorLoop。

## 1.2 整体架构

```text
                  数学知识底座
       Topic / Skill / Skill Relation
          / Task Feature / Error Pattern
                       │
         ┌─────────────┴─────────────┐
         ↓                           ↓
   教学内容适配模块           题目建模与数学验证模块
         ↑                           ↑
   教材、教案、讲义           课堂题目、作业、试卷
         │                           │
         ↓                           ↓
   Teaching Context              Question Model
   教学目标及计划内容             题目结构及技能映射
         │                           │
─────────┼───────────────────────────┼─────────
         │       以下为下游模块       │
         ↓                           ↓
     课堂数据处理                课堂 / 作业数据处理
         │                           │
         └─────────────┬─────────────┘
                       ↓
                   Event Pool
                       │
         ┌─────────────┴─────────────┐
         ↓                           ↓
   Teaching Progress          Student Skill State
   实际教过什么                 学生学得怎么样
         │                           │
         └─────────────┬─────────────┘
                       ↓
                     Context
        教学目标 + 教学进度 + 学生技能状态
                 + 关键历史事件
                       ↓
                     Planning
                       ↓
                    老师确认
                       ↓
                    Lesson Kit
                       ↓
                    下一轮教学
```

## 1.3 模块职责与边界

本 PRD 定义一个核心领域模型、两个业务功能模块及知识底座数据建设规范。

| 模块                   | 职责                               | 输出                         |
| ---------------------- | ---------------------------------- | ---------------------------- |
| 数学知识底座           | 统一定义数学知识、技能及相关关系   | 标准化数学领域对象           |
| 教学内容适配           | 理解学校现有教学资料及教学目标     | Teaching Context             |
| 题目建模与数学验证     | 理解数学题目、解法及涉及技能       | Question Model、数学验证结果 |
| 知识底座数据建设与维护 | 建设、验证和维护结构化知识底座数据 | 知识底座初始化数据及后续版本 |

下游模块职责：

| 模块                | 职责                               |
| ------------------- | ---------------------------------- |
| 课堂数据处理        | 识别实际教学内容及学生课堂表现     |
| 作业数据处理        | 分析学生作答、诊断、反馈及订正     |
| Teaching Progress   | 持续维护实际教学覆盖情况           |
| Student Skill State | 持续维护学生技能表现               |
| Context             | 整合当前教学任务相关的信息         |
| Planning            | 决定下一步教学策略                 |
| Lesson Kit          | 根据已确认的 Planning 生成教学材料 |

本 PRD 仅定义与下游模块的接口关系，不详细定义其内部业务逻辑。

## 1.4 核心设计原则

- 不同教材和教学顺序共用统一数学知识底座。
- Skill 必须具有跨题目复用及教学诊断价值。
- 系统支持此前未见过的题目，不依赖完整题库。
- 学生的错误表现不等于其认知原因或长期技能状态。
- 已教过的内容不等于学生已经学会的内容。
- 无法可靠映射或验证的内容应保留不确定性。
- 数学知识底座采用渐进式建设，不要求一次性覆盖全部 K12 数学内容。

## 1.5 V1 非目标

V1 暂不实现：

- 覆盖全部 K12 数学内容的完整知识底座；
- 覆盖所有数学题目的完整题库；
- 提前枚举每道题的全部合法解法；
- 自研完整数学计算引擎；
- 教师教学方法建模（Teaching Approach）；
- 教师用语及表达风格建模（Teacher Terminology）；
- 教学方法与学生表现的关联或效果评价模型；
- 未经审核自动扩展正式知识底座；
- 未经真实学生数据验证的复杂能力评分模型。

原始课堂记录及教学资料仍应保留，供后续版本扩展使用。

---

# 2. 数学知识底座核心领域模型

## 2.1 模块作用

为不同教材、题目及学生学习行为提供统一的数学坐标系。

例如：

```text
题目 A：3(x-2)=15
题目 B：5(x+4)=30
题目 C：2-(x-3)=5
```

三道题形式不同，但都可能涉及同一个 Skill：正确去括号。

通过统一 Skill，系统可以跨题目、跨课堂和跨作业聚合学生表现，而不需要反复判断不同自然语言描述是否指向同一种能力。

核心领域对象：

| 对象           | 定义                 | 用途                       |
| -------------- | -------------------- | -------------------------- |
| Topic          | 数学知识主题         | 知识分类、课程定位         |
| Skill          | 可观察的数学能力     | 学生表现分析与聚合         |
| Skill Relation | 技能之间的关系       | 基础能力追溯、综合技能分析 |
| Task Feature   | 使用技能时的任务条件 | 区分不同情境下的技能表现   |
| Error Pattern  | 可观察的数学错误形式 | 错误识别及重复错误聚合     |

上述对象的具体初始化数据由第五章定义的建设流程产出，本次版本覆盖范围见第六章。

## 2.2 Topic（知识主题）

### 定义

Topic 表示数学课程中的知识主题，用于组织数学知识、技能、题目和教学资料。

Topic 支持层级结构，但不直接描述学生能力。

例如：

```text
代数
└── 方程
    └── 一元一次方程
        ├── 方程的概念与性质
        ├── 解一元一次方程
        └── 一元一次方程的实际应用
```

### 数据结构

```json
{
  "topicId": "solving_linear_equation",
  "nameZh": "解一元一次方程",
  "nameEn": "Solving Linear Equations",
  "parentTopicId": "linear_equation_one_variable",
  "description": "一元一次方程的求解方法及数学依据",
  "status": "active",
  "version": 1
}
```

### 使用规则

- Topic 不绑定特定教材版本或章节编号。
- 不同教材章节可以映射到同一 Topic。
- Topic 和 Skill 可以建立多对多关系。
- Topic 不用于直接判断学生能力状态。

## 2.3 Skill（技能）

### 定义

Skill 表示学生完成数学任务时，可以通过具体行为观察和重复验证的能力单元。

### Skill 类型

| 类型       | 含义     | 示例                 |
| ---------- | -------- | -------------------- |
| conceptual | 概念理解 | 理解等式性质         |
| procedural | 数学操作 | 合并同类项           |
| reasoning  | 数学推理 | 根据条件推导结论     |
| modeling   | 数学建模 | 根据数量关系建立方程 |

一个 Skill 可以具有多个类型。

### Skill 层级

| 层级      | 定义                                     | 示例           |
| --------- | ---------------------------------------- | -------------- |
| atomic    | 当前诊断粒度下可相对独立观察的技能       | 移项、去括号   |
| composite | 需要组合多项技能并完成整体数学任务的能力 | 解一元一次方程 |

Atomic Skill（基础技能）不代表数学上无法进一步拆分，而是当前版本暂不继续细分。

Composite Skill（综合技能）示例：

```text
解一元一次方程
├── 移项
├── 合并同类项
├── 去括号
├── 系数化为 1
└── 去分母
```

### Skill 粒度原则

Skill 应同时满足：

- 具有明确数学含义；
- 具有可观察行为；
- 能够跨题目复用；
- 具有独立教学或诊断价值。

避免粒度过粗，例如将所有方程错误都归入“解一元一次方程”。

避免粒度过细，例如将正系数去括号、负系数去括号分别定义为独立 Skill。

上述情境优先通过同一 Skill 下的 Task Feature 和 Error Pattern 区分。

### 数据结构

```json
{
  "skillId": "expand_parentheses",
  "nameZh": "正确去括号",
  "nameEn": "Expand Parentheses",
  "skillTypes": ["procedural"],
  "skillLevel": "atomic",
  "topicIds": ["algebraic_expression_operations", "solving_linear_equation"],
  "description": "利用分配律展开括号，正确处理各项乘数和符号。",
  "observableBehaviors": [
    "括号外系数正确作用于每一项",
    "正确处理单独负号和负系数"
  ],
  "prerequisiteSkillIds": ["perform_rational_number_operations"],
  "componentSkillIds": [],
  "status": "active",
  "version": 1
}
```

## 2.4 Skill Relation（技能关系）

Skill 之间支持 Prerequisite 和 Component 两种关系。

### Prerequisite Skill（前置技能）

表示学习或执行某项技能时通常需要具备的基础能力。

例如：

```text
理解并应用等式性质
        ↓
       移项
```

主要用途：

- 查询相关基础能力；
- 追溯学生困难的可能来源；
- 支持 Context 和 Planning 判断是否需要补充前置内容。

前置技能不代表严格的学习顺序，也不允许自动传播能力判断。

例如，学生移项错误，不代表其一定不理解等式性质。

### Component Skill（组成技能）

表示完成某项综合技能时可能使用的具体技能。

例如：

```json
{
  "skillId": "solve_linear_equation",
  "componentSkillIds": [
    "transpose_terms",
    "combine_like_terms",
    "expand_parentheses",
    "normalize_variable_coefficient",
    "clear_denominators"
  ]
}
```

主要用途：

- 分析综合任务涉及的具体技能；
- 区分整体任务失败与局部技能错误；
- 支持综合技能表现分析。

组成技能不代表每道题必须使用全部技能，也不规定固定执行顺序。

综合技能状态不能由组成技能状态简单求平均得到。

### 两种关系的区别

| 关系         | 含义               | 示例                           |
| ------------ | ------------------ | ------------------------------ |
| Prerequisite | 某项技能的基础依赖 | 等式性质是移项的基础           |
| Component    | 综合技能的组成部分 | 移项是解方程可能使用的组成技能 |

V1 通过 Skill 中的 `prerequisiteSkillIds` 和 `componentSkillIds` 保存关系。

## 2.5 Task Feature（任务特征）

### 定义

Task Feature 描述学生使用某项 Skill 时所处的具体数学条件。

其作用是在不增加大量 Skill 的情况下，区分学生在不同任务情境中的表现。

例如：

```text
Skill：正确去括号

Task Features：
- 括号外为正系数
- 括号前为单独负号
- 括号外为负系数且绝对值不为1
- 括号内包含负数项
```

系统可以据此识别学生在正系数去括号和负系数去括号时的表现差异。

### 数据结构

```json
{
  "featureId": "negative_outer_coefficient",
  "nameZh": "括号外为负系数且绝对值不为 1",
  "description": "展开括号时外部乘数为负且不等于 -1。",
  "relatedSkillIds": ["expand_parentheses"],
  "status": "active",
  "version": 1
}
```

### 使用规则

- Task Feature 必须具有教学区分价值。
- 不为每一种数字组合建立 Task Feature。
- 同一个数学步骤可以关联多个 Task Feature。
- Task Feature 优先关联具体步骤，而非仅关联整道题。
- Task Feature 同时适用于正确表现和错误表现。

## 2.6 Common Error Pattern（常见错误模式）

### 定义

Common Error Pattern 表示具有明确数学含义、可以跨题目识别的错误形式。

例如：

```text
3(x-2) → 3x-2

Error Pattern：
去括号时漏乘某一项
```

Error Pattern 描述实际发生的错误，不直接描述学生产生错误的认知原因。

### 数据结构

```json
{
  "errorPatternId": "distribution_term_omitted",
  "nameZh": "去括号时漏乘某一项",
  "relatedSkillIds": ["expand_parentheses"],
  "description": "括号外乘数没有作用于括号内某一项。",
  "examples": [
    {
      "before": "3(x-2)",
      "after": "3x-2"
    },
    {
      "before": "-2(x+3)",
      "after": "-2x+3"
    }
  ],
  "status": "active",
  "version": 1
}
```

### 使用规则

- 一个 Skill 可以关联多个 Error Pattern。
- 一个 Error Pattern 可以关联多个相关 Skill。
- 根据学生实际作答匹配 Error Pattern，而非仅根据最终答案。
- 无法可靠匹配时，保留未分类错误或候选匹配结果。
- 避免为同一种错误建立多个同义 Pattern。
- 同一次错误匹配多个 Pattern 时，不重复统计错误次数。

未分类错误可以用于提出 Candidate Error Pattern，但不得自动加入正式知识底座。

## 2.7 核心对象关系

```text
Topic
  │
  └── Skill
       │
       ├── Prerequisite Skill
       │   基础能力依赖
       │
       ├── Component Skill
       │   综合能力的组成部分
       │
       ├── Task Feature
       │   使用技能的任务条件
       │
       └── Error Pattern
           可观察的错误形式
```

例如：

| 对象               | 示例               |
| ------------------ | ------------------ |
| Topic              | 解一元一次方程     |
| Composite Skill    | 解一元一次方程     |
| Atomic Skill       | 正确去括号         |
| Prerequisite Skill | 基础有理数运算     |
| Task Feature       | 括号外为负系数     |
| Error Pattern      | 去括号时漏乘某一项 |

这些对象共同为教学内容适配、题目建模、课堂分析和作业诊断提供标准化数学标识。

---

# 3. 教学内容适配模块

## 3.1 模块作用

将学校实际使用的教材、教案、讲义等资料映射到数学知识底座，明确：

- 当前教学内容是什么；
- 当前教学目标是什么；
- 本次教学重点涉及哪些 Skill；
- 有哪些教学要求及约束。

**输入：** 学校及老师提供的教学资料、教学目标和要求。

**输出：** Teaching Context、Curriculum Mapping。

**使用方：** 课堂数据处理、Teaching Progress、Context、Planning、Lesson Kit。

本模块负责理解计划教学内容，不负责判断实际课堂已经教过什么。

## 3.2 输入与触发时机

### 输入

| 输入               | 用途                                 |
| ------------------ | ------------------------------------ |
| 学校使用的教材     | 确定课程范围及内容结构               |
| 教材目录           | 建立课程地图                         |
| 教案、PPT、讲义    | 识别具体教学内容及目标               |
| 老师提供的教学进度 | 确定当前教学位置，辅助初始化历史进度 |
| 老师的教学要求     | 确定内容范围及教学约束               |
| 官方教学设计       | 参考教学目标及课时安排               |

不同学校可以提供不同类型的资料，不强制要求资料齐全。

### 触发时机

- 老师首次接入并提供教材；
- 老师开始新的章节或课时；
- 老师上传或修改教学资料；
- 老师调整教学目标、教学进度或教学要求。

资料未发生变化时，优先复用已有解析结果。

## 3.3 渐进式教材解析

采用 Progressive Curriculum Parsing（渐进式教材解析），不要求提前深度解析整本教材。

| 解析范围     | 解析深度 | 输出                                   |
| ------------ | -------- | -------------------------------------- |
| 整本教材     | 目录级   | 章节结构、课程地图                     |
| 当前章节     | 结构级   | Topic、主要 Skill、章节内容            |
| 当前课时     | 深度解析 | 教学目标、主要及辅助技能、计划教学内容 |
| 相关前置内容 | 按需解析 | 与前置技能相关的教学内容               |

例如：

```text
人教版七年级上册
→ 建立六个章节的课程地图

第五章 一元一次方程
→ 解析章节内容及主要技能

5.2 解一元一次方程
→ 解析当前课时目标及具体教学内容

相关前置内容
→ 按需解析整式的加减、等式性质等
```

不要求对教材中的所有例题和练习提前建立 Question Model。

## 3.4 Curriculum Mapping（课程映射）

将教材章节、课时及教学资料中的内容映射到统一 Topic 和 Skill。

例如，人教版七年级上册 5.2 的官方参考课时：

| 参考课时  | 主要内容               |
| --------- | ---------------------- |
| 第 1 课时 | 合并同类项、系数化为 1 |
| 第 2 课时 | 移项、合并同类项       |
| 第 3 课时 | 去括号及综合解方程     |
| 第 4 课时 | 去分母及综合解方程     |

实际老师可以将移项、去括号和合并同类项安排在同一课时。

系统应保留实际教学安排，同时映射到相同 Skill，不要求老师按照官方参考课时教学。

映射结果应保存：

- 原始资料及位置引用；
- 对应教材章节或课时；
- Topic IDs；
- Skill IDs；
- 映射状态；
- 必要的人工修正记录。

无法可靠映射的内容应保留原始信息，并标记为未映射。

## 3.5 Learning Objective（教学目标）

Learning Objective 表示当前教学任务希望学生达到的学习目标。

教学目标可以来自老师明确输入、老师提供的教学资料、教材或官方教学设计。

系统应区分：

| 状态              | 含义                       |
| ----------------- | -------------------------- |
| teacher_confirmed | 老师明确提供或确认的目标   |
| inferred          | 系统根据资料推断的候选目标 |

老师明确提供的教学目标优先于系统推断结果。

### Primary Skill 与 Secondary Skill

| 类型                        | 定义                             |
| --------------------------- | -------------------------------- |
| Primary Skill（主要技能）   | 当前教学任务重点讲授或验证的技能 |
| Secondary Skill（辅助技能） | 完成当前教学任务时涉及的其他技能 |

例如：

```text
Learning Objective：
能够通过移项解一元一次方程。

Primary Skills：
- 移项

Secondary Skills：
- 合并同类项
- 系数化为1
```

Primary 和 Secondary 是 Skill 在当前教学任务中的角色，不是 Skill 的固定属性。

## 3.6 Teaching Context（教学上下文）

Teaching Context 是教学内容适配模块的结构化输出，描述当前教学任务的背景、目标、计划内容及约束。

### 数据结构

```json
{
  "teachingContextId": "tc_001",
  "teachingScopeId": "scope_001",
  "curriculumId": "pep_math_grade7_semester1_2024",
  "grade": "七年级",
  "semester": "上学期",
  "currentChapter": "第五章 一元一次方程",
  "currentLesson": "5.2 解一元一次方程",
  "topicIds": ["solving_linear_equation"],
  "learningObjectives": [
    {
      "description": "能够通过移项及合并同类项求解一元一次方程",
      "confirmationStatus": "teacher_confirmed",
      "sourceRefs": []
    }
  ],
  "primarySkillIds": ["transpose_terms", "combine_like_terms"],
  "secondarySkillIds": ["normalize_variable_coefficient"],
  "plannedTeachingContent": ["移项", "合并同类项", "系数化为1"],
  "lessonDurationMinutes": 45,
  "teacherRequirements": ["暂不涉及去分母"],
  "sourceRefs": [],
  "version": 1
}
```

`teachingScopeId` 用于关联具体教学对象，例如班级、教学小组或一对一教学中的学生。

教学时长及老师要求等信息未知时允许为空，不由 AI 强制补全。

Teaching Context 随教学任务变化更新，并保留历史版本。

## 3.7 处理流程与输出

### 处理流程

```text
老师提供教材及教学资料
        ↓
识别教材版本、章节和当前教学位置
        ↓
根据当前教学范围解析资料
        ↓
检索数学知识底座
        ↓
映射 Topic 和 Skill
        ↓
提取教学目标及计划教学内容
        ↓
区分主要技能与辅助技能
        ↓
提取教学约束及老师要求
        ↓
生成 Teaching Context
        ↓
必要时由老师确认或修改
```

### 输出

| 输出                     | 使用方                          |
| ------------------------ | ------------------------------- |
| Curriculum Mapping       | 教学进度管理、教学资料检索      |
| Teaching Context         | 课堂数据处理、Context、Planning |
| Learning Objective       | 课堂分析、Context、Lesson Kit   |
| 计划教学内容及相关 Skill | Teaching Progress、Planning     |
| 原始资料引用             | 教学材料生成及信息回溯          |

### 实现方式

| 执行方 | 职责                                                |
| ------ | --------------------------------------------------- |
| LLM    | 教学资料理解、目标提取、Topic 和 Skill 映射         |
| 程序   | 资料管理、知识底座检索、ID 校验、结果保存及版本管理 |
| 老师   | 确认或修正教学目标、教学内容及要求                  |

## 3.8 与 Teaching Progress 的关系

Teaching Context 和 Teaching Progress 是两个独立对象。

| 对象              | 职责                           |
| ----------------- | ------------------------------ |
| Teaching Context  | 当前计划教什么、教学目标是什么 |
| Teaching Progress | 实际已经教过什么、教到什么程度 |

例如：

| 教学内容   | 计划教学内容 | 实际教学进度 |
| ---------- | ------------ | ------------ |
| 合并同类项 | 已安排       | 已讲授并练习 |
| 移项       | 已安排       | 已讲授并练习 |
| 去括号     | 已安排       | 仅初步介绍   |
| 去分母     | 未安排       | 尚未讲授     |

Teaching Progress 的历史信息可以由老师明确提供或确认，用于初始化。

后续教学进度根据实际课堂记录及老师确认持续更新。

不能仅根据以下信息认定某项内容已经完成教学：

- 教材中的章节顺序；
- 教案中的计划内容；
- 已生成的 Lesson Kit；
- 当前课时所在位置。

教学进度必须与对应教学对象关联。没有实际教学证据时，不应自动判断为已教或未教。

Teaching Progress 的详细数据结构、状态分类及更新机制由下游 PRD 定义。

---

# 4. 题目建模与数学验证模块

## 4.1 模块作用

理解数学题目的结构、可能解法及涉及的 Skill，为课堂和作业诊断提供数学依据。

例如：

```text
题目：
3(x-2)=4x+5

候选解法：
3x-6=4x+5        去括号
3x-4x=5+6        移项
-x=11            合并同类项
x=-11            系数化为1
```

当学生提交实际解题过程时，课堂或作业模块可以结合 Question Model 判断数学操作是否正确、识别实际使用的 Skill、匹配错误模式并生成 Skill Evidence。

**输入：** 数学题目、参考答案（如有）、数学知识底座。

**输出：** Question Model、数学验证结果。

**使用方：** 课堂数据处理、作业数据处理。

本模块不直接判断学生长期能力状态。

## 4.2 输入与触发时机

### 输入

| 输入                   | 用途                                |
| ---------------------- | ----------------------------------- |
| 原始题目               | 理解题意及数学条件                  |
| 题目图片或结构化文本   | 获取数学表达式                      |
| 已有答案及解析（如有） | 辅助理解和验证                      |
| 数学知识底座           | 检索相关 Topic、Skill、Task Feature |
| 已有 Question Model    | 检查是否可以复用                    |

参考答案和解析属于待验证信息，不默认其一定正确。

### 触发时机

- 老师上传新题目；
- 课堂中出现需要分析的题目；
- 作业或试卷中出现新题目；
- 学生采用已有模型未覆盖的解法；
- 已有 Question Model 因知识底座版本变化需要更新。

## 4.3 Question Model（题目模型）

Question Model 是一道数学题目的结构化描述。

主要包含：

| 内容              | 含义           |
| ----------------- | -------------- |
| Question Content  | 原始题目内容   |
| Topic             | 相关数学主题   |
| Known Conditions  | 已知条件       |
| Unknowns          | 未知量         |
| Core Relations    | 核心数学关系   |
| Solution Paths    | 候选解法路径   |
| Solution Steps    | 具体解题步骤   |
| Skill Mapping     | 涉及的数学技能 |
| Task Features     | 数学任务特征   |
| Expected Answer   | 候选答案       |
| Validation Status | 数学验证状态   |

Question Model 独立于具体学生，不包含学生作答、诊断结论或技能状态。

题目涉及的 Skill 与当前教学重点必须分开保存。

同一道题可以被不同老师用于验证不同 Skill，其教学用途由具体教学任务决定，不改变题目本身的数学结构。

## 4.4 Solution Path（解法路径）

Solution Path 表示一道题目的可能解法。

一道题可以存在多个合法 Solution Path。

例如：

```text
题目：
2(x+3)=10

解法 A：
2x+6=10
2x=4
x=2

解法 B：
x+3=5
x=2
```

解法 A 使用去括号，解法 B 可以直接通过等式性质求解。

使用规则：

- 不要求提前枚举全部合法解法。
- 不规定固定的解题步骤及顺序。
- 学生采用模型之外的解法时，应动态解析和验证。
- 不因学生解法与参考答案不同而直接判错。

## 4.5 Solution Step（解题步骤）

Solution Step 表示解法路径中的具体数学操作。

每个步骤关联变形前后的数学表达式、数学操作、Skill、Task Feature 及数学验证状态。

例如：

```json
{
  "solutionStepId": "step_001",
  "before": "3(x-2)=15",
  "after": "3x-6=15",
  "operation": "展开括号",
  "skillIds": ["expand_parentheses"],
  "taskFeatureIds": ["positive_outer_coefficient", "negative_inner_term"],
  "validationStatus": "validated"
}
```

一个步骤可以关联多个 Skill。

Question Model 中的 Solution Step 是可能出现的数学操作，不代表学生实际上执行了该步骤。

## 4.6 Runtime Question Modeling（运行时题目建模）

### 定义

系统遇到此前未见过的题目时，动态生成 Question Model，不依赖预先建设的完整题库。

### 处理流程

```text
新题进入系统
        ↓
识别题目内容及数学表达式
        ↓
检查是否存在可复用的 Question Model
        │
        ├── 存在有效模型 → 复用
        │
        └── 不存在有效模型
                    ↓
            解析题意及数学条件
                    ↓
            识别未知量和核心关系
                    ↓
            生成候选 Solution Paths
                    ↓
            拆分 Solution Steps
                    ↓
            检索并映射已有 Skill
                    ↓
            识别 Task Feature
                    ↓
            数学验证
                    ↓
            保存 Question Model
```

### 已有模型复用

复用前应检查：

- 题目数学条件及提问目标是否一致；
- 已有模型是否有效；
- 引用的知识底座对象及版本是否有效；
- 数学验证状态是否满足当前使用要求。

相似题目可以参考已有模型的解题结构，但不能未经验证直接复用具体答案及解题步骤。

## 4.7 数学验证

### 实现方式

V1 不自研完整数学引擎，优先复用现有数学计算库。

| 工具             | 用途                                     |
| ---------------- | ---------------------------------------- |
| SymPy            | 符号计算、表达式化简、等价判断、方程求解 |
| Python fractions | 精确分数运算                             |
| Python decimal   | 十进制运算及精度控制                     |
| Python math      | 基础数值及数学函数计算                   |
| 程序规则         | 明确的数学条件和业务规则校验             |

TutorLoop 自身负责数学表达式结构化、工具调用、结果校验及业务流程。

### V1 验证范围

围绕一元一次方程，优先支持：

- 数值计算正确性验证；
- 代数表达式等价性验证；
- 方程求解；
- 方程变形前后的解集等价判断；
- 候选答案代入验证。

例如：

```text
输入：
3(x-2)
3x-6

验证：
两个表达式是否等价

输出：
数学验证通过
```

方程验证需要考虑适用条件，例如定义域、除数非零，以及变形是否引入或丢失解。

数学等价性通过，不代表学生实际使用的数学方法已被正确识别。

### 验证状态

| 状态                | 含义                       |
| ------------------- | -------------------------- |
| validated           | 当前数学内容已通过相应验证 |
| partially_validated | 部分数学内容已验证         |
| invalid             | 验证发现数学错误           |
| unverified          | 当前工具无法完成验证       |

数学验证通过只代表对应数学事实通过检查，不代表题意解析、技能映射及诊断结论一定正确。

### LLM 与数学工具职责

| 执行方   | 职责                                                 |
| -------- | ---------------------------------------------------- |
| LLM      | 理解自然语言题意、生成候选解法、映射技能及任务特征   |
| 数学工具 | 验证可确定计算的数学事实                             |
| 程序     | 管理工具调用、适用条件、异常处理、验证结果及数据保存 |

LLM 不得将未经过数学工具验证的内容标记为数学工具验证通过。

## 4.8 Question Model 数据结构

```json
{
  "questionModelId": "qm_001",
  "questionId": "question_001",
  "questionContent": "3(x-2)=4x+5，求x",
  "topicIds": ["solving_linear_equation"],
  "involvedSkillIds": [
    "solve_linear_equation",
    "expand_parentheses",
    "transpose_terms",
    "combine_like_terms",
    "perform_rational_number_operations",
    "normalize_variable_coefficient"
  ],
  "knownConditions": ["3(x-2)=4x+5"],
  "unknowns": ["x"],
  "coreRelations": ["3(x-2)=4x+5"],
  "solutionPaths": [
    {
      "solutionPathId": "path_001",
      "steps": [
        {
          "solutionStepId": "step_001",
          "before": "3(x-2)=4x+5",
          "after": "3x-6=4x+5",
          "operation": "去括号",
          "skillIds": ["expand_parentheses"],
          "taskFeatureIds": [
            "positive_outer_coefficient",
            "negative_inner_term"
          ],
          "validationStatus": "validated"
        },
        {
          "solutionStepId": "step_002",
          "before": "3x-6=4x+5",
          "after": "3x-4x=5+6",
          "operation": "移项",
          "skillIds": ["transpose_terms"],
          "taskFeatureIds": ["variables_on_both_sides"],
          "validationStatus": "validated"
        },
        {
          "solutionStepId": "step_003",
          "before": "3x-4x=5+6",
          "after": "-x=11",
          "operation": "合并同类项及数值计算",
          "skillIds": [
            "combine_like_terms",
            "perform_rational_number_operations"
          ],
          "taskFeatureIds": [],
          "validationStatus": "validated"
        },
        {
          "solutionStepId": "step_004",
          "before": "-x=11",
          "after": "x=-11",
          "operation": "系数化为1",
          "skillIds": ["normalize_variable_coefficient"],
          "taskFeatureIds": ["negative_variable_coefficient"],
          "validationStatus": "validated"
        }
      ]
    }
  ],
  "expectedAnswer": "x=-11",
  "validationStatus": "validated",
  "mappingStatus": "mapped",
  "knowledgeBaseVersion": 1,
  "version": 1,
  "sourceRefs": []
}
```

以上为数据结构示例。实际运行时，验证状态必须根据真实工具执行结果填写。

`involvedSkillIds` 表示题目任务及已建模解法涉及的技能，不代表所有学生均需使用这些技能。

## 4.9 异常处理

| 异常情况           | 处理方式                                   |
| ------------------ | ------------------------------------------ |
| 题目内容识别不完整 | 保留原始内容，标记待确认                   |
| 题目条件存在歧义   | 保留候选解释，不强制确定答案               |
| 参考答案错误       | 标记冲突，保留原始答案及验证结果           |
| 无法映射已有 Skill | 保留未映射步骤，必要时提出 Candidate Skill |
| 数学工具无法验证   | 标记 unverified                            |
| 学生采用未收录解法 | 动态解析及验证                             |
| 知识底座覆盖不足   | 保留原始分析结果，继续下游事件处理         |

知识底座覆盖不足或数学工具验证失败，不应阻断原有课堂和作业事件处理流程，也不得将未验证内容作为确定性数学结论。

## 4.10 与课堂、作业诊断的关系

本模块向课堂和作业模块提供：

- Question Model；
- 候选解法及数学依据；
- 数学验证能力；
- Skill、Task Feature 和 Error Pattern 的标准化标识。

下游模块根据学生实际行为生成 Skill Evidence。

例如：

```text
Question Model 中的正确操作：
3(x-2) → 3x-6

学生实际操作：
3(x-2) → 3x-2

诊断结果：
Skill：正确去括号
Task Feature：括号外为正系数
Error Pattern：去括号时漏乘某一项
```

学生实际表现必须基于真实作答，而不是直接复制 Question Model 中的技能列表。

诊断假设、诊断追问、反馈、订正、技能证据及学生技能状态的详细逻辑，由下游 PRD 定义。

---

# 5. 数学知识底座数据建设与维护

## 5.1 原始资料准备

### 目的

为数学知识底座建设人员明确所需的原始资料，以及这些资料如何用于建立和验证结构化数据。

原始资料是知识底座建设的输入，不是系统最终使用的知识底座数据。

### 原始资料范围

| 资料类型               | 用途                                 |
| ---------------------- | ------------------------------------ |
| 课程标准               | 参考知识范围及数学能力要求           |
| 教材目录及正文         | 识别知识主题、数学概念及技能         |
| 官方教学设计           | 参考教学目标、前置能力及能力递进关系 |
| 官方课件               | 补充教学内容、例题及教学重点         |
| 教师教案、讲义         | 参考实际教学内容及技能使用场景       |
| 代表性题目、作业、试卷 | 提取技能、任务特征并验证技能粒度     |
| 典型错误案例           | 建立 Error Pattern                   |
| 真实学生作答及诊断记录 | 验证错误模式、技能划分及实际诊断价值 |
| 教师反馈               | 修正知识底座定义及关系               |

### 资料要求

- 不限制具体教材版本。
- 不限制原始资料的文件格式，可以是 PDF、Word、PPT、图片、文本等。
- 不要求所有资料类型齐全。
- 根据当前知识底座建设范围按需收集。
- 真实学生数据应取得适当授权，并进行必要的隐私保护和去标识化处理。

Demo 阶段可以使用教材、教学设计、代表性题目和模拟错误完成初始建设。

真实学生数据不是 Demo 开发的前置条件，但对于后续教育有效性验证具有重要价值。

## 5.2 结构化数据产出

### 建设目标

将原始资料整理为符合第二章领域模型定义的结构化数据，作为研发初始化数学知识底座的输入。

### 交付结构

```text
知识底座初始化数据.json
├── metadata
│   数据版本、覆盖范围、来源及审核信息
├── topics
│   知识主题
├── skills
│   技能、前置技能关系、组成技能关系
├── taskFeatures
│   任务特征
└── errorPatterns
    错误模式
```

各对象完整字段定义见第二章。本节主要说明建设人员需要产出的具体数据内容。

### A. Topic 数据

需要产出：

- Topic ID；
- 中英文名称；
- 父级 Topic；
- 数学含义及范围。

示例：

```text
Topic ID：solving_linear_equation
名称：解一元一次方程
父级：linear_equation_one_variable
含义：一元一次方程的求解方法及数学依据
```

### B. Skill 数据

需要产出：

- Skill ID；
- 中英文名称；
- 技能类型及层级；
- 关联 Topic；
- 技能定义；
- 可观察行为。

示例：

```text
Skill ID：expand_parentheses
名称：正确去括号
类型：procedural
层级：atomic

技能定义：
利用分配律展开括号，正确处理各项乘数和符号。

可观察行为：
- 括号外系数正确作用于每一项
- 正确处理单独负号和负系数
```

技能定义不能只包含技能名称，应能够指导后续步骤映射及表现分析。

### C. Skill Relation 数据

需要为 Skill 定义相关前置技能及组成技能。

示例：

```json
{
  "skillId": "transpose_terms",
  "prerequisiteSkillIds": ["apply_equation_properties"],
  "componentSkillIds": []
}
```

综合技能示例：

```json
{
  "skillId": "solve_linear_equation",
  "prerequisiteSkillIds": ["understand_equation"],
  "componentSkillIds": [
    "transpose_terms",
    "combine_like_terms",
    "expand_parentheses",
    "normalize_variable_coefficient",
    "clear_denominators"
  ]
}
```

不单独建立重复的 Skill Relation 初始化文件，V1 直接将关系保存在 Skill 对象中。

### D. Task Feature 数据

需要产出：

- Task Feature ID；
- 名称；
- 数学条件定义；
- 关联 Skill。

示例：

```text
Feature ID：negative_outer_coefficient
名称：括号外为负系数且绝对值不为1
关联 Skill：expand_parentheses

适用条件：
括号外乘数为负数且不等于 -1。

代表性样例：
-2(x+3)
-3(x-4)
```

Task Feature 应具有明确的识别条件，避免仅以“难题”“复杂题”等模糊描述作为定义。

代表性样例可以保存在配套验证资料中。

### E. Error Pattern 数据

需要产出：

- Error Pattern ID；
- 名称；
- 关联 Skill；
- 可观察错误定义；
- 代表性错误示例。

示例：

```text
Error Pattern ID：distribution_term_omitted
名称：去括号时漏乘某一项
关联 Skill：expand_parentheses

错误定义：
括号外乘数没有作用于括号内某一项。

错误示例：
3(x-2) → 3x-2
5(x+4) → 5x+4
```

Error Pattern 应描述错误形式，不直接定义为“不理解分配律”等认知原因。

### F. 数据来源及验证资料

初始化数据应包含必要的 metadata：

- 数据版本；
- 适用 PRD 版本；
- 当前覆盖范围；
- 原始资料来源；
- 数据生成来源；
- 审核状态；
- 必要的使用限制。

同时准备配套验证资料，包括：

- 代表性正确题目及解法；
- 同一 Skill 的不同任务情境；
- 代表性错误作答；
- 独立于底座建设样例的新测试题；
- 必要的预期 Skill、Task Feature 和 Error Pattern 映射结果。

验证资料用于检查知识底座及系统功能，不属于正式题库建设要求。

## 5.3 数据生成与审核要求

### AI、人工与真实学生数据的职责

| 数据对象           | AI 可以完成的工作                | 人工审核重点                       | 真实学生数据要求             |
| ------------------ | -------------------------------- | ---------------------------------- | ---------------------------- |
| Topic              | 根据教材提取并整理知识层级       | 数学分类、层级及覆盖范围           | 不需要                       |
| Skill              | 提取技能、生成定义及可观察行为   | 数学含义、粒度及教学诊断价值       | 建议用于后续验证             |
| Prerequisite Skill | 提出基础能力依赖关系             | 依赖关系是否合理                   | 建议用于后续验证             |
| Component Skill    | 提出综合技能组成关系             | 是否正确反映综合能力               | 建议用于后续验证             |
| Task Feature       | 提取或构造具有区分价值的任务条件 | 定义是否明确、是否具有教学价值     | 建议用于后续验证             |
| Error Pattern      | 从资料提取或构造典型错误         | 错误形式是否成立、技能映射是否合理 | 优先使用真实学生数据         |
| 测试题及解法       | 构造新题、变式题及合法解法       | 数学正确性及测试覆盖范围           | 不需要                       |
| 模拟错误作答       | 构造可能出现的错误过程           | 错误的数学含义及测试价值           | 功能测试不需要，教育验证需要 |

### 数据来源分类

应区分以下来源：

| 来源         | 含义                                          |
| ------------ | --------------------------------------------- |
| 教学资料来源 | 从教材、教学设计、教师资料中提取              |
| AI 构造      | AI 根据数学规则生成的技能建议、题目或错误示例 |
| 真实学生来源 | 来自实际学生作答、课堂表现或诊断记录          |
| 混合来源     | 基于已有资料，由 AI 进一步补充或整理          |

数据来源可以记录在初始化文件 metadata 中，不要求每个领域对象重复保存完整原始资料。

不得将教材中的典型错误示例或 AI 构造错误标记为真实学生作答。

### 审核要求

知识底座数据的审核分为三个层次。

| 审核层次       | 主要内容                                 | 执行方                     |
| -------------- | ---------------------------------------- | -------------------------- |
| 数据结构审核   | 字段完整性、ID 唯一性、引用有效性        | 程序                       |
| 数学正确性审核 | 数学定义、计算结果、正确及错误示例       | 数学工具 + 人工            |
| 教学合理性审核 | Skill 粒度、技能关系、错误模式及诊断价值 | 具备相关数学教学经验的人员 |

Demo 阶段允许使用经过基础数学及结构校验的暂定数据进行开发和功能测试。

正式教学使用前，应完成相应的数学及教学专业审核。

### 真实学生数据的使用边界

真实学生数据主要用于：

- 验证预设 Error Pattern 是否在真实学习过程中出现；
- 发现当前未覆盖的错误模式；
- 验证 Skill 粒度是否具有实际诊断价值；
- 验证 Task Feature 是否能够区分学生表现；
- 校准技能映射和诊断机制。

AI 可以构造正确作答、错误作答及模拟学习记录，用于系统功能测试。

但 AI 构造数据不能证明：

- 某种错误在真实学生中普遍存在；
- 某项技能划分具有教育有效性；
- 系统能够准确判断真实学生的长期能力状态；
- 某种教学方法能够有效改善学生表现。

## 5.4 数据质量验证

知识底座初始化前，应完成以下验证。

### 结构验证

| 验证项     | 要求                                          |
| ---------- | --------------------------------------------- |
| 字段完整性 | 符合第二章数据结构定义                        |
| ID 唯一性  | 同类对象不存在重复 ID                         |
| Topic 层级 | 父级 Topic 引用有效，不存在循环关系           |
| Skill 关系 | 前置及组成技能引用有效，不存在循环依赖        |
| 对象引用   | Task Feature、Error Pattern 引用的 Skill 存在 |
| 版本及来源 | 数据版本、来源及审核状态可以追溯              |

### 数学及粒度验证

| 验证项     | 要求                                          |
| ---------- | --------------------------------------------- |
| 数学定义   | Topic、Skill 和 Task Feature 具有明确数学含义 |
| Skill 粒度 | 不因具体题目或数字变化重复创建技能            |
| 跨题复用   | 不同题目的相同数学操作能够映射到同一 Skill    |
| 任务特征   | 能够区分同一 Skill 下有教学价值的不同条件     |
| 错误模式   | 同类错误能够映射到统一 Error Pattern          |
| 解法多样性 | 不同合法解法能够被正确识别                    |
| 未知内容   | 无法映射的内容能够保留，不强制匹配            |

### 验证样例

例如：

| 题目或学生操作   | 预期映射                             |
| ---------------- | ------------------------------------ |
| `3(x-2) → 3x-6`  | 正确去括号、正系数、括号内包含负数项 |
| `5(x+4) → 5x+4`  | 正确去括号、正系数、漏乘错误         |
| `-(x-3) → -x-3`  | 正确去括号、单独负号、符号处理错误   |
| `3x=12 → x=12-3` | 系数化为1、误用加减法                |
| `8x=24 → x=24-8` | 系数化为1、误用加减法                |

以上样例用于检查技能及错误模式的跨题复用能力。

用于建设知识底座的样例与用于验证新题映射能力的测试题应尽可能分开。

### 建设及交付流程

```text
确定知识底座覆盖范围
        ↓
收集原始教学资料
        ↓
人工与 AI 辅助生成结构化数据
        ↓
数据结构及数学正确性校验
        ↓
代表性题目及独立测试题验证
        ↓
按当前发布阶段完成相应人工审核
        ↓
生成版本化初始化数据
        ↓
交付研发初始化
```

## 5.5 数据扩展与版本管理

### 候选对象管理

系统运行时可能发现：

- 未覆盖的 Topic；
- 未覆盖的 Skill；
- 新的 Task Feature；
- 新的 Error Pattern；
- 需要调整的技能粒度或关系。

处理流程：

```text
发现未覆盖内容
        ↓
保留原始内容及来源
        ↓
生成候选对象或修改建议
        ↓
检查已有对象是否可以复用
        ↓
人工审核
        ↓
新增 / 修改 / 合并 / 拒绝
```

候选对象不得自动进入正式知识底座，也不直接参与正式技能状态聚合。

V1 支持候选记录及人工审核后的数据导入，不要求开发独立的知识底座审核管理平台。

### 版本管理

正式知识底座对象使用稳定 ID，并支持版本管理。

| 状态       | 含义                       |
| ---------- | -------------------------- |
| draft      | 待审核                     |
| active     | 当前版本可使用             |
| deprecated | 已废弃，不再用于新数据映射 |

对象使用状态与教学专业审核状态应分开记录。

Demo 数据的 `active` 仅表示允许当前系统使用，不代表已经完成教师专业审核或真实学生数据验证。

当发生新增、合并、拆分或废弃时，应：

- 保留历史版本；
- 记录对象迁移关系；
- 保留原始题目及学生行为证据；
- 避免历史 Question Model 和 Event 引用失效；
- 必要时重新映射历史数据。

不得通过直接修改原始学生证据的方式适配新版本知识底座。

---

# 6. V1 数据覆盖范围

本章定义当前 Demo 实际交付的知识底座数据范围，作为研发初始化及功能验收依据。

具体数据以配套文件 `TutorLoop_demo_math_kb_seed_v1.json` 为准。

## 6.1 教学内容覆盖范围

### 核心教学范围

人教版七年级上册第五章 5.2 解一元一次方程。

Demo 优先验证：

- 合并同类项；
- 移项；
- 去括号；
- 系数化为 1；
- 综合解一元一次方程。

### 前置内容

包含与当前求解技能相关的基础内容：

- 有理数运算；
- 代数式；
- 整式的加减；
- 方程的概念；
- 方程的解；
- 等式的性质。

### 扩展及预留范围

- 去分母：已纳入初始化数据，用于扩展功能验证，不作为 Demo 核心教学内容。
- 一元一次方程的实际应用：仅预留 Topic 分类，复杂应用题及建模技能暂不纳入本次诊断能力范围。
- 其他章节：暂不要求建立完整的技能及错误模式数据。

## 6.2 Topic 清单

当前版本包含 10 个 Topic。

| Topic ID                            | 名称                   | 父级 Topic                   |
| ----------------------------------- | ---------------------- | ---------------------------- |
| algebra                             | 代数                   | 无                           |
| rational_numbers                    | 有理数                 | algebra                      |
| rational_number_operations          | 有理数运算             | rational_numbers             |
| algebraic_expressions               | 代数式                 | algebra                      |
| algebraic_expression_operations     | 代数式运算             | algebraic_expressions        |
| equation                            | 方程                   | algebra                      |
| linear_equation_one_variable        | 一元一次方程           | equation                     |
| linear_equation_concepts_properties | 方程的概念与性质       | linear_equation_one_variable |
| solving_linear_equation             | 解一元一次方程         | linear_equation_one_variable |
| linear_equation_applications        | 一元一次方程的实际应用 | linear_equation_one_variable |

Topic 存在不代表该 Topic 下的全部技能及题型均已覆盖。

## 6.3 Skill 清单

当前版本包含 10 个 Skill，其中 9 个基础技能、1 个综合技能。

| Skill ID                           | 名称               | 层级      |
| ---------------------------------- | ------------------ | --------- |
| understand_equation                | 理解方程概念       | atomic    |
| verify_equation_solution           | 验证方程的解       | atomic    |
| apply_equation_properties          | 理解并应用等式性质 | atomic    |
| perform_rational_number_operations | 基础有理数运算     | atomic    |
| combine_like_terms                 | 合并同类项         | atomic    |
| transpose_terms                    | 移项               | atomic    |
| expand_parentheses                 | 正确去括号         | atomic    |
| normalize_variable_coefficient     | 系数化为 1         | atomic    |
| clear_denominators                 | 去分母             | atomic    |
| solve_linear_equation              | 解一元一次方程     | composite |

当前粒度约定：

- 暂不将正系数、负系数去括号拆分为独立 Skill。
- 暂不单独建立应用分配律 Skill，避免与去括号重复。
- 基础有理数运算暂不进一步拆分为多个运算技能。
- 后续根据真实学生表现及教学需求调整。

## 6.4 Skill Relation 清单

### Prerequisite Skill（前置技能）

当前版本包含 11 条前置技能关系。

下表方向为：当前 Skill → 其前置 Skill。

| 当前 Skill         | Prerequisite Skill                 |
| ------------------ | ---------------------------------- |
| 验证方程的解       | 理解方程概念、基础有理数运算       |
| 理解并应用等式性质 | 理解方程概念                       |
| 合并同类项         | 基础有理数运算                     |
| 移项               | 理解并应用等式性质                 |
| 正确去括号         | 基础有理数运算                     |
| 系数化为 1         | 理解并应用等式性质、基础有理数运算 |
| 去分母             | 理解并应用等式性质、基础有理数运算 |
| 解一元一次方程     | 理解方程概念                       |

未列出的 Skill 暂不设置前置技能关系。

### Component Skill（组成技能）

当前版本包含 5 条组成技能关系。

| Composite Skill | Component Skill |
| --------------- | --------------- |
| 解一元一次方程  | 移项            |
| 解一元一次方程  | 合并同类项      |
| 解一元一次方程  | 正确去括号      |
| 解一元一次方程  | 系数化为 1      |
| 解一元一次方程  | 去分母          |

具体 ID 引用以初始化 JSON 为准。

## 6.5 Task Feature 清单

当前版本包含 7 个 Task Feature。

| Feature ID                     | 名称                         | 代表性样例  |
| ------------------------------ | ---------------------------- | ----------- |
| positive_outer_coefficient     | 括号外为正系数               | `3(x+2)`    |
| unary_minus_before_parentheses | 括号前为单独负号             | `-(x-3)`    |
| negative_outer_coefficient     | 括号外为负系数且绝对值不为 1 | `-2(x+3)`   |
| negative_inner_term            | 括号内包含负数项             | `3(x-2)`    |
| negative_variable_coefficient  | 未知数系数为负数             | `-2x=8`     |
| variables_on_both_sides        | 方程两侧均含未知数           | `3x+2=5x-1` |
| fractional_coefficient         | 含分数系数                   | `x/2=3`     |

Task Feature 的具体识别条件及关联 Skill 以初始化 JSON 中的定义为准。

## 6.6 Error Pattern 清单

当前版本包含 7 个 Error Pattern。

| Error Pattern ID                                 | 名称                     | 代表性错误                    |
| ------------------------------------------------ | ------------------------ | ----------------------------- |
| transpose_without_sign_change                    | 移项后未变号             | `x+3=7 → x=7+3`               |
| normalize_coefficient_using_addition_subtraction | 系数化为1时误用加减法    | `3x=12 → x=12-3`              |
| like_terms_coefficient_calculation_error         | 合并同类项时系数计算错误 | `3x+5x → 7x`                  |
| unlike_terms_combined                            | 不同类项错误合并         | `2x+3 → 5x`                   |
| distribution_term_omitted                        | 去括号时漏乘某一项       | `3(x-2) → 3x-2`               |
| distribution_sign_error                          | 去括号时符号处理错误     | `-(x-3) → -x-3`               |
| clear_denominators_term_omitted                  | 去分母时漏乘某一项       | `(x+1)/2-2=x/3 → 3(x+1)-2=2x` |

当前错误模式来自代表性教学资料及 AI 补充构造，尚未通过真实学生数据验证其实际出现频率。

测试时应验证上述错误形式能否被正确匹配，不要求所有未覆盖错误均能匹配到已有 Pattern。

## 6.7 初始化数据交付物

### 文件

```text
TutorLoop_demo_math_kb_seed_v1.json
```

### 数据版本

| 项目                   | 内容                  |
| ---------------------- | --------------------- |
| Seed Version           | 1.0.0                 |
| PRD Version            | 1.2                   |
| Knowledge Base Version | 1                     |
| Review Status          | provisional_demo_seed |

### 数据统计

| 数据对象                    | 数量 |
| --------------------------- | ---: |
| Topic                       |   10 |
| Skill                       |   10 |
| Prerequisite Skill Relation |   11 |
| Component Skill Relation    |    5 |
| Task Feature                |    7 |
| Error Pattern               |    7 |

### 交付状态

当前初始化数据已根据以下资料完成初步整理：

- 人教版七年级上册数学教材；
- 国家中小学智慧教育平台 5.2 四个课时教学设计；
- Demo 教学题目及典型错误案例。

已完成结构化数据整理，具备当前 Demo 的初始化条件。

尚待完成：

- 教师专业审核；
- 独立测试题的系统映射验证；
- 真实学生数据验证。

上述待验证内容不阻断 Demo 开发，但不能据此宣称知识底座已具备成熟的教育诊断能力。

### 研发使用要求

- 根据初始化 JSON 建立并导入知识底座数据；
- 保持对象 ID 及引用关系一致；
- 使用本章覆盖范围进行功能测试；
- 不根据教材目录自行扩展正式 Skill 或 Error Pattern；
- 不要求预置所有 Question Model。

Teaching Context、Question Model、Teaching Progress 和 Student Skill State 均由后续业务流程生成，不属于本次知识底座初始化数据。

---

# 7. 验收标准

本章定义系统功能验收要求。

验收使用第六章的数据覆盖范围及对应初始化 JSON，不要求当前版本支持全部 K12 数学内容。

功能验收与真实教学效果验证分开进行。

## 7.1 数学知识底座

| 验收项         | 预期结果                                                    |
| -------------- | ----------------------------------------------------------- |
| 初始化数据导入 | 能够完整导入第六章定义的数据                                |
| 核心对象管理   | 支持 Topic、Skill、Task Feature、Error Pattern 的存储及维护 |
| 对象引用       | 所有 ID 及引用关系有效                                      |
| 技能关系       | 支持 Prerequisite 和 Component 两种关系查询                 |
| 跨题复用       | 不同题目中的相同数学操作能够映射到同一 Skill                |
| 任务特征       | 不同数学任务条件能够通过 Task Feature 区分                  |
| 错误模式       | 相同错误形式能够映射到统一 Error Pattern                    |
| 候选管理       | 未覆盖内容可以记录，不自动进入正式知识底座                  |
| 版本管理       | 对象更新后仍可追溯历史引用                                  |

## 7.2 教学内容适配模块

| 验收项           | 预期结果                                  |
| ---------------- | ----------------------------------------- |
| 教材解析         | 支持目录级、章节结构级及当前课时深度解析  |
| 课程映射         | 不同教学资料能够映射到统一 Topic 和 Skill |
| 教学目标         | 能够提取教学目标及主要、辅助技能          |
| 目标来源         | 能够区分老师确认和系统推断的目标          |
| Teaching Context | 能够生成并保存结构化教学上下文            |
| 教学安排适配     | 支持老师自行组合不同教学内容              |
| 教学进度边界     | 不将计划教学内容直接认定为实际已教内容    |
| 来源追溯         | 解析及映射结果可以追溯原始资料            |

## 7.3 题目建模与数学验证模块

| 验收项   | 预期结果                              |
| -------- | ------------------------------------- |
| 新题建模 | 支持此前未录入题目的动态建模          |
| 模型复用 | 已有有效 Question Model 可以复用      |
| 多种解法 | 支持不同合法解法及解题顺序            |
| 技能映射 | 能够将具体解题步骤映射到已有 Skill    |
| 任务特征 | 能够识别步骤级 Task Feature           |
| 数学验证 | 能够调用 SymPy 等工具验证方程及表达式 |
| 错误验证 | 能够识别测试样例中的错误数学变形      |
| 异常处理 | 无法映射或验证时保留不确定性          |
| 下游支持 | 能够为课堂及作业诊断提供统一数学依据  |

### 代表性测试场景

| 场景             | 测试输入                     | 预期结果                                 |
| ---------------- | ---------------------------- | ---------------------------------------- |
| 新题动态建模     | `3(x-2)+5=2x+7`              | 生成合法解法，求得 x=8，并映射相关 Skill |
| 不同解法         | `2(x+3)=10`                  | 支持先去括号或先同除以2                  |
| 同一技能不同情境 | `3(x+2)`、`-2(x+3)`          | 映射至同一 Skill，识别不同 Task Feature  |
| 同类错误跨题匹配 | `3(x-2)→3x-2`、`5(x+4)→5x+4` | 映射至同一漏乘错误模式                   |
| 参考答案错误     | `3x=12`，参考答案为 x=9      | 识别数学验证冲突                         |
| 未覆盖题目       | 超出当前技能范围的数学题     | 保留原始题目及未映射结果                 |

测试时使用独立的新题和模拟学生作答，避免仅验证初始化数据中的已有样例。

## 7.4 端到端样例验证

验证以下链路：

```text
输入老师的教学资料
        ↓
生成 Teaching Context
        ↓
输入此前未见过的数学题目
        ↓
生成 Question Model
        ↓
验证解法及数学表达式
        ↓
映射 Topic / Skill / Task Feature
        ↓
支持下游识别学生实际错误
        ↓
输出可供下游使用的结构化数学信息
```

验证过程中应记录：

- 成功及失败案例；
- 无法映射的数学内容；
- 技能粒度不合理的情况；
- 错误模式重复或无法区分的情况；
- 数学工具无法验证的情况。

上述结果用于后续知识底座调整及迭代。

本 PRD 的验收目标是验证知识底座及两个业务功能模块能够为下游教学闭环提供有效的结构化数学信息，而非验证完整教学闭环的教育效果。
