# selfagent
AI agent

## 目录
- `agent-w1/` — W1 环境练手项目（uv + Python 3.12）

## 运行
```bash
cd agent-w1
uv run python main.py     # 不要用 python3，系统自带的是 3.7
uv run python -V          # 应输出 3.12.x
```
根目录的 `.python-version` 固定 3.12，后续新增子目录会继承这个版本。
