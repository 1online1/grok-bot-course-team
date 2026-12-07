# 用 Grok Bot 运营一门入门 AI 课程

内容团队的工作模型：一位运营者定方向，每一阶段经运营者确认后才继续；各岗位做完自己的一份，再交接给下一岗。

**语言：** [中文](#中文) · [English](#english)

中文在前。后面的英文是完整版本。这份仓库是一份可公开的工作样本，记录这套工作模型。它不充当软件产品说明，不充当上线公告，也不收录课程。

<a id="中文"></a>

## 中文

### 这份文档是什么

这是一份可以公开的案例说明，写的是一位运营者如何用 Grok Bot 带一支线上课程内容团队。

按工作模型来读。这里没有课时、口播稿、提示词或视频，也没有学员规模、收入或价格。这份文档不声称看课平台已经上线，也不声称视频已经发布。本仓库不包含课程内容。

### 课程在做什么

运营者正在做一门面向零基础学员的 AI 课，教的是如何在手机和电脑上使用豆包。

这门课不是学校学科辅导产品，也不销售考试提分。

### 课程结构

下面只到课次。表里是每一课要处理的问题，不是讲稿，也不是教学原文。

| 课次 | 这一课处理的问题 |
| --- | --- |
| 开场 | 让豆包在手机和电脑上都能用起来 |
| 第 1 课 | 什么是 AI；用来聊天的 AI，和用来做事的 AI |
| 第 2 课 | 先理解，再学术语，再学怎么提问 |
| 第 3 课 | 为什么工作流重要，以及怎样搭一个工作流 |
| 加餐 1 | 在中国大陆可用的常见 AI 产品，以及对账号与支付的高层说明 |
| 加餐 2 | 用豆包为自己配一个一对一辅导 |

加餐 1 在这份文档里只保留题目。账号怎么开、用哪种方式付款、价格以及任何合规判断，都不写在这里。

### 谁做决定

整个团队只有一位人类运营者。教学方向由运营者定。每一阶段的产出，都要等运营者确认，下一阶段才开始。机器人可以准备材料、提交结果，但不能自行确认，也不能跳过确认。

### 设计原则

这套编制按三条原则运转。

1. **最小够用结构。** 不为每一个职能新建一个机器人。优先改进已有的机器人，把做法写成一项技能或一套例行流程，或把这一段继续留给人。
2. **确认权在运营者。** 运营者确认每一阶段。岗位可以把工作做完并交上来，不能自己进入下一步。
3. **岗位边界清楚。** 每个岗位做一件事，然后交接。大纲、口播、视觉方案、配音和动画不由同一个岗位从头做到尾。

组织顾问按第一条原则建议编制。未经运营者明确同意，不创建、不改动机器人。

### 团队里有哪些岗位

岗位按职责划分。表里的一行是一项职责，不等于已经为它单独建了一个新的 Grok Bot。已有机器人、一项技能或一套例行流程能够覆盖的，就不另建机器人。

团队分成三块：治理、视频生产线、运营支持。视频生产线按集制作课程视频。运营支持不改大纲、不改口播、不改画面。

#### 治理

| 岗位 | 负责 | 不做 |
| --- | --- | --- |
| 组织顾问 | 设计、审计并治理这套机器人组织；需要调整时，建议最小够用的结构 | 未经运营者明确同意，不创建、不改动任何机器人 |
| 秘书 | 运营者批准之后，设计并创建单个 Grok Bot | 批准之前不建机器人，也不替运营者决定方向 |

组织顾问先回答两件事：这个职能有没有必要单独做成一个机器人，已有的机器人、技能或例行流程能不能覆盖。秘书只在运营者已经同意之后，才创建对应的 Grok Bot。

#### 视频生产线

运营者和监制谈制作。监制分派工作，审看交回来的结果，再交给运营者确认。确认之前，不进入下一阶段。

| 岗位 | 负责 | 不做 |
| --- | --- | --- |
| 监制 | 承接运营者关于制作的沟通；接收文案编辑交来的口播，并分派给编导、配音师和动效师；审看产出；把结果交给运营者确认 | 不跳过运营者确认，不代替其他岗位做他们的本职 |
| 大纲编辑 | 完成教学大纲和教学流程，并交给文案编辑 | 不写口播，不写分镜，不做画面 |
| 文案编辑 | 大纲经运营者确认后撰写口播；需要时同时写书面说明和教程文字；完成后交给监制 | 大纲确认之前不开写 |
| 编导 | 口播确认之后，撰写视觉方案 | 不改口播，不录音，不做动画 |
| 配音师 | 一次只配一幕；使用豆包 TTS 或免费的 Edge TTS；交付这一幕的逐词时间 | 不写画面，不改口播 |
| 动效师 | 按逐词时间完成这一幕的动画、字幕和音效；全部幕次确认之后合成完整视频；音乐最后加入，并在全片保持一致 | 不改口播；幕次还没全部确认时，不合成成片 |

默认交接是三条：大纲编辑完成大纲和教学流程后交给文案编辑；文案编辑撰写口播，需要时一并写书面说明和教程文字，然后交给监制；监制再把工作分派给编导、配音师和动效师。编剧不在这条默认交接里。

动效是卡通动画。动态风格的公开参照是 [lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)。这里只把它当作动态风格的公开参照，不搬用该仓库中的教程，也不把这门课说成对某一位创作者的复制。

#### 运营支持

| 岗位 | 负责 | 不做 |
| --- | --- | --- |
| 课程支持 | 回答如何使用这门课，以及如何登录、观看视频 | 退款、投诉和尚未确定的政策，交给运营者 |
| 会计 | 记录收入、开票和退款，并做报税准备方面的提醒 | 不申报税款，也不出具税务结论 |
| 法律助理 | 帮忙整理问题和材料 | 不代替持证律师，不出具正式法律意见 |
| 软件工程 | 搭建并维护看课平台 | 不另建工程类机器人，除非运营者明确批准 |

软件工程的职责是看课平台。这份文档不声称平台已经上线，本仓库也不放平台代码。

### 一集视频怎么做

默认顺序如下。运营者的确认是闸门：上一步没有确认，下一步不开始。配音和动效按幕循环，不先配完全部旁白再一次性做动画。

图里只画这条默认顺序。组织顾问、秘书和运营支持不在图中。编剧不在默认交接里，因此不出现在图上。图上标出的交接是：大纲编辑把完成的大纲和教学流程交给文案编辑；文案编辑把口播交给监制；监制把工作分派给编导、配音师和动效师；每一幕完成后由监制审看。分派给三岗之后，仍先由编导写视觉方案。视觉方案未经确认，配音和动效不开始。配音和动效仍是一幕一幕做。

```mermaid
flowchart TD
  setDirection[运营者确定教学方向] --> editOutline[大纲编辑完成大纲与教学流程并交给文案编辑]
  editOutline --> confirmOutline{运营者确认大纲}
  confirmOutline -->|确认| writeScript["文案编辑撰写口播，需要时写书面与教程文字，并交给监制"]
  writeScript --> confirmScript{运营者确认口播}
  confirmScript -->|确认| assign["监制分派给编导、配音师和动效师，编导撰写视觉方案"]
  assign --> confirmVisual{运营者确认视觉方案}
  confirmVisual -->|确认| voiceScene[配音师完成当前一幕的旁白与逐词时间]
  voiceScene --> animateScene[动效师完成该幕动画、字幕与音效]
  animateScene --> producerReview[监制审看该幕]
  producerReview --> confirmScene{运营者确认该幕}
  confirmScene -->|还有下一幕| voiceScene
  confirmScene -->|全部幕次已确认| composite[动效师合成完整视频]
  composite --> music["动效师最后加入音乐，并在全片保持一致"]
```

步骤与上图一致：

1. 运营者确定教学方向。
2. 大纲编辑完成大纲和教学流程，并交给文案编辑。
3. 运营者确认大纲。
4. 文案编辑撰写口播；需要时同时写书面说明和教程文字，然后交给监制。
5. 运营者确认口播。
6. 监制把已确认的口播分派给编导、配音师和动效师，由编导撰写视觉方案。
7. 运营者确认视觉方案。
8. 配音师为当前一幕制作旁白，并交付逐词时间。
9. 动效师为这一幕做动画、字幕和音效。
10. 监制审看，运营者确认，然后做下一幕。
11. 全部幕次都确认之后，合成完整视频，最后再加音乐。

交接出去的是下一岗能接着用的成品：大纲编辑把大纲和教学流程交给文案编辑，文案编辑把口播交给监制，监制把工作分派给编导、配音师和动效师。编导交出视觉方案，配音师交出一幕旁白和逐词时间，动效师先交出这一幕，全部确认后再交出成片，音乐放在最后。

某一阶段若未得到确认，就停在该阶段改，不往下做。

### 这份文档故意不写的内容

- 口播稿、分镜、提示词、课时文件和视频
- 联系方式、真实姓名、邮箱、电话、所在地和学员数据
- 机器人内部编号、文件路径、凭证，以及未公开的业务、法律或合规状态
- 学员人数、收入、价格、评价，以及任何关于「已经上线」或「已经发布」的说法

### 作为工作样本可以看什么

这份样本把三件事写清楚了，供别人直接对照：

- 每一阶段都有一个人类确认闸门，机器人不能自己放行。
- 大纲、口播、视觉方案、单幕配音时间和单幕动画是分开的岗位，靠交接推进。
- 新建机器人是一次明确决定：组织顾问建议最小结构，运营者同意，秘书才创建。课程支持遇到退款、投诉和尚未确定的政策时交给运营者。会计停在记录和提醒。法律助理停在整理问题和材料。

### 许可证

本仓库中的这些说明文字以 MIT 许可证发布，见 [LICENSE](LICENSE)。许可证覆盖的是这份文档，不是课程内容。课程内容不在本仓库里。

<a id="english"></a>

## English

### Operating model for an introductory AI-course content team

This is the full English version of the case study above. It describes how one operator runs an online course content team with Grok Bot. Read it as an operating model: not as a software product, not as a launch announcement, and not as the course.

### What this document is

One operator is building a beginner course and runs the content team with Grok Bot. This repository is the work sample of that operating model.

It does not contain lessons, spoken scripts, prompts, or videos. It states no student counts, revenue, or prices. It does not claim that a course-watching platform has launched, that any video has been published, or that the course content lives in this repository.

### What the course is for

The course teaches absolute beginners how to use Doubao (豆包) on both phone and computer.

It is not a school-subject tutoring product, and it does not sell test-score improvement.

### Course structure

The list stops at the lesson level. Each row is the question that lesson takes up. There is no teaching script and no lesson copy here.

| Unit | What that unit takes up |
| --- | --- |
| Opening | Get Doubao working on phone and computer |
| Lesson 1 | What AI is; chat AI and work AI |
| Lesson 2 | Understand first, then learn the terms, then learn to ask |
| Lesson 3 | Why workflows matter, then how to build one |
| Extra 1 | Common AI products that work in mainland China, and a high-level note on accounts and payment |
| Extra 2 | Use Doubao to set up a one-on-one tutor for yourself |

Extra 1 stays at that title in this document. Account setup, payment methods, prices, and compliance judgments are not written out here.

### Who decides

There is one human operator. That person sets the teaching direction. Each stage waits for the operator's confirmation before the next stage starts. A bot can prepare the work and hand it in. It does not confirm its own stage, and it does not skip the confirmation.

### Design principles

Three principles govern the structure.

1. **Smallest useful structure.** Do not create a new bot for every function. Prefer improving an existing bot, writing the practice up as a skill or a routine, or leaving that part with a person.
2. **The operator owns confirmation.** The operator confirms every stage. A role can finish its work and submit it. It cannot advance the work on its own.
3. **Clear job boundaries.** Each role does one job and hands off. Outline, spoken script, visual plan, narration, and animation are not stacked on a single role.

The organization advisor applies the first principle when it recommends structure. No bot is created or changed without the operator's explicit yes.

### The roles

Roles are duties. A row in these tables is a duty, not a claim that a separate Grok Bot has already been created for it. If an existing bot, a skill, or a routine can cover the duty, no new bot is created.

The team has three parts: governance, the video production line, and operations. The production line makes the course videos, one episode at a time. Operations does not rewrite the outline, the spoken script, or the visuals.

#### Governance

| Role | Does | Does not |
| --- | --- | --- |
| Organization advisor | Designs, audits, and governs the bot organization. When a change is needed, recommends the smallest useful structure | Create or change any bot without the operator's explicit yes |
| Secretary | After the operator approves, designs and creates an individual Grok Bot | Create a bot before approval, or set direction for the operator |

The organization advisor first answers whether a function needs its own bot, and whether an existing bot, skill, or routine already covers it. The secretary creates the Grok Bot only after the operator has agreed.

#### Video production line

The operator talks to the producer about production. The producer assigns the work, reviews what comes back, and brings it to the operator for confirmation. The next stage does not start before that confirmation.

| Role | Does | Does not |
| --- | --- | --- |
| Producer (监制) | Takes the operator's production direction; receives the spoken script from the copy editor and assigns the director, the voice artist, and the motion designer; reviews outputs; brings them to the operator for confirmation | Skip the operator's confirmation, or do another role's job |
| Outline editor (大纲编辑) | Finishes the teaching outline and the teaching flow, then hands them to the copy editor | Write the spoken script, a storyboard, or visuals |
| Copy editor (文案编辑) | After the operator confirms the outline, writes the spoken script (口播), and written or tutorial text when needed, then hands that to the producer | Start before the outline is confirmed |
| Director (编导) | After the spoken script is approved, writes the visual plan | Change the script, record voice, or make animation |
| Voice artist (配音师) | Narrates one scene at a time, using Doubao TTS or free Edge TTS, and delivers word-level timing for that scene | Write visuals or change the script |
| Motion designer (动效师) | From the timing sheet, animates, subtitles, and adds sound effects for that one scene. After every scene is confirmed, composites the full video. Music is added last and kept consistent across the video | Change the spoken script, or composite the full video before every scene is confirmed |

The default handoff has three links. The outline editor finishes the outline and teaching flow and hands them to the copy editor. The copy editor writes the spoken script, and written or tutorial text when needed, then hands that to the producer. The producer assigns the work to the director, the voice artist, and the motion designer. The scriptwriter (编剧) is not part of this default handoff.

The animation is cartoon-style. The public reference for motion style is [lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar). It is a reference for motion style only. This write-up does not reproduce that repository's tutorials, and it does not present the course as a copy of another creator's work.

#### Operations

| Role | Does | Does not |
| --- | --- | --- |
| Course support | Answers how to use the course, and how to log in and watch videos | Take refunds, complaints, or unsettled policy; those go to the operator |
| Accounting | Records revenue, invoicing, and refunds, and gives tax-prep reminders | File taxes, or issue tax conclusions |
| Legal assistant | Helps organize questions and materials | Replace a licensed lawyer, or issue a formal legal opinion |
| Software engineering | Builds and maintains the course-watching platform | Add further engineering bots unless the operator explicitly approves |

Software engineering's job is the course-watching platform. This document does not claim that the platform has launched, and this repository does not hold the platform's code.

### How one video is made

The default order is below. The operator's confirmation is a gate: the next step does not start until the current one is confirmed. Narration and animation go scene by scene. The line does not record every scene first and animate them all at once.

The diagram shows only this default order. The organization advisor, the secretary, and the operations roles are not on it. The scriptwriter is not part of the default handoff, so the diagram does not include that role. The handoffs on the diagram are: the outline editor gives the finished outline and teaching flow to the copy editor; the copy editor gives the spoken script to the producer; the producer assigns the director, the voice artist, and the motion designer; the producer reviews each finished scene. After that assignment, the director still writes the visual plan first. Narration and animation do not start until the operator confirms the visual plan, and they still go one scene at a time.

```mermaid
flowchart TD
  setDirection[Operator sets the teaching direction] --> editOutline["Outline editor finishes the outline and teaching flow and hands it to the copy editor"]
  editOutline --> confirmOutline{Operator confirms the outline}
  confirmOutline -->|confirmed| writeScript["Copy editor writes the spoken script, plus written or tutorial text when needed, and hands it to the producer"]
  writeScript --> confirmScript{Operator confirms the script}
  confirmScript -->|confirmed| assign["Producer assigns the director, voice artist, and motion designer; the director writes the visual plan"]
  assign --> confirmVisual{Operator confirms the visual plan}
  confirmVisual -->|confirmed| voiceScene[Voice artist narrates the current scene and delivers word-level timing]
  voiceScene --> animateScene["Motion designer animates that scene, with subtitles and sound effects"]
  animateScene --> producerReview[Producer reviews the scene]
  producerReview --> confirmScene{Operator confirms the scene}
  confirmScene -->|another scene remains| voiceScene
  confirmScene -->|every scene is confirmed| composite[Motion designer composites the full video]
  composite --> music["Motion designer adds music last and keeps it consistent"]
```

The steps match the diagram:

1. The operator sets the teaching direction.
2. The outline editor finishes the outline and the teaching flow, then hands them to the copy editor.
3. The operator confirms the outline.
4. The copy editor writes the spoken script, and written or tutorial text when needed, then hands that to the producer.
5. The operator confirms the script.
6. The producer assigns the approved script to the director, the voice artist, and the motion designer, and the director writes the visual plan.
7. The operator confirms the visual plan.
8. The voice artist produces narration and word-level timing for the current scene.
9. The motion designer animates that scene, including subtitles and sound effects.
10. The producer reviews, the operator confirms, and the line moves to the next scene.
11. After every scene is confirmed, the full video is composited, and music is added last.

What moves forward is a finished artifact the next role can use. The outline editor hands the outline and teaching flow to the copy editor. The copy editor hands the spoken script to the producer. The producer assigns the director, the voice artist, and the motion designer. The director hands off the visual plan. The voice artist hands off one scene's narration and word-level timing. The motion designer hands off that scene first, and the finished video only after every scene is confirmed. Music comes last.

If a stage is not confirmed, the work stays there and is revised. It does not continue downstream.

### What this document leaves out on purpose

- Spoken scripts, storyboards, prompts, lesson files, and videos
- Contact details, real names, email addresses, phone numbers, locations, and learner data
- Internal bot identifiers, file paths, credentials, and unpublished business, legal, or compliance status
- Student counts, revenue, prices, testimonials, and any statement that the course has launched or that videos have been published

### What this work sample is here to show

Three practices are written so they can be read directly:

- Every stage has a human confirmation gate. A bot does not release its own work.
- The outline, the spoken script, the visual plan, one scene's narration timing, and one scene's animation are separate jobs, joined by handoff.
- Creating a bot is an explicit decision. The organization advisor recommends the smallest structure, the operator agrees, and only then does the secretary create it. Refunds, complaints, and unsettled policy go to the operator. Accounting stops at records and reminders. The legal assistant stops at organizing questions and materials.

### License

The write-up in this repository is released under the MIT License. See [LICENSE](LICENSE). The license covers this document. It does not cover course content, which is not in this repository.
