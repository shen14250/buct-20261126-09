# 方法段压缩到 300 词 Skill（methods-compressor-300w）

把一份约 700 词的实验方法压缩到 300 词以内，保留全部关键参数（浓度、温度、时长、仪器、统计方法），只删除冗余修饰，不删步骤与条件。

## 解决的四个难点

| 难点 | 机制 |
|-|-|
| 保得住 | 关键参数清单化核对，浓度/温度/时长/仪器/统计方法一个不丢 |
| 压得下 | 只删修饰、重复与衔接冗余，压缩到 300 词以内 |
| 改得对 | 数值、单位、精度、限定词原样保留，不做任何改动 |
| 说得住 | 删除内容有清单、字数有据可查，压缩后仍可复现 |

## 目录

```
SKILL.md                              Skill 本体（规则、工作流、异常处理）
templates/methods-compress-schema.json 字段字典、参数核对表与删除清单模板
README.md                             本文档
```

## 使用流程

1. 读 /input/case.json（case_id + output_contract + 约 700 词方法段）与 /input/task.md。
2. 提取全部关键参数清单（数值、单位、位置）。
3. 删除修饰、重复与衔接冗余，合并同类步骤。
4. 重写为紧凑句，参数原样保留。
5. 逐项核对参数与字数，压缩到 300 词以内。
6. 写 /app/output/result.json，按自检清单核对。

## 输出约定

result.json 必含 case_id、status、output_contract 全部字段、methods_compressed、key_parameters、word_count（original/compressed）、removed、sources、uncertainty、change_log。

## 限制

- 只删冗余，不删步骤、参数、单位、精度或统计方法。
- 数值、单位、精度与限定词原样保留，不改动。
- 正式案例与白板由平台提供，本仓库不预置任何正式案例答案。
