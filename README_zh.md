# <p align="center">SteamGuard Web</p>

### <p align="center"><b>可自部署、支持多用户的网页版 Steam 令牌，运行在 Cloudflare Workers 上</b></p>

<p align="center">
  <a href="https://tooonychen.github.io/steamguard-web/zh/">项目主页</a> ·
  <a href="README.md">English</a> ·
  <a href="docs/architecture_zh.md">架构文档</a>
</p>

<p align="center">
  <a href="https://deploy.workers.cloudflare.com/?url=https://github.com/TooonyChen/steamguard-web">
    <img src="https://deploy.workers.cloudflare.com/button" alt="Deploy to Cloudflare Workers"/>
  </a>
</p>

---

SteamGuard Web 是 Steam 手机令牌（Steam Guard）的网页移植版，以单个 Cloudflare Worker 运行，自带 React 界面。它可以在浏览器里生成令牌验证码、处理交易和市场确认、批准登录，适合几个朋友安全地共用少量 Steam 账号，不用再互相传 Steam Desktop Authenticator（SDA）或 steamguard-cli 的 `.maFile`。

- 为导入的任意数量账号生成 Steam 令牌验证码。
- **管理员**可以导入 `.maFile`、绑定或转移令牌、查看并处理手机确认、批准二维码或推送登录请求、导出完整的 `.maFile` 备份。
- **只读用户（viewer）**只能看到管理员明确分配给他的账号的验证码，不能确认交易，也不能导出密钥。
- 所有 Steam 密钥都以 AES-256-GCM 加密后存入 D1，数据库里不会出现明文的 `.maFile`、shared secret、identity secret 或令牌。
- 授权按用户、按账号管理。撤销某个只读用户或他的某一项授权，不需要轮换其他账号的任何密钥。
- 每一次涉及密钥的操作都会写入审计日志。

---

## 截图

<p align="center">
  <img src="docs/screenshots/codes.png" alt="验证码页面：实时 Steam 令牌验证码和账号头像" width="900"/>
</p>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshots/codes-phone.png" alt="手机上的验证码页面（管理员）" width="300"/><br/>
      <sub>手机上的管理员视图</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshots/viewer-phone.png" alt="手机上的验证码页面（只读用户）" width="300"/><br/>
      <sub>只读用户只能看到分配给他的账号</sub>
    </td>
  </tr>
</table>

<sub>截图使用演示数据，账号名、Steam ID 和头像都是虚构的。</sub>

---

## 环境要求

- 一个 Cloudflare 账号（Workers 和 D1 的免费额度就够用）。
- [Bun](https://bun.sh) 1.0 或更高版本。
- Wrangler CLI 已作为开发依赖包含在项目里，通过 `bunx wrangler …` 调用。

---

## 部署

整个流程大约五分钟。也可以点上面的 **Deploy to Cloudflare Workers** 按钮一键 fork 并创建 Worker，但 D1 数据库和两个密钥仍然要按下面第 3 步起手动配置，然后重新部署。

### 1. 克隆并安装

```bash
git clone https://github.com/TooonyChen/steamguard-web.git
cd steamguard-web
bun install
```

### 2. 登录 Cloudflare

```bash
bunx wrangler login
```

### 3. 创建 D1 数据库

```bash
bunx wrangler d1 create steamguard-web
```

把输出里的 `database_id` 填进 [`wrangler.jsonc`](wrangler.jsonc) 的 `d1_databases[0].database_id`。

### 4. 填写 `.env`

```bash
cp .env.example .env
```

用下面的命令生成两个值并写进 `.env`：

```bash
openssl rand -base64 48    # APP_SECRET：高熵随机字符串
openssl rand -hex 32       # INITIAL_ADMIN_PASSWORD：记下来，首次登录要用
```

### 5. 把 `APP_SECRET` 上传到 Cloudflare

`bun run deploy` 不会上传 `.env`。Worker 运行时要读取 `APP_SECRET`，所以它必须是 Worker secret：

```bash
grep '^APP_SECRET=' .env | cut -d= -f2- | bunx wrangler secret put APP_SECRET
```

`INITIAL_ADMIN_PASSWORD` 不需要上传，它只被本地的 `bootstrap-admin` 脚本用来创建第一个管理员。

### 6. 部署

```bash
bun run deploy
```

这条命令依次执行：构建 React 界面、对远程 D1 执行迁移、上传 Worker、创建初始管理员（已存在则跳过）。输出的最后是 Worker 的访问地址。

### 7. 登录

打开 Worker 地址，用户名 `admin`，密码是 `INITIAL_ADMIN_PASSWORD` 的值。登录后会被要求立刻修改密码。之后可以把 `.env` 里的 `INITIAL_ADMIN_PASSWORD` 一行删掉。

- **Settings**：修改用户名。
- **Steam**（仅管理员）：导入 `.maFile`，绑定或转移令牌。
- **Users**（仅管理员）：添加只读用户并分配账号。

本地开发、常用脚本和各类密钥存放位置的说明见 [英文 README](README.md#local-development)。

---

## 安全说明

- **务必备份 `APP_SECRET`。** 它用来加密每一项账号授权的包裹密钥，丢失后即使拿到完整的 D1 数据也无法解密任何账号。轮换它会让所有授权失效。
- `.dev.vars` 和 `.env*` 已加入 gitignore，不要提交它们。
- 公开部署时建议在 Worker 前面加一层 **Cloudflare Access**。
- **完整 `.maFile` 导出**是唯一返回明文 Steam 密钥的接口：仅管理员可用，一次一个账号，每次调用都会写入 `account_mafile_exported` 审计事件。
- 只读用户**不能**确认交易、导出 `.maFile`、绑定或移除令牌。授权在每一次涉及密钥的请求上校验，不只是在界面上隐藏入口。

---

## 致谢

本项目的算法和 Steam API 行为移植自 [steamguard-cli](https://github.com/dyc3/steamguard-cli) 的 `steamguard` 库（MIT 或 Apache 2.0 双协议）。`steamguard-cli` 的 CLI 部分（GPLv3）仅作为行为参考，没有复制其源码。逐文件的对应关系见 [`docs/source-porting-map.md`](docs/source-porting-map.md)。

本项目与 Valve Corporation 无关。Steam 和 Steam Guard 是 Valve Corporation 的商标。

---

## 许可证

[MIT](LICENSE)
