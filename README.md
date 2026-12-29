<p align="center">
  <img src="docs/assets/banner.svg" alt="HXLoLis" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/submodule-11-bc8cff?style=flat-square&logo=git&logoColor=white">
  <a href="https://github.com/HengXin666/HXLoLi"><img src="https://img.shields.io/badge/%E7%AB%99%E7%82%B9-HXLoLi-ff88ff?style=flat-square"></a>
  <img src="https://img.shields.io/badge/%E5%86%85%E5%AE%B9-Music_%C2%B7_ANiMe_%C2%B7_imouto-58c4ff?style=flat-square">
  <a href="https://github.com/HengXin666/HXLoLi-NaGaMe"><img src="https://img.shields.io/badge/%E6%8F%92%E4%BB%B6-NaGaMe-3fb950?style=flat-square"></a>
</p>

<p align="center"><b>HXLoLi 的总库.</b><br>站点, 内容仓, 基建和应用各自独立成库, 在这里按分区挂到同一个父目录</p>

---

HXLoLis 是本地总览目录, 用来把 HXLoLi 站点以及它依赖的内容仓库放在同一个父目录下。这里不是 monorepo, 子目录里的项目仍然各自拥有独立的 Git 仓库。

## 目录结构

```text
HXLoLis/
├── blog/                # 博客生态, 各仓库互为同级
│   ├── HXLoLi/          # 主站点, Docusaurus 博客/笔记/知识库
│   ├── HXLoLi-imouto/   # 私有内容仓库, 本地可明文编辑, 部署时加密
│   ├── HXLoLi-Music/    # 音乐和字幕相关资源
│   ├── HXLoLi-ANiMe/    # 动画数据相关资源
│   ├── HXLoLi-DeskLyrics/  # HXLoLi Studio (仓库 HXLoLi-Studio): 博客写作, 播放器与桌面歌词
│   ├── HXLoLi-NaGaMe/   # 博客专用浏览器插件
│   └── .wt/             # 上面各仓库的 git worktree, 不入库
├── infra/               # 基建, Agent 设施, 网络与服务, 库
│   ├── hxoa/            # 把本机工作区映射给远端 AI 的读写与执行通道
│   ├── HX-webx/         # 本地服务发现, 注册与自启
│   ├── HX-Memory/       # 可插拔 Agent 记忆层
│   ├── HX-AI-Review/    # 基于 CF 的代码与上下文审查
│   ├── HX-Workflows/    # 自用 Workflows 总线
│   ├── HX-Sagasu/       # 分层检索与召回 (本库内的目录)
│   ├── HX-superagent/   # DeepSeek dsh-superagent 的 fork, 只作参考
│   ├── HX-BCP/          # 浏览器, 缓存代理与指纹浏览器统一接入
│   ├── hx-pxy/          # 出口控制面, 唯一源码; HX-BCP 与 HX-Jungle 以子模块自动跟随
│   ├── HX-HIM/          # 通用缓存代理与可视化前端, 仅本地
│   ├── HX-CF-Drive/     # Cloudflare 上的 Telegram 网盘网关
│   ├── HX-UI/           # React 组件库与文档站
│   └── HX-DataLock/     # 公共存储可读, 写入方不可读的加密 SDK
├── apps/                # 独立应用
│   ├── HX-AIOA/         # HengXin All In One App
│   ├── aioa-private-plugins/  # HX-AIOA 私有插件
│   ├── HX-Email/        # 邮箱聚合收发
│   ├── HX-Top/          # 低开销任务管理器
│   ├── HX-WXim/         # 把微信输入法搬到 Linux 上
│   ├── wxv-ime/         # HX-WXim 的衍生服务, fcitx5 按住说话云语音输入
│   └── HX-Blueprint-Demo/  # 蓝图演示 (本库内的目录)
├── tools/               # 工具, 脚本与实验
│   └── HX-UserScripts/  # 自用浏览器用户脚本 (B 站首页推荐, GitHub 图片放大)
└── components/ utils/   # 旧路径软链, 只为兼容还在跑的进程, 不入库
```

分区和 HX-Home 的 `repos.tsv` 一致. 新仓库按它的分区放进 `blog/` `infra/` `apps/` `tools/`, 再更新 HX-Home 的 `repos.local.tsv` 并跑 `python3 scripts/link.py`. 挂在 HX-webx 自启的服务, 搬家后要同步改它的 workdir

## 分支与 worktree

- 新任务在原仓库开分支, 不复制仓库, 不建 `<仓库>-xxx` 同级目录
- 必须并行时才开 worktree. 博客仓库建在 `blog/.wt/<名称>`, 其他仓库建在 `<仓库>/.wt/<名称>`
- PR 合入后删分支和 worktree

## 本地预览私有内容

在 `HXLoLis/blog/HXLoLi` 中执行:

```bash
npm run dev:private
```

脚本会优先识别同级目录 `../HXLoLi-imouto`, 并把其中的 `docs/`、`blog/`、`ai-docs/` 映射到主站对应目录。映射后在主站中打开或编辑这些文件, 实际修改会写回 `HXLoLi-imouto`, 不再是一次性的临时克隆副本。

如需清理映射:

```bash
npm run clean:private
```

## 私有内容部署

部署时使用 `HXLoLi/scripts/encrypt-private.mjs` 读取 `HXLoLi-imouto`, 将 `docs/`、`blog/`、`ai-docs/` 的 Markdown 内容替换为加密占位页面。CI 只需要 RSA 公钥:

```bash
HXLOLI_RSA_PUBLIC_KEY="$(cat hxloli_public.pem)" \
node scripts/encrypt-private.mjs -s ../HXLoLi-imouto -m deploy
```

公钥只负责加密, 解密用的私钥不要提交到公开仓库或 CI 日志。

## 提交方式

因为这里的子目录是独立仓库, 提交通常要进入对应子仓库分别提交:

```bash
cd blog/HXLoLi
git status
git add .
git commit -m "update site"

cd ../HXLoLi-imouto
git status
git add .
git commit -m "update private notes"
```

在 `HXLoLis` 根目录执行 `git add .` 只会提交总览库自己的文件, 例如本 README 和 `.gitignore`; 不会替你把 `HXLoLi`、`HXLoLi-imouto` 等子仓库内部修改提交掉。

## 技能同步

`.agents/skills` 下的本仓技能会被其他仓库按固定版本 vendor. 为了让这些仓库跟上更新:

- 改技能内容时同次提高 `SKILL.md` 的 `metadata.version`, PR CI 会检查. 需要使用方重新生成产物时, 在技能的 `references/upgrade.md` 按 `## <版本>` 写明
- main 上技能变动后 (以及每周一次), `Skills Fanout` 工作流扫描仓库所有者名下全部未归档且非 fork 的仓库 (含令牌可见的私有仓库), 对 vendor 了同名技能的仓库逐个提同步 PR. 需要在本仓配置 secret `HX_SKILLS_TOKEN` (对这些仓库有 Contents 与 Pull requests 写权限的 fine-grained token), 并在 Actions 里手动运行一次 dry-run 确认范围
- 使用方也可以手动检查与升级:

```bash
uv run https://raw.githubusercontent.com/HengXin666/HXLoLis/main/scripts/skills/sync.py adopt    # 首次: 为已 vendor 的技能建锁
uv run https://raw.githubusercontent.com/HengXin666/HXLoLis/main/scripts/skills/sync.py check
uv run https://raw.githubusercontent.com/HengXin666/HXLoLis/main/scripts/skills/sync.py update [<skill>]
```

本地改过的技能不会被覆盖, 需人工合并后加 `--force`. 升级后照常手动运行 lint 与 notes 门禁
