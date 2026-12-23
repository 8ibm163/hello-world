# Hello World

这是 GitHub 入门练习仓库，用于熟悉 **仓库（Repository）、分支（Branch）、提交（Commit）、拉取请求（Pull Request）** 的完整协作流程。

## 项目内容

| 文件 | 说明 |
| --- | --- |
| `README.md` | 项目说明与 GitHub 入门操作指引 |
| `hello.py` | Python 版 Hello World 程序 |
| `.gitignore` | 忽略缓存、密钥、编辑器配置等不应提交的文件 |

## 运行 Hello World

需要 Python 3（本示例在 Python 3.11 下验证）：

```bash
python3 hello.py
```

预期输出：

```text
Hello, World!
你好，世界！
```

## GitHub Hello World 五步练习

1. **创建仓库**：点击右上角 `+` → `New repository`，填写名称 `hello-world`，选择公开或私有，勾选 `Add a README file`，点击 `Create repository`。
2. **创建分支**：在文件列表上方点击 `main` 下拉菜单，输入分支名 `readme-edits`，从 `main` 创建分支。
3. **修改并提交**：打开 `README.md` → 点击编辑 → 写入内容 → 点击 `Commit changes`，填写提交说明后确认。
4. **发起 Pull Request**：进入 `Pull requests` → `New pull request`，确认 base 分支为 `main`、compare 分支为 `readme-edits`，查看差异后创建 PR 并填写标题与说明。
5. **合并**：点击 `Merge pull request` → `Confirm merge`，随后可删除已合并的分支。

## 常用 Git 命令速查

| 命令 | 作用 |
| --- | --- |
| `git clone <仓库地址>` | 把远程仓库下载到本地 |
| `git status` | 查看当前改动 |
| `git add .` | 暂存全部改动 |
| `git commit -m "说明"` | 提交改动到本地历史 |
| `git pull` | 拉取远程最新代码 |
| `git push` | 推送本地提交到 GitHub |
| `git log --oneline` | 简洁查看提交历史 |

## 参考

- [GitHub 官方 Hello World 教程](https://docs.github.com/zh/get-started/start-your-journey/hello-world)
- [GitHub 交互式课程 GitHub Skills](https://skills.github.com/)
- [GitHub 中文文档](https://docs.github.com/zh)

## 练习记录

本仓库已完成一次完整的 GitHub Flow 练习：

1. 从 `main` 创建分支 `readme-edits`
2. 在新分支上修改 `README.md` 并提交（Commit）
3. 发起 Pull Request，展示两个分支的差异
4. 评审通过后合并回 `main`，并删除临时分支

## 推送方式

本仓库通过 GitHub CLI 走 HTTPS 免密推送：git 的凭证助手自动向 `gh` 获取 OAuth 凭证，无需手动输入账号密码或配置 SSH 密钥。
