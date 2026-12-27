# 元宝 iOS 未签名构建（公开仓库）

这个公开仓库只做一件事：用 GitHub 公开仓库免费的 macOS Runner 构建 `YSBXS/yuanbao`（私有）的 **iOS 未签名 IPA**，发布到本仓库的 **Releases → `app-ios-unsigned`**，并在结束后发一封邮件通知。

- 不存放任何源码，不存放任何 keystore / 签名证书 / 签名密码（iOS 未签名包用不到）。
- 唯一的凭据是一个只读私有仓库代码的令牌 `PRIVATE_REPO_TOKEN`。
- 安卓 / Windows / macOS / Linux 等其余版本仍在本机构建，不经过这里。

## 一次性配置

### 1. 新建公开仓库并推送本目录

在 GitHub 上新建一个 **Public** 空仓库（例如 `yuanbao-ios-build`），然后把本目录推上去：

```powershell
cd H:\05_Projects\xs-guoapp\skill\yuanbao-ios-build
git remote add origin https://github.com/<你的用户名>/yuanbao-ios-build.git
git push -u origin main
```

### 2. 创建只读令牌 → 配到本仓库 Secrets

1. GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token。
2. Repository access 只选 `YSBXS/yuanbao`；Permissions 里 **Contents: Read-only**，其余全部 No access。有效期按需选（最长 1 年，到期换新）。
3. 在本公开仓库 → Settings → Secrets and variables → Actions → New repository secret，名字 **`PRIVATE_REPO_TOKEN`**，值为刚生成的令牌。

（也可改用 Deploy Key：在私有仓库加只读 SSH 公钥，但 checkout 步骤需要相应改为 SSH 方式，默认推荐上面的令牌。）

### 3. 配置邮件通知 Secrets（QQ 邮箱为例）

| Secret 名 | 说明 | 示例 |
| --- | --- | --- |
| `MAIL_USERNAME` | 发件邮箱地址（QQ 邮箱） | `你的账号@qq.com` |
| `MAIL_PASSWORD` | 邮箱 **SMTP 授权码**（不是邮箱密码，QQ 邮箱网页版 设置 → 账户 → SMTP 服务 生成） | `abcdefghijklmnop` |
| `MAIL_TO` | 收件邮箱，多个用逗号分隔 | `你的账号@qq.com` |

可选（不配则用默认值）：

| Secret 名 | 默认值 | 说明 |
| --- | --- | --- |
| `MAIL_SERVER` | `smtp.qq.com` | SMTP 服务器，如 163 邮箱填 `smtp.163.com` |
| `MAIL_PORT` | `465` | SMTP 端口 |
| `MAIL_SECURE` | `true` | SSL 端口填 `true`，STARTTLS（如 587）填 `false` |
| `MAIL_FROM` | 同 `MAIL_USERNAME` | 发件人地址 |

## 使用

公开仓库 → **Actions** → 左侧选「**元宝 iOS 未签名构建（公开仓库）**」→ **Run workflow**：

- `ref`：私有仓库 `YSBXS/yuanbao` 要构建的分支或提交，默认 `main`。

流程：拉取私有仓库代码（用只读令牌）→ 安装 Flutter 3.47.9 → 运行 `python scripts/build_ios.py` → 上传产物 → 覆盖发布到 Releases 的 `app-ios-unsigned`（预发布，只保留最新一个 IPA）→ 发送邮件。

构建完成（成功或失败都会发）后到邮箱查收「元宝 iOS 构建 …」邮件，或直接到本仓库 Releases 的 `app-ios-unsigned` 条目下载 IPA。未签名 IPA 需自行用爱思助手 / AltStore 等工具签名安装。

## 注意事项

- 本仓库是公开的：运行日志和发布产物所有人都能看到，但源码只在构建机临时拉取、不会写入本仓库历史。
- 不要把私有仓库的签名密钥、keystore、PAT 之外的敏感信息写进本仓库文件；令牌和邮箱授权码只放 Actions Secrets。
- 若构建失败，先看运行日志；常见原因是 `PRIVATE_REPO_TOKEN` 过期（重新生成并更新 Secret 即可）或 `ref` 填错。