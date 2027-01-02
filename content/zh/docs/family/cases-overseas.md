---
date: 2027-01-01
linktitle: "海外案例"
title: "国际主流的开源家谱软件案例和功能解析"
weight: 10
cascade:
type: docs
no_list: true
---


# 参考资料

列举国际主流Family Tree开源和商业方案，主要包括：

- [Gramps](https://gramps-project.org/) / [Gramps Web](https://www.grampsweb.org/)
- [Family Tree Builder](https://www.familytreebuilder.com/)
- [MyHeritage Family Tree](https://www.myheritage.com/family-tree)
- [Ancestry.com](https://www.ancestry.com/)
- [Findmypast](https://www.findmypast.com/)
- [FamilySearch](https://www.familysearch.org/)（教会背景，全球最大的家谱组织）
- [WikiTree](https://www.wikitree.com/)（免费协作式全球公共家谱树）
- [Geneanet](https://en.geneanet.org/)（欧洲大陆最大的家谱社区）
- [webtrees](https://webtrees.net/)（开源自托管在线家谱系统）
- [Ancestris](https://www.ancestris.org/)（开源桌面家谱软件）
- [RootsMagic](https://www.rootsmagic.com/) / [Family Tree Maker](https://www.mackiev.com/ftm/)（主流商业桌面软件，简要提及）

> 调研时间：2027 年 1 月，历经两轮联网核实（含 Gramps Web 官方功能页全文、MyHeritage 与 FamilySearch 官方应用说明）。事实均附来源；未联网核实的内容单独标注「模型知识，未联网验证」。中国本土平台案例见姊妹篇《[家谱案例（中国）](cases-China.md)》。

对以上案例进行逐个分析，提炼各案例的功能特征；再结合家谱数据和原设计图样，归纳数字化家谱的功能（见文末「数字化家谱功能列举」）。


# 核心案例逐个分析

## Gramps / Gramps Web（开源桌面 + 自托管在线）

Gramps 是最有代表性的开源家谱软件，用 Python / GTK 编写，覆盖 Linux、Windows、macOS（[Debian 手册页](https://manpages.debian.org/testing/gramps/gramps.1.en.html)）。Gramps Web 是其官方在线协作版，与桌面版共用数据模型，可自托管（[官方功能页](https://www.grampsweb.org/features/)，以下功能特征以该页为准）。

**功能特征：**

- **对象化数据模型**：人员、家庭、事件、地点、来源、引用、媒体、笔记各自独立建模，人物可出现在多个家庭对象中，适合多分支复杂谱系；与桌面版通过 Sync 插件双向同步。
- **六种交互树图 + 图表内建树**：祖先树、后代树、沙漏图、关系图、扇形图、寿命时间轴；切换编辑模式后，人物卡片上的 + 按钮即可添加父母/子女/配偶，不离开图表完成建树。
- **时间轴与地图**：可缩放时间轴按人/地点过滤事件；交互地图基于 OpenStreetMap，支持事件连线追溯个人一生轨迹与事件热力图；历史地图接入 OpenHistoricalMap，用时间滑块观看先人居住地随年代演变。
- **集成 AI 助手**：用自然语言提问，AI 通过工具直接查询数据库、计算亲属关系，长问题转为后台任务（需管理员配置模型服务商）；另有 OCR 文字识别（提取媒体库扫描件文本）与数据验证（自动发现不合理日期）。
- **DNA 与照片**：DNA 匹配导入、交互染色体浏览器、Y-DNA 单倍群推断（分析全在自有服务器完成）；照片人脸自动检测，两次点击完成先人标注。
- **协作治理**：记录级隐私（精确到单条姓名/事件/DNA 匹配）+ 用户权限 + OIDC 登录；完整修订历史可按事务撤销；内置任务看板与家谱博客。
- **报告与互操作**：PDF 可打印报告（含书报告）；GEDCOM / Gramps XML 导入导出，导入可 dry run 预览，支持完整备份恢复；50 余种语言界面（含中文）、多历法日期。

## Family Tree Builder（MyHeritage 桌面端，免费）

MyHeritage 的免费桌面家谱软件，主打 Windows 平台；Mac 版已停止更新（[AncestorIQ 评测，2026-11，单源](https://ancestoriq.com/blog/family-tree-builder-review/)）。

**功能特征：**

- **Smart Matching™ 智能匹配**：将本地树与 MyHeritage 网站上的其他家谱自动比对，发现匹配人物时可互相借力、结识远亲（[GenWiki 词条](https://wiki.genealogy.net/Family_Tree_Builder)）。
- **Tree Consistency Checker 一致性检查**：自动扫描全树找出逻辑错误——如人出生晚于父母去世、结婚早于出生等（[Dillman 家族协会评测，2026-07](https://dillmanfamilyassociation.org/2026/07/10/myheritage-family-tree-builder-a-free-desktop-tool-with-a-global-reach/)）。
- **与网站双向同步**：本地编辑后同步到 MyHeritage 在线家族页面（[官方用户手册 8.0](https://d.mhcache.com/FP/FamilyTreeBuilder/UserGuide80.pdf)）。
- **限制**：免费但匹配深度、记录量受网站订阅封顶（[AncestorIQ 评测](https://ancestoriq.com/blog/family-tree-builder-review/)）。

## MyHeritage Family Tree（在线商业平台）

MyHeritage 的在线家谱服务，与桌面版共用数据（[Family Tree 杂志导览，2026-03](https://www.family-tree.co.uk/how-to-guides/how-to-use-myheritage-take-the-guided-tour)）。

**功能特征：**

- **多视图在线树**：Family（家系）、Pedigree（世系）、Fan（扇形）、List（列表）四种视图，免费账户即可切换（同上）。
- **祖先地图与迁徙视图**：免费功能，在树状视图上叠加祖先生活地点，呈现世代迁徙路线（同上）。
- **Record Matching / Record Detective™**：用历史记录自动匹配树上人物，发现新证据（[VGS 速查表](https://www.vgs.org/wp-content/uploads/2025/10/MyHeritage_Cheat_Sheet_digital.pdf)）。
- **Instant Discoveries / Photo Discoveries**：整支人物与照片的自动发现——系统从他人树中找到与你相关的整段谱系和先人照片，一键并入（[Genealogy Gems 官方资料](https://lisalouisecooke.com/wp-content/uploads/2020/08/photo_discoveries.pdf)）。
- **照片 AI 矩阵**：Deep Nostalgia™（老照片动态化）、LiveMemory™（照片转视频片段）、修复与上色；独立应用 Reimagine 提供多页扫描、增强与分享（[Google Play 应用说明](https://play.google.com/store/apps/details/MyHeritage_Family_Tree_DNA)、[Reimagine 发布资料](https://clientfiles11.cdn.web.test.q4inc.com/175719177/files/doc_news/MyHeritage-Launches-Reimagine-An-Innovative-Photo-App-for-Scanning-Improving-and-Sharing-Family-Photos-2023.pdf)）。
- **经营模式**：免费建树 + 订阅解锁深度记录，移动应用覆盖 iOS / Android。

## Ancestry.com（在线商业平台，市场领导者）

历史最久、规模最大的家谱付费平台，许多图书馆和档案馆可免费使用其记录库（[Who Do You Think You Are? Magazine，2026-03](https://www.whodoyouthinkyouaremagazine.com/getting-started/choosing-the-best-genealogy-subscription-website)）。

**功能特征：**

- **海量历史记录库**：人口普查、兵役、移民、教区记录等，全球最大的在线家史档案集合之一。
- **叶提示（hints）机制**：树上出现绿叶提示可能匹配的历史记录，确认即挂到人物档案，「边建树边查档」模式的标杆。
- **AncestryDNA 集成**：DNA 匹配与 ThruLines 遗传谱系分析，可确认或修正纸面谱系（[Genea-Musings，2026-11](https://www.geneamusings.com/2026/11/ask-ai-top-20-genealogy-websites-for.html?m=1)）。
- **AI 研究助手**：2026 年初测试版 "Research Ideas"，分析已知信息并建议下一步研究方向（[PRIMO.ai 词条，2026-12](https://primo.ai/wiki/Genealogy)）。
- **经营模式**：订阅制；记录库面向图书馆免费，个人树免费。

## Findmypast（在线商业平台，英爱家史专长）

英国/爱尔兰家史领域最强的平台，拥有最大的英爱家谱记录库和在线报纸档案（[官网](https://findmypast.com)）。

**功能特征：**

- **免费建树**：注册免费账户即可创建家谱树（[官方树构建页](https://www.findmypast.com/page/family-tree-builder)）。
- **Tree-to-Tree Hinting 与树搜索**：与其他用户的树交叉提示，默认共享已故祖先信息以促成匹配（[官方帮助中心，2026-12](https://www.findmypast.co.uk/help/articles/4411068120337-7-findmypast-features-including-family-tree-workspaces-and-more)）。
- **Workspaces 工作区**：为家族史研究组织线索和任务（同上）。
- **报纸档案**：海量英国地方与全国老报纸数字化档案，出生/婚丧启事、人物报道是传记研究富矿（[官方报纸页](https://www.findmypast.co.uk/discover/newspapers-directories-and-social-history/directories-and-almanacs/periodical-source-index)）。
- **免费记录**：英格兰、威尔士、爱尔兰的民事出生婚姻记录设免费专区（[官方免费页](https://www.findmypast.com/page/free-ancestry-records)）。


## FamilySearch（非营利，教会背景，全球最大）

**FamilySearch 隶属于耶稣基督后期圣徒教会（The Church of Jesus Christ of Latter-day Saints），由教会开发和运营，是全球规模最大的家谱组织**——自 1894 年起与 100 多个国家或地区的档案馆、图书馆和教会合作开展记录数字化，全部服务免费（[教会新闻室](https://mormonnewsroom.ca/article/familysearch)；[官方 About 页](https://www.familysearch.org/en/home/about/)）。

**功能特征：**

- **全球共享公共树**：每位逝者只有一份公开档案，全人类共建一棵树，系统可能已存有你的家族信息（[官方世界树页](https://www.familysearch.org/en/family-tree/)）。
- **引导式自动建树**：从父母、祖父母录起，系统自动在全球树中搜寻祖先并接续；在世者资料保密（[官方引导页](https://www.familysearch.org/zh-Hant/tree/guided/)）。
- **纪录提示（record hints）**：用纪录提示扩充树的枝条（[官方移动应用页](https://www.familysearch.org/en/help/helpcenter/article/how-do-i-download-familysearch-mobile-apps)）。
- **双移动应用**：家谱树 App（加人、编辑、分享、查亲属关系）与 Memories App（收集照片、故事、音频，保存家族记忆）（[Memories App](https://apps.apple.com/us/app/familysearch-memories/id885970971)）。
- **免费记录与中文支持**：免费检索数十亿条记录、照片与历史文件；提供繁体中文界面（[中文关于页](https://www.familysearch.org/zh-Hant/about/)）。

## WikiTree（免费，协作式全球公共树）

免费的单棵全球协作家谱树——「既不是你的树也不是我的树，而是全人类的树」（[Help:Collaborative Family Tree](https://www.wikitree.com/wiki/Help:Collaborative_Family_Tree)）；基于深度定制的 MediaWiki（[Help:FAQ](https://www.wikitree.com/wiki/Help:FAQ)）。

**功能特征：**

- **单人物单档案（single profile）**：每人全世界只允许一个档案，重复档案必须合并（[Help:Merging](https://www.wikitree.com/wiki/Help:Merging)）。
- **三级会员制**：从普通家庭成员到积极参与建树的正式会员分层（[Help:Membership](https://www.wikitree.com/wiki/Help:Membership)）。
- **隐私分级 + 信任名单**：敏感档案可设 Unlisted，仅信任名单可见，不进搜索结果（[Help:Privacy](https://www.wikitree.com/wiki/Help:Privacy)）。
- **DNA 连接**：DNA 检测结果挂到树上确认亲缘、协作寻找遗传表亲（[FamilyTreeDNA 博客，2025-07](https://blog.familytreedna.com/wikitree-dna-features/)）。

## Geneanet（欧洲大陆最大社区，免费增值）

欧洲大陆最大的家谱互助共享社区，会员上传数据累计近 70 亿条（[官方 About 页，2026-12](https://en.geneanet.org/help/about-geneanet)）。

**功能特征：**

- **社区互助模式**：核心是会员间的互助与共享，区别于平台单向供给记录库。
- **在线建树 + GEDCOM 导入**：免费在线建树并自动排版打印（[官方建树页](https://gw.geneanet.org/?b=mosso)）。
- **高级检索**：姓名变体检索、排除检索等精细选项（[官方帮助](https://en.geneanet.org/help/search-engine-features-and-options-2)）。
- **公司归属**：2021 年被 Ancestry 收购（模型知识，未联网验证），仍保持独立品牌与免费增值模式。

## webtrees（开源，自托管在线系统）

PHP 开发的在线协作家谱系统，可安装在自己的服务器或虚拟主机上（[官网](https://webtrees.net/)；[GitHub](https://github.com/fisharebest/webtrees)）。

**功能特征：**

- **自托管 + GEDCOM 原生**：以标准 GEDCOM 文件为数据底座，导入导出与其他软件互通，数据完全自主。
- **协作与访问控制**：全球亲属共同录入编辑，站长精确控制每位用户的可见范围与操作权限（[官方功能页](https://webtrees.net/features/)）。
- **隐私分级**：按用户级别控制数据可见性、编辑权与变更审批（同上）。
- **模块与主题生态**：第三方模块与主题扩展（[官方模块目录](https://webtrees.net/download/modules)）。

## Ancestris（开源桌面，跨平台）

GNU GPL 协议的免费桌面家谱软件，志愿者团队维护，Windows / macOS / Linux 全平台终身免费（[官网](https://www.ancestris.org/index.html)）。

**功能特征：**

- **GEDCOM 原生存储**：整棵树以 GEDCOM 文件保存在用户自己电脑上，软件只是编辑器，数据永不被绑定（[European Purpose 评测，2026-12](https://europeanpurpose.com/alternative-to/ancestry)）。
- **Graph 关系图视图**：所有个体在关系图中只出现一次，按血缘关系互联呈现（[官方文档](https://docs.ancestris.org/books/user-guide/page/graph)）。

## RootsMagic / Family Tree Maker（商业桌面双雄，简要提及）

RootsMagic（约 $39.95）是综合最佳桌面程序，与 Ancestry 和 FamilySearch 有真实的双向集成；Family Tree Maker 是唯一与 Ancestry 真正双向同步的桌面工具（[Rankite 对比评测，2026-10](https://rankite.com/blog/best-software-for-family-tree)）。Mac 原生生态中 Reunion 自 1984 年持续开发至今（[新西兰家谱计算组，2026-12](https://gencom.org.nz/mac-ipad-iphone/)）。


# 案例横向对比

## 对比总表

| 案例 | 阵营 | 类型与背景 | 数据自主 | 树的模式 | 匹配/提示 | 费用 |
|---|---|---|---|---|---|---|
| Gramps / Gramps Web | 开源自主 | 开源桌面 + 自托管在线，GPL 社区 | 完全自主 | 私有为主 | AI 助手 + 外部搜索跳转 | 免费 |
| webtrees | 开源自主 | 开源自托管在线，GPL 社区 | 完全自主 | 私有为主 | 插件级 | 免费 |
| Ancestris | 开源自主 | 开源桌面，GPL 社区 | 完全自主 | 私有 | 弱 | 免费 |
| Family Tree Builder | 商业订阅 | 免费桌面，MyHeritage 出品 | 本地+云同步 | 私有 | Smart Matching | 免费（受订阅封顶） |
| MyHeritage | 商业订阅 | 在线订阅，商业品牌 | 云端为主 | 私有 | Record Matching + Instant Discoveries | 免费+订阅 |
| Ancestry | 商业订阅 | 在线订阅，市场领导者 | 云端为主 | 私有 | 叶提示 + AI 研究建议 | 订阅（图书馆免） |
| Findmypast | 商业订阅 | 在线订阅，英爱档案合作 | 云端为主 | 私有 | Tree-to-Tree | 免费+订阅 |
| FamilySearch | 共享公共树 | 非营利免费，教会运营、全球最大 | 云端共享 | 全球共享单树 | 纪录提示 | 完全免费 |
| WikiTree | 共享公共树 | 免费公共树，志愿者社区 | 云端共享 | 全球共享单树 | DNA 连接 | 完全免费 |
| Geneanet | 共享公共树 | 社区免费增值，欧陆最大社区 | 云端共享 | 私有+社区共享 | 社区互助检索 | 免费+Premium |

## 三大阵营

1. **开源自主派**（Gramps、webtrees、Ancestris）：数据在自己手里，可自托管建在线协作站，无订阅绑架；Gramps Web 已内置 AI 助手、OCR、DNA 分析，功能密度不输商业平台，但记录库要自己接。
2. **商业订阅派**（Ancestry、MyHeritage、Findmypast）：以海量记录库 + 智能提示驱动研究效率，MyHeritage 另以照片 AI 见长；数据在云端、按月付费。
3. **共享公共树派**（FamilySearch、WikiTree）：一棵全球共享树 + 免费，靠治理机制（单档案合并、信任名单）防止混乱，适合与远亲接力协作。


# 数字化家谱功能列举

以下功能均能在上述海外案例中找到实际对应，每项标注主要出处，作为功能选型依据；中国案例支撑的功能特征见《[家谱案例（中国）](cases-China.md)》，中外案例均未覆盖的项目独有功能见《[家谱考古](family-book.md)》，三文分工收录、不重复。

## 多视图家庭树 Family Tree

**案例出处**：MyHeritage 四视图（家系/世系/扇形/列表）；Gramps Web 六种交互树图（祖先树、后代树、沙漏图、关系图、扇形图、寿命时间轴）且图表内可直接建树；Ancestris Graph 视图中每个体仅出现一次。要点：多视图并存 + 视图内编辑，是当代家谱软件的标配交互。

## 智能匹配与研究提示 Smart Matching & Hints

**案例出处**：Smart Matching（Family Tree Builder / MyHeritage）、Record Matching / Record Detective、Instant Discoveries（整支人物与照片自动发现）、Ancestry 叶提示、Findmypast Tree-to-Tree、FamilySearch 纪录提示、WikiTree DNA 亲缘连接。要点：匹配对象分三类——跨树人物、历史记录、照片，提示—确认—归档的交互闭环。

## 单档案与合并机制 Single Profile & Merging

**案例出处**：WikiTree 单人物单档案 + 受控合并流程；FamilySearch 每位逝者一份公开档案；Gramps Web 批量编辑中的重复对象合并。要点：共享树必须回答「同一人被重复录入怎么办」，合并须留痕可回溯。

## 数据一致性检查与验证 Consistency Checker

**案例出处**：Family Tree Builder 的 Tree Consistency Checker（生卒倒置、婚早于生等逻辑错误扫描）；Gramps Web 数据验证（自动发现不合理日期与其他数据问题）。要点：全树自动体检 + 待核清单，是纸质老谱数字化的刚需。

## 迁徙地图与历史地图 Migration & Historical Maps

**案例出处**：MyHeritage 迁徙视图（树上叠加祖先生活地）；Gramps Web 交互地图（事件连线追溯个人轨迹、事件热力图）与 OpenHistoricalMap 历史地图时间滑块。要点：从「标注地点」进化到「连线成路、随年代播放」。

## 可视化统计与时间轴 Data Visualization & Timeline

**案例出处**：Gramps Web 可缩放时间轴（按人/地点/祖先后代过滤）、热力图、可打印统计报告。要点：分布地图、世代曲线、年龄/性别/职业结构等统计视图用于揭示家族兴衰趋势。

## AI 研究助手与文字识别 AI Assistant & OCR

**案例出处**：Gramps Web 集成 AI 助手（自然语言提问、工具化查询数据库、计算亲属关系、后台任务）与 OCR 文字识别（扫描件文本提取）；Ancestry 测试版 Research Ideas（建议下一步研究方向）；MyHeritage 照片 AI（Deep Nostalgia、LiveMemory、Reimagine 扫描增强）。要点：AI 已进入三条线——研究问答、文献识别、影像修复，其中前两条直接服务于家谱数据的结构化。

## 协作任务管理 Collaboration Workspaces

**案例出处**：Gramps Web 内置任务管理（列表/看板视图、状态/优先级/标签，任务以来源对象存储、可与桌面端同步编辑）；Findmypast Workspaces（组织研究线索与任务）。要点：把「考证某先祖生卒」「补录某卷」「补齐某支联系方式」变成可分派、可跟踪的任务流。

## DNA 与遗传谱系 DNA Integration

**案例出处**：AncestryDNA 与 ThruLines、MyHeritage DNA、WikiTree DNA 亲缘连接、Gramps Web 染色体浏览器与 Y-DNA 单倍群推断（本地分析）。要点：用于验证纸面谱系、寻找失联分支，属平台标配或准标配；接入须当事人授权。


# 来源清单

1. [Gramps Web 官方功能页（功能特征主要依据）](https://www.grampsweb.org/features/)；[26.12.1 版本公告（2026-12-20）](https://www.grampsweb.org/blog/2026/12/20/gramps-web-26-12-1/)
2. [Debian gramps 手册页](https://manpages.debian.org/testing/gramps/gramps.1.en.html)；[AncestorIQ：Gramps 评测（2026-09）](https://ancestoriq.com/blog/gramps-review/)
3. [AncestorIQ：Family Tree Builder 评测（2026-11）](https://ancestoriq.com/blog/family-tree-builder-review/)（Mac 版停更为单源）；[GenWiki 词条](https://wiki.genealogy.net/Family_Tree_Builder)；[官方用户手册 8.0](https://d.mhcache.com/FP/FamilyTreeBuilder/UserGuide80.pdf)；[Dillman 家族协会评测（2026-07）](https://dillmanfamilyassociation.org/2026/07/10/myheritage-family-tree-builder-a-free-desktop-tool-with-a-global-reach/)
4. [Family Tree 杂志：MyHeritage 导览（2026-03）](https://www.family-tree.co.uk/how-to-guides/how-to-use-myheritage-take-the-guided-tour)；[VGS MyHeritage 速查表](https://www.vgs.org/wp-content/uploads/2025/10/MyHeritage_Cheat_Sheet_digital.pdf)；[Genealogy Gems：Photo Discoveries](https://lisalouisecooke.com/wp-content/uploads/2020/08/photo_discoveries.pdf)；[MyHeritage 应用说明（Google Play）](https://play.google.com/store/apps/details/MyHeritage_Family_Tree_DNA)；[Reimagine 发布资料](https://clientfiles11.cdn.web.test.q4inc.com/175719177/files/doc_news/MyHeritage-Launches-Reimagine-An-Innovative-Photo-App-for-Scanning-Improving-and-Sharing-Family-Photos-2023.pdf)
5. [Who Do You Think You Are? Magazine：主流家史网站对比（2026-03）](https://www.whodoyouthinkyouaremagazine.com/getting-started/choosing-the-best-genealogy-subscription-website)；[PRIMO.ai：Genealogy 词条（2026-12）](https://primo.ai/wiki/Genealogy)；[Genea-Musings（2026-11）](https://www.geneamusings.com/2026/11/ask-ai-top-20-genealogy-websites-for.html?m=1)
6. [Findmypast 官网](https://findmypast.com)及[功能帮助中心](https://www.findmypast.co.uk/help/articles/4411068120337-7-findmypast-features-including-family-tree-workspaces-and-more)、[免费树构建页](https://www.findmypast.com/page/family-tree-builder)、[免费记录页](https://www.findmypast.com/page/free-ancestry-records)、[报纸档案页](https://www.findmypast.co.uk/discover/newspapers-directories-and-social-history/directories-and-almanacs/periodical-source-index)
7. [FamilySearch 官方 About 页](https://www.familysearch.org/en/home/about/)；[教会新闻室：全球最大家谱组织](https://mormonnewsroom.ca/article/familysearch)；[世界树页](https://www.familysearch.org/en/family-tree/)；[引导式建树页](https://www.familysearch.org/zh-Hant/tree/guided/)；[移动应用下载说明](https://www.familysearch.org/en/help/helpcenter/article/how-do-i-download-familysearch-mobile-apps)；[Memories App](https://apps.apple.com/us/app/familysearch-memories/id885970971)；[中文关于页](https://www.familysearch.org/zh-Hant/about/)
8. [WikiTree：协作树理念](https://www.wikitree.com/wiki/Help:Collaborative_Family_Tree)、[合并机制](https://www.wikitree.com/wiki/Help:Merging)、[隐私分级](https://www.wikitree.com/wiki/Help:Privacy)、[会员分级](https://www.wikitree.com/wiki/Help:Membership)、[FAQ](https://www.wikitree.com/wiki/Help:FAQ)；[FamilyTreeDNA 博客：WikiTree DNA 功能](https://blog.familytreedna.com/wikitree-dna-features/)
9. [Geneanet 官方 About 页](https://en.geneanet.org/help/about-geneanet)、[在线建树页](https://gw.geneanet.org/?b=mosso)、[检索功能帮助](https://en.geneanet.org/help/search-engine-features-and-options-2)
10. [webtrees 官网](https://webtrees.net/)；[官方功能页](https://webtrees.net/features/)；[GitHub 仓库](https://github.com/fisharebest/webtrees)；[模块目录](https://webtrees.net/download/modules)
11. [Ancestris 官网](https://www.ancestris.org/index.html)；[Graph 视图官方文档](https://docs.ancestris.org/books/user-guide/page/graph)；[European Purpose 评测（2026-12）](https://europeanpurpose.com/alternative-to/ancestry)
12. [Rankite：2026 最佳家谱软件对比（2026-10）](https://rankite.com/blog/best-software-for-family-tree)；[新西兰家谱计算组：Mac 家谱软件（2026-12）](https://gencom.org.nz/mac-ipad-iphone/)
