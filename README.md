# 交互式粒子光场 · Particle Light Field

一个零依赖的单文件 HTML 交互式粒子光场可视化。

## 在线预览

https://jzszlxx.github.io/particle-light-field/

## 特性

- 单文件，无外部资源、无网络请求，完全离线可用。
- 鼠标 / 触摸交互，实时粒子与光场效果。
- 由 GitHub Pages 免费托管，推送即自动更新。

## 文件结构

- `index.html` — 完整网页（HTML + CSS + JavaScript 全部内联）。
- `README.md` — 本说明文档。

## 如何更新（维护者）

页面所有代码都在 `index.html` 一个文件中，改完保存即可。

### 1. 本地预览

双击 `index.html` 用浏览器打开即可。若需要本地服务器：

```bash
python -m http.server 8000
```

然后访问 <http://localhost:8000>。

### 2. 提交并推送

在仓库目录执行：

```bash
git add index.html
git commit -m "描述这次改了什么"
git push origin main
```

### 3. 等待 Pages 自动更新

推送后 GitHub Pages 会自动重新构建，通常 1–2 分钟后访问
<https://jzszlxx.github.io/particle-light-field/> 即可看到新版本。
若浏览器显示旧内容，按 `Ctrl + F5` 强制刷新。

### 4. 回滚（误改时）

```bash
git log --oneline            # 找到要回退的提交号
git revert <提交号>          # 生成一次反向提交
git push origin main
```

不建议用 `git reset --hard` 强推，避免覆盖他人的提交历史。

## 如何贡献

欢迎通过 Issue 或 Pull Request 参与改进。

### 提 Issue

发现 Bug 或有改进建议，请在仓库的 Issues 中提出，并尽量包含：

- 运行环境（浏览器与系统版本）
- 复现步骤
- 期望效果与实际效果的对比

### 提交 Pull Request

1. Fork 本仓库到你的 GitHub 账号。
2. 从 `main` 分支创建你的改动分支：

   ```bash
   git checkout -b feature/简短改动名
   ```

3. 修改后提交：

   ```bash
   git add .
   git commit -m "简要说明改动"
   ```

4. 推送到你的 Fork：

   ```bash
   git push origin feature/简短改动名
   ```

5. 在 GitHub 页面发起 Pull Request，目标分支选择 `main`，并说明改动内容与动机。

### 贡献约定

- 保持**单文件、零外部依赖**的设计原则，不要引入 CDN、外部字体或网络请求。
- 提交前在本地浏览器中实际验证效果。
- 一次 Pull Request 聚焦一个改动，便于审核。
- Commit 信息简明扼要，说明改动目的。
- 不要提交个人密钥、凭据或无关的大文件。
