# ACdesign

模拟电路设计学习过程中的公开文档仓库：操作笔记、学习规划与实验环境记录。

## 内容导航

| 内容 | 入口 |
| --- | --- |
| 五管 OTA 设计、DC/AC 与 PVT 仿真 | [五管 OTA 项目](5T-OTA/README.md) |
| Git 与 GitHub 使用指南（命令、分支、撤销与网页操作） | [Git 与 GitHub 使用指南](<Git 与 GitHub 使用指南.md>) |
| Virtuoso 学习记录（本地独立仓库，暂未公开） | 见下方「仓库关系」 |
| 手写规划图 · 学习思路导图 | [assets/plan-mindmap.jpg](assets/plan-mindmap.jpg) |
| 手写规划图 · 第 1/2 周与持续实践 | [assets/plan-week1-week2-main.jpg](assets/plan-week1-week2-main.jpg) |
| 环境截图 · VMware 中的 CentOS 7 应用菜单 | [assets/env-vmware-applications.png](assets/env-vmware-applications.png) |
| 环境截图 · CentOS 7 系统设置界面 | [assets/env-vmware-settings.png](assets/env-vmware-settings.png) |

两张手写规划图是 Virtuoso 仓库 `docs/learning-plan.md` 的整理依据；两张环境截图对应 `docs/environment.md` 中的 VMware 虚拟环境。

## 仓库关系

本目录下有两个**互相独立的 Git 仓库**：

| 位置 | 远程地址 | 说明 |
| --- | --- | --- |
| `ACdesign/`（本仓库） | 本仓库 | 通用文档与素材 |
| `ACdesign/Virtuoso/` | 无（远程已移除） | Virtuoso 学习记录，本地独立提交 |

`Virtuoso/` 已写入 `.gitignore`，`git add .` 不会把它记成一个嵌套仓库条目。要更新学习记录，进入 `Virtuoso/` 单独提交即可；该仓库的 GitHub 远程已移除，本地提交历史完整保留，需要公开时新建仓库再 `git remote add origin <新地址>` 推送。

## 存储边界

- 只收录本人整理的笔记、规划图、截图和允许公开的素材。
- 第三方材料（他人编写的安装文档、视频字幕全文）、课程工程、PDK、模型与完整仿真数据不进入本仓库，另行保存在仓库之外。
- 本仓库为公开仓库，提交前用 `git diff --cached` 检查即将公开的内容。

## 更新流程

```powershell
git status --short --branch
git add -- 文件名
git diff --cached
git commit -m "说明这次改了什么"
git push
```
# ACdesign

模拟电路设计学习过程中的公开文档仓库：操作笔记、学习规划与实验环境记录。

## 内容导航

| 内容 | 入口 |
| --- | --- |
| Git 与 GitHub 使用指南（命令、分支、撤销与网页操作） | [Git 与 GitHub 使用指南](<Git 与 GitHub 使用指南.md>) |
| Virtuoso 学习记录（本地独立仓库，暂未公开） | 见下方「仓库关系」 |
| 手写规划图 · 学习思路导图 | [assets/plan-mindmap.jpg](assets/plan-mindmap.jpg) |
| 手写规划图 · 第 1/2 周与持续实践 | [assets/plan-week1-week2-main.jpg](assets/plan-week1-week2-main.jpg) |
| 环境截图 · VMware 中的 CentOS 7 应用菜单 | [assets/env-vmware-applications.png](assets/env-vmware-applications.png) |
| 环境截图 · CentOS 7 系统设置界面 | [assets/env-vmware-settings.png](assets/env-vmware-settings.png) |

两张手写规划图是 Virtuoso 仓库 `docs/learning-plan.md` 的整理依据；两张环境截图对应 `docs/environment.md` 中的 VMware 虚拟环境。

## 仓库关系

本目录下有两个**互相独立的 Git 仓库**：

| 位置 | 远程地址 | 说明 |
| --- | --- | --- |
| `ACdesign/`（本仓库） | 本仓库 | 通用文档与素材 |
| `ACdesign/Virtuoso/` | 无（远程已移除） | Virtuoso 学习记录，本地独立提交 |

`Virtuoso/` 已写入 `.gitignore`，`git add .` 不会把它记成一个嵌套仓库条目。要更新学习记录，进入 `Virtuoso/` 单独提交即可；该仓库的 GitHub 远程已移除，本地提交历史完整保留，需要公开时新建仓库再 `git remote add origin <新地址>` 推送。

## 存储边界

- 只收录本人整理的笔记、规划图、截图和允许公开的素材。
- 第三方材料（他人编写的安装文档、视频字幕全文）、课程工程、PDK、模型与完整仿真数据不进入本仓库，另行保存在仓库之外。
- 本仓库为公开仓库，提交前用 `git diff --cached` 检查即将公开的内容。

## 更新流程

```powershell
git status --short --branch
git add -- 文件名
git diff --cached
git commit -m "说明这次改了什么"
git push
```
