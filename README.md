# LLM API 调用实践

## 使用的模型
- 模型名称：`deepseek-chat`

## 运行步骤
1. 创建并激活虚拟环境，安装依赖：
   ```bash
   python -m venv .venv
   # Windows PowerShell 激活：
   .\.venv\Scripts\Activate.ps1
   pip install openai python-dotenv ipykernel
   ```
2. 在项目根目录创建 `.env` 文件，并填入以下配置（实际调试用的 API Key 已在 DeepSeek 平台删除，`.env` 不会随代码提交）：
   ```env
   LLM_API_KEY=your_api_key_here
   LLM_BASE_URL=[https://api.deepseek.com](https://api.deepseek.com)
   LLM_MODEL=deepseek-chat
   ```
3. 在 VS Code 中打开 `demo.ipynb`，选择 `.venv` 内核并运行全部单元格。