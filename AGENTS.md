# Agent / 自动化说明

本仓库为 Slay the Spire 2 的 MCP 技能与安装器。人工或定时自动化改代码前请先读本文件。

## 不变量（P0）

1. **`action_response_ok(status, payload)`**  
   STS2MCP 可能在 HTTP 200 下返回 `{"status":"error",...}`。凡依赖「动作已成功」的路径（`success`、状态 settle、记牌/进化副作用）必须以 `action_response_ok` 为准，不能只看 `status == 200`。

2. **单司机锁**  
   Autoplay 与手动 `sts2_act` 通过 `driver_lock` + `process_lock` 互斥。清理锁文件前用 `foreign_holder_pid` / `clear_if_stale`，禁止误删存活进程的锁。

3. **安装探针**  
   Python `install_probe.check_pip` 与 C# `EnvironmentProbe.CheckPip` 语义应对齐：未配置 Python 时不应把 pip 标为就绪并跳过 `pip install -e`。

## 定时巡检清单（cron）

1. 查看 `main` 最近 5–10 个提交，只追有行为影响的 diff。
2. `rg 'post_singleplayer_action'` 下游是否都经 `action_response_ok`；`handle_sts2_act` 的 settle 是否在其之后。
3. `rg 'CheckPip|PipReady' scripts/install_stub`。
4. `pip install -e ".[dev]"` 后 `python3 -m pytest tests/ -q`（当前约 169 项）。
5. 同一缺陷只保留一个 PR；合并后关闭重复 PR。

## 本地开发

```bash
pip install -e ".[dev]"
python3 -m pytest tests/ -q
```

## 目录要点

| 路径 | 说明 |
|------|------|
| `plugins/sts2/client.py` | HTTP 客户端与 `action_response_ok` |
| `plugins/sts2/tools.py` | MCP 工具 `sts2_act` 等 |
| `plugins/sts2/autoplay.py` | 自动打牌线程 |
| `plugins/sts2/install_probe.py` | 安装就绪探测（Python） |
| `scripts/install_stub/` | Windows `sts2skill.exe` 安装 UI |