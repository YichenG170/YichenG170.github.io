# Gao Yiming — Academic Homepage

Built with the upstream [Minimal Light](https://github.com/yaoyao-liu/minimal-light) Jekyll remote theme (CC0-1.0).

## 发布步骤（GitHub Pages）

1. 登录 GitHub，新建一个 **Public** 仓库，命名为 `你的GitHub用户名.github.io`（不是你的真实姓名，除非两者一致）。如果已有同名仓库，请先备份和检查现有内容。
2. 解压 ZIP，将解压后的全部文件和文件夹上传到仓库根目录（不是把 ZIP 本身或外层目录上传）。确保 `_config.yml`、`index.md`、`_data/`、`_includes/`、`assets/` 位于根目录。
3. Commit changes。打开 Settings → Pages → Build and deployment，Source 选择 Deploy from a branch，Branch 选择 `main`（或实际默认分支），目录选 `/(root)`，点击 Save。
4. 在 Actions / Settings → Pages 检查部署状态，成功后点击 Visit site。若遇到构建错误，检查目录结构、YAML、Pages 设置与 Actions 日志。

无需安装 Ruby 或 Jekyll，即可通过 GitHub Pages 构建。此包使用远程主题，需要 GitHub 在构建时获取上游主题。此包未在实际 GitHub Pages 环境运行构建。

## 如何修改

- `_config.yml`：个人信息、照片路径、Scholar、GitHub、LinkedIn、CV 链接。将对应 `null` 替换为实际链接，不要保留两个同名键。
- `index.md`：个人介绍、兴趣、新闻、经历、教育。
- `_data/publications.yml`：论文；维持 YAML 缩进，复制已有条目即可添加新论文。
- `assets/img/avatar.png`：当前为 YG 字母占位图，直接替换为个人照片（PNG），或修改 `_config.yml` 的路径。
- `_includes/publications.html`：论文卡片排版，可选修改。

## 发布前核对

- 研究方向是根据目前讨论拟写，确认是否符合你的公开研究定位。
- 简历中的 LMMs-Eval 日期存在倒序，主页未使用这段日期；请核实后补充。
- 未添加导师、个人社交链接、CV、手机号码、论文配图、未公开成果或访问统计。
- 如果要添加 CV，先准备公开版（删除手机号码等私密信息并修正日期），上传到 `assets/files/cv.pdf`，再设置 `cv_link: assets/files/cv.pdf`。
- 核实共同一作星号和署名、论文及代码链接，以及邮箱是否适合公开。
- 网站仓库是公开的，提交历史也可能公开；不要上传私密简历、个人凭证、内部材料或未发表手稿。
