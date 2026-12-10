# local-file-organizer（本地资料整理 Skill）

在用户指定的本地磁盘或文件夹中查找资料、盘点目录、核对文件版本与重复项，并在用户明确授权后分批归档。适用于换机接手陌生资料、寻找旧文件、给杂乱目录制定可回查的整理计划。

## 解决什么问题与边界

- **先只读盘点，再授权移动**：查找和盘点阶段严格只读，未获得明确确认前不移动、不改名、不删除文件。
- **不绑定特定电脑目录**：以当前电脑和本次指定的文件夹为准，换机或给他人使用时会重新盘点实际文件。
- **保护受管目录**：程序、系统、应用数据、正在使用的项目目录和云盘同步目录默认保留原位。
- **核对版本与重复项**：结合文件内日期、终版标注、内容差异和文件大小／SHA-256 哈希判断版本与重复件，不盲目删重。
- **分批归档可回查**：保留原路径与目标路径记录，删除需单独确认且优先进入系统回收站。

## 安装方式

### 方式一：一行命令安装（推荐，支持 Agent Skills 生态客户端）

适用于 **Claude Code、Codex、Cursor、DSH（DeepSeek Harness）、Gemini CLI、OpenCode、Antigravity** 等读取 `~/.agents/skills` 或标准 Agent Skills 的工具（需本机已安装 Node.js）：

```bash
npx -y skills add Jlonghan/local-file-organizer -g --all
```

### 方式二：DSH（DeepSeek Harness，无 Node.js／手动方式）

将 `skills/local-file-organizer` 放入 DSH 用户技能目录（若配置了 `DSH_HOME`，改为 `$DSH_HOME/skills/local-file-organizer`）：

- **Windows（PowerShell 一行安装，无需 Git／Node.js）**：

```powershell
$d="$env:USERPROFILE\.dsh\skills\local-file-organizer"; New-Item -ItemType Directory -Force $d | Out-Null; Invoke-WebRequest "https://raw.githubusercontent.com/Jlonghan/local-file-organizer/main/skills/local-file-organizer/SKILL.md" -OutFile "$d\SKILL.md"
```

- **macOS／Linux（终端一行安装）**：

```bash
mkdir -p ~/.dsh/skills/local-file-organizer && curl -fsSL https://raw.githubusercontent.com/Jlonghan/local-file-organizer/main/skills/local-file-organizer/SKILL.md -o ~/.dsh/skills/local-file-organizer/SKILL.md
```

- **手动安装**：点击本仓库右上角 `Code` → `Download ZIP`，解压后将 `skills/local-file-organizer` 整个文件夹复制到 `%USERPROFILE%\.dsh\skills\`（macOS／Linux 为 `~/.dsh/skills/`）。

### 方式三：WorkBuddy 电脑版

- **Windows（PowerShell 一行安装，无需 Git／Node.js）**：

```powershell
$d="$env:USERPROFILE\.workbuddy\skills\local-file-organizer"; New-Item -ItemType Directory -Force $d | Out-Null; Invoke-WebRequest "https://raw.githubusercontent.com/Jlonghan/local-file-organizer/main/skills/local-file-organizer/SKILL.md" -OutFile "$d\SKILL.md"
```

- **macOS／Linux（终端一行安装）**：

```bash
mkdir -p ~/.workbuddy/skills/local-file-organizer && curl -fsSL https://raw.githubusercontent.com/Jlonghan/local-file-organizer/main/skills/local-file-organizer/SKILL.md -o ~/.workbuddy/skills/local-file-organizer/SKILL.md
```

安装后重新打开 WorkBuddy 客户端，在本地任务中指定待整理目录即可使用。

- **客户端界面上传**：下载 [`skills/local-file-organizer/SKILL.md`](skills/local-file-organizer/SKILL.md)，将其单独压缩为 `.zip`（确保 `SKILL.md` 直接在压缩包最外层），进入 WorkBuddy「专家·技能·连接器」→ 技能页 →「添加技能」→「上传技能」导入该压缩包。

### 方式四：豆包工作电脑版／普通豆包聊天

- **豆包工作电脑版**：下载 [`skills/local-file-organizer/SKILL.md`](skills/local-file-organizer/SKILL.md)，在「技能·连接器·伙伴」技能页导入本地技能（若界面要求 `.zip`，请将 `SKILL.md` 单独压缩后上传）；也可在「本地电脑」模式授权目标目录并粘贴 [`prompts/doubao-chat-prompt.txt`](prompts/doubao-chat-prompt.txt)。
- **普通豆包聊天**：复制 [`prompts/doubao-chat-prompt.txt`](prompts/doubao-chat-prompt.txt) 全文粘贴到对话框，再提供文件清单或附件获取分类与归档建议。

## 最短使用示例

安装并指定要整理的文件夹后，首次使用可以直接发送：

> 用 local-file-organizer 技能，先只读盘点我指定的文件夹。告诉我里面有哪些资料、哪些疑似重复、适合怎样分类。先给我一个小批次的整理计划，等我确认后再移动。

## 目录结构

```text
local-file-organizer/
├── README.md
├── prompts/
│   └── doubao-chat-prompt.txt        # 豆包聊天粘贴版指令
└── skills/
    └── local-file-organizer/
        └── SKILL.md                  # 标准 Agent Skill 主文件
```

## 运行依赖与权限说明

- 本 Skill 为纯 Markdown 规则，无第三方脚本依赖。
- 使用 `npx skills add` 一行安装需要 Node.js；其余方式无需 Node.js。
- 实际读取和移动本地文件的范围取决于所用客户端及你明确授权的目录。
- 本仓库只包含通用 Skill 文件与配套指令，不包含任何个人路径、本机文件或私密记录。
