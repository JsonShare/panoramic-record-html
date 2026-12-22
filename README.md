# 智能全景病历 · panoramic-record-html

把一份病例资料，变成一个可以直接打开、可以打印的**单文件 HTML 病历页**。

一个 Skill 目录，兼容 Claude Code / Claude Desktop、WorkBuddy，以及任何支持 `SKILL.md` 规范的 agent。生成物零外部依赖、零构建步骤，双击即开，也可以直接归档、内网分发或打印。

`MIT` · `Python 3.9+（仅标准库）` · `单文件输出` · `亮/暗双主题` · `响应式`

在线主页：[jsonshare.github.io/panoramic-record-html](https://jsonshare.github.io/panoramic-record-html/)

## 截图

健康概览的抬头：姓名、性别年龄、状态标签、主诊断、分期与治疗线、一句话现状。

![患者抬头与主诊断](docs/screenshots/01-hero.png)

病灶示意图：男女两套人体图，橙点标在器官锚点上，名称直接贴在图上；右侧是三张风险卡（关注 / 重点 / 观察）。

![病灶示意图与风险卡](docs/screenshots/02-lesion-cards.png)

全病程时间轴：按诊疗 / 影像 / 检验 / 用药 / 病理筛选，日期分组、节点连线、关联文书。

![全病程时间轴](docs/screenshots/03-timeline.png)

指标趋势：每项指标独立成图，淡绿色带是参考区间，超出区间的点自动着色。

![指标趋势](docs/screenshots/04-trend.png)

暗色主题同源，一套令牌两套取值。

![暗色主题](docs/screenshots/05-trend-dark.png)

窄屏：抬头、筛选与病灶名称气泡都保留，不隐藏关键信息。

![窄屏](docs/screenshots/06-mobile.png)

## 三个视图

| 视图 | 内容 |
|---|---|
| 健康概览 | 患者抬头、状态标签、主诊断与分期、病灶示意图（可打点）、三张风险卡、指标卡、综合解读、当前用药与联合用药提醒 |
| 全病程时间轴 | 事件按日期倒序，节点连线，按类型筛选（诊疗 / 影像 / 检验 / 用药 / 病理），每条带关联文书与异常标记 |
| 指标趋势 | 每项指标一张折线图，参考区间以淡绿色带表达，超出区间自动用琥珀 / 红着色，支持导出 CSV |

## 快速开始

### 1. 安装

| 环境 | 放到哪里 |
|---|---|
| Claude Code / Claude Desktop（Skills） | `~/.claude/skills/panoramic-record-html/` |
| WorkBuddy 及同类 agent | 其技能目录下的 `panoramic-record-html/`（以客户端设置为准） |
| 其他支持 `SKILL.md` 的 agent | 任意 skills 目录，保证 `SKILL.md` 在目录根部 |

`python3` 3.9+，只用标准库，不需要 `pip install`。

### 2. 使用

把病例资料交给 agent，说清要生成病历页即可：

> 把这些资料整理成一份全景病历页面，做成单个 HTML。

支持输入：出院记录、入院记录、病程记录、化验单、影像报告、病理报告、用药清单、病历摘要（文字或截图均可，取决于宿主的多模态能力）。

### 3. 自测

```bash
python3 tests/make_case.py                       # 生成一份脱敏用例页
python3 scripts/check_output.py tests/build/case-gastric.html --skip-demo
python3 tests/run_mutants.py                     # 30 个缺陷注入用例
```

## 技能如何工作

1. **先收事实，列成表**：患者与就诊、诊断与分期、关键指标（名称 / 数值 / 单位 / 参考区间 / 时间 / 来源）、事件、文书、用药。资料里没有的写「待确认」，不猜、不用演示值兜底。
2. **按槽位替换**：`references/content-map.md` 逐项列出模板里每一处该填什么，保留 class / id / `data-*`，只换文本与数据。
3. **打点与校验**：`place_pins.py` 用器官锚点写针点坐标与名称气泡；`check_output.py` 检查结构 id、外部依赖、字号越界、渐变/投影/动画、演示残留、时间轴与 Tab 计数、指标着色、坐标偏差、图下无文字等。
4. **交付**：单文件 HTML，无外链、无构建。

## 目录结构

```
panoramic-record-html/
├── SKILL.md                     # 技能入口：工作流、槽位口径、常见失败模式
├── README.md  README.en.md  CHANGELOG.md  LICENSE
├── docs/                        # GitHub Pages 站点根目录
│   ├── index.html               # 单页主页
│   ├── panoramic-record-template.html   # 完整示例预览（模板副本）
│   └── screenshots/             # README 与主页用截图（虚构示例）
├── assets/
│   ├── panoramic-record-template.html   # 单文件模板（含虚构示例病例）
│   └── organ-anchors.json               # 31 个器官在男女示意图上的锚点坐标
├── references/
│   ├── content-map.md           # 槽位表：每一处该填什么
│   ├── design-system.md         # 设计令牌与版式口径
│   └── checklist.md             # 交付前自查
├── scripts/
│   ├── place_pins.py            # 打点 + 名称气泡 + 计数
│   └── check_output.py          # 交付校验
├── evals/evals.json             # 触发与行为样例
└── tests/
    ├── make_case.py             # 脱敏用例页生成
    └── run_mutants.py           # 缺陷注入测试
```

## 脚本

```bash
# 看器官锚点（31 个器官，男女两套坐标）
python3 scripts/place_pins.py --list

# 按器官打点：自动写 data-organ、坐标、名称气泡，并更新「共 N 处」
python3 scripts/place_pins.py --file 病历.html --sex female \
  --pin 胃窦:胃窦腺癌 --pin liver:"肝右叶转移<br>42×31 mm"

# 交付校验（--allow 放行真实数据里撞上的演示指纹）
python3 scripts/check_output.py 病历.html

# 缺陷注入测试：验证校验器还抓得住问题
python3 tests/run_mutants.py
```

锚点库之外的部位写 `data-organ="custom"` 再自定坐标；校验器只查坐标范围。

## 设计系统

- **色彩**：黑白灰为主，单一品牌蓝（`#002FA7`）+ 橙（`#EA5B13`）功能色；参考区间用淡绿（`#E6F4EA` / 暗色 `#1A2B20`）。亮暗两套令牌同源，主题键 `panoramic-record-theme`。
- **字号**：13–20px 七档（meta 13 / body 14 / sub 15 / title 16 / data 17 / page 18 / hero 20），校验器会拦住越界值。
- **圆角**：只有两档——卡片 12px、控件 6px。
- **克制**：无渐变、无投影、无装饰动画、无 emoji。

## 校验与测试

`check_output.py` 覆盖可机械判定的部分：结构 id、外部依赖、字号区间、渐变/投影/动画指纹、演示残留（FAIL）与疑似演示日期（WARN）、时间轴与 Tab 计数、趋势序列成型、指标着色自洽、时间轴倒序、标题含姓名、空区块、坐标与锚点偏差（容差 0.8%）、名称气泡不越界、图下无任何文字、模板整句残留。

`run_mutants.py` 逐个注入 30 类缺陷，验证校验器仍能命中；当前 **30/30**。校验器不判断临床正确性，医学结论仍需人工核对。

## 兼容性

- 仅依赖 `SKILL.md` + 相对路径脚本，不调用任何宿主专有 API。
- frontmatter 只含通用字段：`name`、`description`、`license`、`metadata`（displayName / summary / version / requires）。
- 脚本用 `argparse` / `json` / `re` / `pathlib` / `tempfile`，无第三方依赖。
- 单文件模板内联了人体图与全部样式，离线可用。

## 二次开发

- **换配色**：改模板顶部 `:root` 与 `html[data-theme="dark"]` 里的令牌，两份都要给值，漏一份暗色下会露白底。
- **换人体图**：替换 `.bmap--male/.bmap--female × .bmap--light/.bmap--dark` 四张内联 PNG，保持宽高比；锚点坐标按百分比相对图片框。
- **加指标**：改脚本里的 `SERIES` 数组，`ref:[下限,上限]` 给参考区间，只有 1 个时间点的指标会自动降级、不进图。
- **加视图**：模板的视图是 `<section class="view">` + 导航 Tab，新增后要同步 `check_output.py` 的结构 id 与计数判据。

## 示例数据

模板内的患者、医院、科室、指标与文书全部是**虚构示例**（示例患者 A / 示例医院），不对应任何真实病例。使用时请替换为已脱敏的真实资料，并遵守所在机构的合规要求。

## 贡献

欢迎 issue 与 PR。改模板或脚本后请跑一遍 `tests/make_case.py` + `scripts/check_output.py` + `tests/run_mutants.py`，保持 0 FAIL、变异全过。

## 许可

MIT，见 [LICENSE](LICENSE)。

---

English: [README.en.md](README.en.md)