---
name: methods-compressor-300w
description: "Compress an experimental methods section to at most 300 words while keeping every key parameter: concentrations, temperatures, durations, instruments and statistical methods. Delete only redundant wording and preserve all numeric values, units and precision verbatim."
---

# 方法段压缩到 300 词 Skill

把一份约 700 词的实验方法压缩到 300 词以内，保留全部关键参数（浓度、温度、时长、仪器、统计方法），只删除冗余修饰。本 Skill 只规定规则与方法，写作由模型完成。

## 四个硬性目标

1. 保得住：浓度、温度、时长、仪器、统计方法等关键参数一个不丢，数值与单位原样保留。
2. 压得下：压缩到 300 词以内，删除修饰、重复与连接性冗余，不删步骤与实验条件。
3. 改得对：参数数值、单位、精度不做任何改动，不把「约/大约/左右」等限定词吞掉。
4. 说得住：压缩后仍可复现，删除内容有清单、字数有据可查。

## 执行步骤

### 第 1 步 读输入与材料

读 /input/case.json（取 case_id、任务要求、output_contract、材料或材料路径）与 /input/task.md。定位约 700 词的方法段原文，可能位于 case.json 的 input、methods、method、draft、description、material 等字段，或指向某个材料文件路径。以实际文本内容为准，统计原文词数。找不到方法段原文则 status=failed。

### 第 2 步 提取关键参数清单（保得住）

从原文列出全部关键参数并记录数值、单位与出现位置，作为「不可丢」清单：

- 浓度（如摩尔浓度、百分比、稀释比）。
- 温度（反应、孵育、储存温度）。
- 时长（反应、孵育、离心、测量时长）。
- 仪器（名称、厂商、型号、关键测量条件）。
- 统计方法（检验名称、显著性水平、软件、多重比较）。

### 第 3 步 删除冗余（压得下）

删除形容词与程度修饰、套话、重复交代、非必要衔接词，合并同类步骤；不删除任何步骤、参数、单位、精度或统计方法，不合并会造成歧义的步骤。判断标准：删掉后仍能照做实验且参数不变。

### 第 4 步 重写为紧凑句（改得对）

用被动语态与一致术语重写，保留参数原值、单位与精度，保留「约/大约/左右」等限定词，删节处保持逻辑连贯。不新增原文没有的信息。

### 第 5 步 数字与单位核对（改得对）

压缩前后逐项比对关键参数，确认数值、单位、精度一致，无遗漏、无改动。发现不一致则回退重写该句。

### 第 6 步 计字数并达标（压得下）

对压缩稿统计词数，要求 300 词以内（含数字与编号；中文按词或按字统计需与任务要求一致，若要求按英文单词计则按空格分词计数）。超限继续删修饰与冗余；缺关键参数则回退重写。

### 第 7 步 输出结构化结果

status 由校验结果决定，不由乐观决定：关键参数全保留且压缩词数 300 词以内时为 success；关键参数有缺失或超限未达标时为 partial；找不到方法段原文时为 failed。

写 /app/output/result.json，必须是合法 JSON，必含：

- case_id、status（success/partial/failed）、output_contract 中每个字段。
- methods_compressed：压缩后的方法段正文（可编辑）。
- key_parameters：保留参数核对表（parameter、value、unit、retained）。
- word_count：原始词数与压缩词数（original、compressed）。
- removed：删除内容说明（item、reason）。
- verification：实际执行的检查逐条记录（check、status：pass/fail、note）。
- sources（实际材料路径）、uncertainty、change_log。

## 自检清单

核对并逐条写入 result.json 的 verification：浓度、温度、时长、仪器、统计方法是否全保留且数值/单位/精度一致；字数是否 300 词以内；是否只删冗余没删步骤与条件；压缩稿是否仍可复现；删除清单与字数是否有据；result.json 是否合法 JSON 且含 output_contract 全字段与 case_id；status 是否与校验结果一致。

## 异常处理

原文不足 300 词：如实保留并说明无需压缩，word_count 记录原词数。数值在原文矛盾：以主文为准并在 uncertainty 说明。关键参数与修饰难拆：保留参数、只删修饰。多语言材料：保持术语一致，计数方式与任务要求一致。超长且无法再删：优先保参数，删背景与解释句，最终仍校验字数。

## 资源

templates/methods-compress-schema.json（字段字典、参数核对表与删除清单模板）、README.md。核心写作按本文规则完成。
