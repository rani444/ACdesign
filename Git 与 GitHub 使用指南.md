# Git 与 GitHub 使用指南

本指南根据《Git与Gitub.md》的视频字幕整理，示例使用 Windows PowerShell 和你的 Virtuoso 学习仓库。第一次操作可以先走完第 1 至 3 节，再按需查阅分支、撤销和 GitHub 网页操作。[原视频及章节](https://www.bilibili.com/video/BV1ySLc6QEcB/)

## 1. 先确认自己在哪个仓库

你的电脑上有两个独立的 Git 仓库。要更新已经发布的 Virtuoso 学习资料，请进入子目录。

| 本地目录 | 核实状态 | 适用操作 |
| --- | --- | --- |
| `D:\Usage\Projects\ACdesign` | 已初始化为 `main`，尚无提交或远程地址 | 管理父目录自己的文件 |
| `D:\Usage\Projects\ACdesign\Virtuoso` | 本地 `main` 跟踪 `origin/main` | 更新学习计划、实验报告和 ADR |

```powershell
Set-Location -LiteralPath 'D:\Usage\Projects\ACdesign\Virtuoso'
git rev-parse --show-toplevel
git status --short --branch
git remote -v
```

`--show-toplevel` 显示当前仓库根目录。`git remote -v` 应显示 `https://github.com/rani444/Virtuoso.git`。在父目录执行 `git add .` 可能把整个 `Virtuoso` 暂存为一个嵌套仓库条目。要提交 Virtuoso 里的文件，应进入 Virtuoso 后逐个选择文件。[Virtuoso 仓库首页](https://github.com/rani444/Virtuoso)

## 2. 理解一次修改经过哪里

**Git** 在本地管理文件版本。**GitHub** 托管远程仓库，提供网页浏览和协作。

```text
工作区（正在编辑的文件）
    │ git add
    ▼
暂存区（选入下次提交的内容）
    │ git commit
    ▼
本地仓库（已保存的历史快照）
    │ git push
    ▼
GitHub（远程仓库）
```

- **提交（commit）** 是一次快照，包含当时选入提交的改动和提交说明。短哈希例如 `4b59eb8`，可以用来查找该版本。
- **分支（branch）** 是指向某次提交的可移动引用。`main` 通常用作主分支。`HEAD` 通常指向当前分支，查看历史时也可以直接指向某个提交。
- **`origin`** 是远程地址的常用别名。**`origin/main`** 是本地记录的远程 `main` 位置，会随 `fetch` 等操作更新。**`main`** 是你的本地分支。
- **`fetch`** 更新本地的远程跟踪信息。**`pull`** 获取并整合远程改动，具体整合方式由选项或配置决定。`--ff-only` 只允许本地分支沿已有历史向前移动，遇到分叉就停下。[Git 的三个区域](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F) · [git pull](https://git-scm.com/docs/git-pull)

## 3. 实操：更新一份 Virtuoso 学习记录

以下示例适用于独自维护且允许直接推送的 `main` 分支。逐段运行，遇到报错先停下查看原因。

**① 更新本地版本。** 确认当前工作区没有待处理的修改，再执行下面的命令。如果你刚在 GitHub 网页改过文件，这一步会把远程提交带回本地。

```powershell
git status
git switch main
git pull --ff-only
```

**② 编辑并检查。** 例如打开 `docs/learning-plan.md`，记录一项已完成的学习任务。`git diff` 查看工作区与暂存区之间的差异，新建文件先用 `git status` 确认，暂存后再查看其内容。

```powershell
git status --short
git diff -- docs/learning-plan.md
git add -- docs/learning-plan.md
git diff --cached --name-status
git diff --cached
```

**③ 提交并推送。** `git commit` 会提交当前暂存区的全部内容。确认上一步的文件清单和改动后，再执行以下命令。

```powershell
git commit -m "更新 Virtuoso 学习计划"
git push origin main
git status --short --branch
git log -1 --oneline
```

打开 GitHub 仓库，确认 `main` 上出现新的提交和文件内容。如果 `commit` 报 `Author identity unknown`，先按第 4 节设置署名。如果 `push` 提示登录或权限问题，按第 8 节处理。

## 4. 第一次建立仓库时选哪条路

### GitHub 上已有仓库：克隆到一台新电脑或一个新目录

在存放项目的目录执行。克隆会下载版本历史、创建本地仓库，并设置 `origin`。你已有本地 Virtuoso 时，可以直接使用第 3 节更新。

```powershell
git clone https://github.com/rani444/Virtuoso.git Virtuoso-copy
Set-Location -LiteralPath 'Virtuoso-copy'
git remote -v
git status --short --branch
```

### 本地已有文件：初始化后首次发布

以下是**另一个新项目**的示例。先进入要管理的本地文件夹，准备 `README.md` 和适合项目的 `.gitignore`，然后执行。署名示例请替换为你的名字与 GitHub 已验证邮箱，或 GitHub 邮箱设置提供的隐私邮箱。这两项配置默认写入当前仓库。

```powershell
git init -b main
git config user.name '你的署名'
git config user.email '你的邮箱'
git add -- README.md .gitignore
git diff --cached
git commit -m "初始化项目"
```

在 GitHub 右上角点 `+` → `New repository`，填名称并选可见性。`Public` 允许任何人浏览，`Private` 仅向有权限的账号开放。这个流程中，本地已有初始提交，因此创建一个空远程仓库，暂时跳过 README、许可证和 `.gitignore` 的自动创建。复制 HTTPS 地址，替换下面示例中的 URL。

```powershell
git remote add origin 'https://github.com/你的用户名/新仓库名.git'
git remote -v
git push -u origin main
```

`-u` 建立本地分支与远程分支的跟踪关系。以后在该分支上可以使用 `git push` 和 `git pull --ff-only`。如已配置 `origin`，先用 `git remote -v` 检查地址，只有确实要更换时才用 `git remote set-url origin` 加新地址。[发布现有本地仓库](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github)

### `.gitignore` 怎么用

以 Virtuoso 的 `.gitignore` 为例，`/local-archives/`、`/simulation-output/` 和 `*.vmdk` 用于排除相应目录及虚拟机磁盘文件。可以用 `git check-ignore -v -- local-archives/EXP-001-r01.zip` 看命中了哪条规则。忽略规则适用于尚未跟踪的文件。若文件已经被 Git 跟踪，新增规则后仍会继续跟踪它。[gitignore](https://git-scm.com/docs/gitignore)

Virtuoso 是公开仓库，提交前用 `git diff --cached` 检查将要公开的内容。个人笔记和允许公开的图表可进入仓库。课程工程、PDK、模型、许可证文件与原始仿真数据按各自的使用条件保管，密钥和凭据保存在仓库之外。

## 5. 常用命令速查

| 想做什么 | 命令 | 怎么看结果 |
| --- | --- | --- |
| 看当前分支和修改 | `git status --short --branch` | `??` 表示未跟踪，文件前两列分别对应暂存区与工作区 |
| 看尚未暂存的文本改动 | `git diff` | 只显示已经跟踪的文件的未暂存差异 |
| 选择文件纳入本次提交 | `git add -- 文件名` | 文件后续再改，需要重新 `add` 才会纳入那部分修改 |
| 看即将提交的内容 | `git diff --cached` | 对照已提交版本逐行检查 |
| 查看分支和提交历史 | `git log --oneline --graph --decorate --all` | 每行是一次提交，可查看分支位置 |
| 查看某次提交的变化 | `git show 4b59eb8` | 示例使用 Virtuoso 的初始提交编号 |
| 比较两个历史版本 | `git diff 旧提交ID 新提交ID` | 把两个占位符换成真实提交号 |
| 更新远程跟踪信息 | `git fetch origin` | 运行后用 `git status -sb` 查看相对上游的进度 |
| 列出本地与远程跟踪分支 | `git branch -a` | 本地分支和 `remotes/origin/...` 会分开显示 |

## 6. 分支、合并和撤销

### 在单独的分支写实验笔记

下面用二级运放报告练习。先从更新后的 `main` 创建分支，再编辑报告。

```powershell
git switch main
git pull --ff-only
git switch -c docs/exp-001-notes
```

编辑完成后暂存并检查。确认差异后提交，再首次推送该分支。

```powershell
git add -- experiments/EXP-001-two-stage-opamp/README.md
git diff --cached
git commit -m "记录二级运放实验步骤"
git push -u origin docs/exp-001-notes
```

推送后可按第 7 节通过 PR 合并。若只在本地合并，先切到目标分支，再运行 `git merge docs/exp-001-notes`。分支合并后，可用 `git branch -d docs/exp-001-notes` 删除已合入的本地分支。

如果 `git merge` 出现冲突，用 `git status` 找到冲突文件。打开文件，确认应保留的内容并删除 `<<<<<<<`、`=======`、`>>>>>>>` 等冲突标记。保存后执行 `git add -- 文件名`，再执行 `git merge --continue`。若要结束此次合并，可用 `git merge --abort`。合并前先保存自己的工作。[Git 分支与合并](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)

### 根据改动所处阶段选择撤销方式

下表适用于已有提交历史的仓库，例如 Virtuoso。先运行 `git status` 和 `git diff`，确认要处理的文件或提交。

| 情况 | 命令 | 结果 |
| --- | --- | --- |
| 暂存错了文件，想保留编辑内容 | `git restore --staged -- 文件名` | 从下次提交中移出该改动，保留工作区文件 |
| 确定要放弃某个已跟踪文件的未暂存改动 | `git restore -- 文件名` | 用暂存区版本覆盖工作区文件，未暂存修改会丢失 |
| 想抵消已经推送的一次普通提交 | `git revert 提交ID` | 生成一次反向提交。确认结果后再推送，保留原有历史 |
| 只想阅读历史版本 | `git show 4b59eb8:README.md` | 在终端查看该次提交的文件内容 |
| 想从历史版本继续编辑 | `git switch -c review/old-notes 4b59eb8` | 从该提交新建分支，方便保存后续工作 |

`git reset --hard` 会移动当前分支，并覆盖暂存区及已跟踪的工作区文件。普通回退优先从表中按场景选命令。已发布的共享分支通常用 `revert` 修正，保留可查的提交历史。[git restore](https://git-scm.com/docs/git-restore) · [git revert](https://git-scm.com/docs/git-revert) · [git reset](https://git-scm.com/docs/git-reset)

### 知道用途即可的进阶命令

| 命令 | 使用场景 |
| --- | --- |
| `git stash push -u -m "保存实验草稿"` | 临时收起已跟踪改动和未跟踪文件，腾出工作区切分支。回到原分支后用 `git stash list` 确认条目，再用 `git stash pop` 取回最近一条 |
| `git cherry-pick 提交ID` | 把某一次提交的改动应用到当前分支，生成新提交 |
| `git worktree add -b docs/exp-002 ../Virtuoso-exp-002 main` | 从本地 `main` 创建新分支，在另一个目录并行工作。两个工作目录共享同一个 Git 仓库，可用 `git worktree list` 查看 |
| `git rebase main` | 在当前分支上把独有提交重新应用到 `main` 之后。被重新应用的提交会获得新的 ID，适合整理未发布的个人提交 |

## 7. GitHub 网页简单教程

### 浏览仓库和下载内容

打开 Virtuoso 仓库后，在 **Code** 页面切换分支，点击目录或文件查看内容。首页的 `README.md` 是导航入口。**Code → Download ZIP** 获取当前选中版本的文件。需要完整版本历史并继续用 Git 更新时，使用 **Code → HTTPS** 复制地址再克隆。[Virtuoso 仓库](https://github.com/rani444/Virtuoso)

| 页面或功能 | 用途 |
| --- | --- |
| **Commits / History** | 查看仓库或单个文件的提交记录 |
| **Blame** | 按行追踪最近一次修改该行的提交 |
| **Issues** | 记录问题或待办。可先搜索相似问题，再补充现象、环境和复现步骤 |
| **Pull requests** | 提出分支合并，查看差异、评审和合并状态 |
| **Releases** | 查看维护者发布的版本、说明和附件，是否提供安装包由项目决定 |
| **Star / Fork** | Star 便于收藏，Fork 在你的 GitHub 账号下创建可独立修改的仓库副本 |

### 在网页修改或上传文件

1. 进入目标仓库，确认选中了正确分支。要修改现有 Markdown，打开文件并点铅笔图标。要添加文件，选择 **Add file → Create new file** 或 **Upload files**。
2. 编辑内容或选择文件，点 **Commit changes**，填写说明，按权限及仓库规则选择直接提交或新建分支。
3. 确认 GitHub 上出现新提交。回到本地对应分支，在工作区干净时执行 `git pull --ff-only`。

GitHub 网页的提交直接写入远程仓库。你的上一次 Virtuoso 发布就是通过网页完成的。[在 GitHub 添加文件](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)

### 创建 PR

1. 将第 6 节的 `docs/exp-001-notes` 推送到 GitHub。
2. 点击 **Compare & pull request**，或打开 **Pull requests → New pull request**。
3. 检查合并方向。`base` 选目标分支 `main`，`compare` 选包含改动的 `docs/exp-001-notes`。
4. 在差异中检查文件，填写改动目的和验证方式，然后点 **Create pull request**。有权限的人可以评审并合并。
5. 合并完成后，本地切回 `main`，运行 `git pull --ff-only`。

参与他人项目时，如果没有原仓库的写权限，先 **Fork**，再克隆自己名下的仓库、建分支并推送。创建跨仓库 PR 时，`base` 选原仓库的目标分支，`compare` 选自己 Fork 的改动分支。有写权限的协作者可以直接在同一仓库建分支，再用 PR 合并。[PR 快速入门](https://docs.github.com/en/pull-requests/get-started/pull-request-quickstart) · [从 Fork 创建 PR](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-a-pull-request-from-a-fork)

## 8. 遇到报错时怎么查

| 提示或现象 | 处理办法 |
| --- | --- |
| `not a git repository` | 用 `Get-Location` 确认位置，再进入目标仓库。对于已克隆的仓库，先检查目录路径 |
| `Author identity unknown` | 在仓库内设置 `git config user.name` 和 `git config user.email`，再重试 `commit` |
| `could not read Username`、认证失败或 403 | 先查 `git remote -v` 和账号写权限。使用 HTTPS 时，在正常的交互式 PowerShell 中运行 `git push`，如 Git Credential Manager 打开浏览器，登录有写权限的账号并完成授权 |
| `non-fast-forward` 或 `fetch first` | 远程可能已有新提交。先 `git fetch origin`，用 `git status -sb` 看领先和落后情况。若只落后，工作区干净时执行 `git pull --ff-only`。若两边都新增了提交，先查看历史，再决定如何合并 |
| 网页看到新内容，本地没有 | 检查网页与本地分支名，切到对应的本地跟踪分支后执行 `git pull --ff-only` |
| 本地提交成功，网页看不到 | 用 `git log -1 --oneline` 确认提交，再检查 `git status -sb`、远程地址和 GitHub 当前显示的分支 |

Git 作者署名和 GitHub 登录是两项设置。浏览器已经登录 GitHub 时，命令行仍可能需要单独授权。HTTPS Git 认证可以交给 Git Credential Manager，GitHub 网页密码不能作为 Git 操作的密码。[Windows 下的 GitHub 凭据配置](https://docs.github.com/en/get-started/git-basics/caching-your-github-credentials-in-git?platform=windows) · [GitHub 身份验证](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-authentication-to-github)
