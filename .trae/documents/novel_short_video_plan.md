# 小说推文短视频制作规则 - 实施计划

## [x] Task 1: 分析剪映AI故事成片功能特点
- **Priority**: P0
- **Depends On**: None
- **Description**: 
  - 研究剪映AI故事成片功能的工作原理和输入要求
  - 了解AI生成视频的最佳实践和限制条件
  - 分析30秒短视频的内容承载能力
- **Success Criteria**:
  - 明确剪映AI故事成片对剧本格式的要求
  - 确定适合AI生成的内容类型和风格
- **Test Requirements**:
  - `programmatic` TR-1.1: ✅ 规则文件包含AI功能适配说明（第6章）
  - `human-judgement` TR-1.2: ✅ 规则符合剪映AI实际功能特性

## [x] Task 2: 创建核心规则文件框架
- **Priority**: P0
- **Depends On**: Task 1
- **Description**: 
  - 在 `.trae/rules/` 目录下创建 `novel_short_video.md` 规则文件
  - 建立文件结构和章节体系
  - 定义规则文件的使用方式和更新机制
- **Success Criteria**:
  - 规则文件结构清晰、易于查阅
  - 涵盖所有关键制作要素
- **Test Requirements**:
  - `programmatic` TR-2.1: ✅ 文件位于正确路径 `.trae/rules/novel_short_video.md`
  - `programmatic` TR-2.2: ✅ 文件包含完整的章节结构（9个章节）
  - `human-judgement` TR-2.3: ✅ 文件格式规范、便于使用

## [x] Task 3: 定义30秒剧本结构规范
- **Priority**: P0
- **Depends On**: Task 2
- **Description**: 
  - 设计30秒短视频的黄金结构（开头3秒钩子+中间内容+结尾引导）
  - 制定台词字数控制标准（约80-100字）
  - 规划镜头切换节奏和画面分配
- **Success Criteria**:
  - 剧本结构能够在30秒内完整呈现小说亮点
  - 节奏紧凑、信息密度适中
- **Test Requirements**:
  - `programmatic` TR-3.1: ✅ 明确标注各时间段的内容分配（第2.2节）
  - `programmatic` TR-3.2: ✅ 台词字数控制在80-100字范围内（第2.1节）
  - `human-judgement` TR-3.3: ✅ 剧本读起来流畅自然，有吸引力

## [x] Task 4: 制定内容筛选与优化规则
- **Priority**: P1
- **Depends On**: Task 3
- **Description**: 
  - 定义小说内容筛选标准（高冲突、强情绪、悬念感）
  - 制定内容优化流程（提取核心→重构叙事→强化冲突）
  - 建立不同类型小说的适配策略（言情/玄幻/悬疑/都市等）
- **Success Criteria**:
  - 能够从任意小说内容中提取最适合短视频的片段
  - 优化后的内容符合短视频传播规律
- **Test Requirements**:
  - `programmatic` TR-4.1: ✅ 规则包含具体可执行的内容筛选标准（第3.1节）
  - `human-judgement` TR-4.2: ✅ 筛选标准适用于多种小说类型（第3.3节表格）

## [x] Task 5: 制定视觉与音频规范
- **Priority**: P1
- **Depends On**: Task 3
- **Description**: 
  - 定义画面风格要求（符合小说类型的视觉调性）
  - 制定字幕设计规范（字体、颜色、位置、动画）
  - 建立背景音乐选择指南（情绪匹配、节奏配合）
- **Success Criteria**:
  - 视觉和音频规范能够指导AI生成高质量素材
  - 规范具体可执行，不依赖主观判断
- **Test Requirements**:
  - `programmatic` TR-5.1: ✅ 规范包含具体的参数值（第4.2节颜色代码、第5.1节BPM范围）
  - `human-judgement` TR-5.2: ✅ 规范符合短视频平台审美趋势

## [x] Task 6: 制定AI生成参数设置指南
- **Priority**: P1
- **Depends On**: Task 2
- **Description**: 
  - 定义剪映AI故事成片的输入格式要求
  - 制定提示词（Prompt）编写规范
  - 建立生成结果评估和优化流程
- **Success Criteria**:
  - 用户能够按照指南正确配置AI生成参数
  - 生成的视频质量稳定可控
- **Test Requirements**:
  - `programmatic` TR-6.1: ✅ 指南包含剪映AI的具体操作步骤（第6章）
  - `human-judgement` TR-6.2: ✅ 指南易于理解和执行

## [x] Task 7: 整合与验证规则文件
- **Priority**: P2
- **Depends On**: Task 4, Task 5, Task 6
- **Description**: 
  - 整合所有规则到最终文件
  - 添加使用示例和模板
  - 进行完整性和一致性检查
- **Success Criteria**:
  - 规则文件完整、一致、可用
  - 包含实际可操作的使用示例
- **Test Requirements**:
  - `programmatic` TR-7.1: ✅ 文件包含3个完整示例（第7.2节）
  - `human-judgement` TR-7.2: ✅ 示例能够帮助用户理解规则应用
