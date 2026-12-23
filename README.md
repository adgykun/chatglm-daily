# 智谱清言（chatglm.cn）每日签到自动化

基于 [L0NE-6/ChatGLM-Daily](https://github.com/L0NE-6/ChatGLM-Daily)（MIT）改造，
加入飞书失败推送与 GitHub Actions 定时运行。

功能：每日登录积分、会员/季节活动、每日任务、新手任务、余额回读、令牌自动续期。

## 凭据

| 变量 | 说明 |
| --- | --- |
| `CHATGLM_TOKEN` | access token（JWT，`eyJ` 开头，有效期约 24h） |
| `CHATGLM_REFRESH_TOKEN` | refresh token（有效期约半年，用于自动续期） |
| `CHATGLM_DEVICE_ID` | 设备 UUID（JWT 里也有，显式提供更稳） |
| `CHATGLM_ACCOUNTS` | 多账号备选：每行 `备注\|access\|refresh\|device_id` |

浏览器获取：登录 chatglm.cn 后用 Cookie-Editor 导出，`chatglm_token` /
`chatglm_refresh_token` 两个 cookie 的值就是 JWT；device_id 在 JWT payload 的
`device_id` 字段里。

## 通知

| 变量 | 说明 |
| --- | --- |
| `FEISHU_WEBHOOK` | 飞书机器人地址；默认 fail-only（成功静默，失败推送） |
| `CHATGLM_NOTIFY_POLICY` | `always` 可改为每次都推 |
| `CHATGLM_NO_NOTIFY` | `1` 关闭全部推送 |

## 本地运行

```bash
pip install -r requirements.txt
export CHATGLM_TOKEN=... CHATGLM_REFRESH_TOKEN=... CHATGLM_DEVICE_ID=...
python chatglm_daily.py          # 签到
python chatglm_daily.py --query  # 只读查询
```

## GitHub Actions

`.github/workflows/chatglm-daily.yml` 每天北京时间 08:10 运行（UTC 00:10），
另排 12:10 / 20:10 两档兜底（脚本幂等，重复跑只会返回已领取）。
仓库 Secrets 配置 `CHATGLM_TOKEN` / `CHATGLM_REFRESH_TOKEN` / `CHATGLM_DEVICE_ID` /
`FEISHU_WEBHOOK` 即可。

⚠️ Actions 不保留 `chatglm_state.json`：refresh token 轮换后新值只存在于当次
运行内，失效时需重新导出并更新 Secret。

⚠️ **secret 自动回写需要额外权限**：workflow 里的「Write back rotated tokens」
步骤用 `gh secret set` 把轮换后的新 token 写回仓库 secret，但 GitHub 免费账户
默认**关闭** Repository secrets 写入权限，会报 `403 Resource not accessible by
integration`。已用 `continue-on-error` 兜底（回写失败只警告、不判 job 失败），
但 token 轮换链会断，约半年后需手动更新 Secret。彻底开启：电脑网页版打开
`github.com/settings/actions` → General → 勾选 Repository secrets 写入权限
（**手机网页版没有此入口**，需电脑或桌面版网站）。

## 免责声明

仅供个人学习交流，遵守平台服务条款，使用本项目产生的一切后果由使用者自行承担。