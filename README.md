# AI Weather & Techwear Stylist 

In this assignment, I built a modern AI-powered web application that acts as a daily weather and styling assistant. It integrates the Model Context Protocol (MCP) to scrape live weather data and uses a local LLM to interpret the data into functional techwear outfit recommendations.

## Part 1 & 2: MCP Server Selection
I explored the official MCP servers and deliberately selected **Puppeteer** (`@modelcontextprotocol/server-puppeteer`). 
Unlike standard APIs (e.g., `fetch` or `weather`) which require API keys, Puppeteer allows the LLM to directly scrape DOM content from live weather websites without any registration. This represents a more advanced, agentic web-interaction approach.

## Part 3 & 4: The Tech Stack & Design
1. **MCP Integration**: Configured `mcp_config.json` to run the Puppeteer server via `npx`. Used `mcpo` to proxy this tool into local REST endpoints.
2. **SvelteKit Frontend**: Modified the UI to allow users to input a weather URL (defaulting to Durham, NC). The frontend calls the `mcpo` endpoint to trigger the headless browser. The UI is designed to be clean and modern.
3. **LLM Prompt Design**: The scraped, raw DOM data is sent to a local Ollama model (`gemma3:1b`). The prompt is explicitly engineered to extract only weather conditions and output a stylized morning briefing, paired with low-saturation, functional techwear or New Chinese style outfit recommendations.

## Setup Instructions

### 1. Install Dependencies
\`\`\`bash
npm install
\`\`\`

### 2. Configure Environment Variables
Create a `.env` file in the root directory:
\`\`\`env
mcpo_base_url=http://127.0.0.1:8000
ollama_base_url=http://127.0.0.1:11434
ollama_model=gemma3:1b
\`\`\`

### 3. Start Local LLM (Ollama)
Ensure [Ollama](https://ollama.com/) is installed, then pull and run the model in a terminal:
\`\`\`bash
ollama run gemma3:1b
\`\`\`

### 4. Start the MCP Proxy (`mcpo`)
Ensure you have Python and `uv` installed, then run the proxy in a separate terminal:
\`\`\`bash
uvx mcpo --port 8000 --config ./mcp_config.json
\`\`\`

### 5. Run the Application
In your main terminal, start the SvelteKit development server:
\`\`\`bash
npm run dev
\`\`\`
Visit `http://localhost:5173/` and test the **AI Weather & Techwear Stylist (Puppeteer)** block at the top of the page.