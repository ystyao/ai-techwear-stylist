<script>
	// --- 老接口的状态变量 ---
	let fetchUrl = $state('https://en.wikipedia.org/wiki/Pizza');
	let fetchMaxLength = $state(600);
	let timezone = $state('UTC');

	let fetchLoading = $state(false);
	let timeLoading = $state(false);
	let postgresLoading = $state(false);
	let fetchInterpretLoading = $state(false);
	let timeInterpretLoading = $state(false);
	let postgresInterpretLoading = $state(false);
	let fetchError = $state('');
	let timeError = $state('');
	let postgresError = $state('');
	let fetchInterpretError = $state('');
	let timeInterpretError = $state('');
	let postgresInterpretError = $state('');
	let fetchResult = $state('');
	let timeResult = $state('');
	let postgresResult = $state('');
	let fetchInterpretation = $state('');
	let timeInterpretation = $state('');
	let postgresInterpretation = $state('');

	// --- 新增：Puppeteer 天气助手的状态变量 ---
	let weatherUrl = $state('https://weather.com/weather/today/l/Durham+NC');
	let weatherLoading = $state(false);
	let weatherInterpretLoading = $state(false);
	let weatherError = $state('');
	let weatherInterpretError = $state('');
	let weatherResult = $state('');
	let weatherInterpretation = $state('');

	// --- 基础通信函数 ---
	async function postJson(url, body) {
		const response = await fetch(url, {
			method: 'POST',
			headers: {
				'content-type': 'application/json'
			},
			body: JSON.stringify(body)
		});
		const text = await response.text();
		let parsed = text;

		try {
			parsed = JSON.parse(text);
		} catch {
			// Keep plain text responses as-is.
		}

		if (!response.ok) {
			throw new Error(typeof parsed === 'string' ? parsed : JSON.stringify(parsed, null, 2));
		}

		return parsed;
	}

	async function interpretResult(tool, content) {
		const result = await postJson('/api/interpret', {
			tool,
			content
		});

		return result.content;
	}

	// --- 核心功能：调用 Puppeteer ---
	async function runWeather() {
		weatherLoading = true;
		weatherError = '';
		weatherInterpretError = '';
		weatherResult = '';
		weatherInterpretation = '';

		try {
			// 1. 发送请求给 mcpo 代理，执行网页抓取
			const result = await postJson('/api/mcpo', {
				path: '/puppeteer/puppeteer_navigate',
				body: {
					url: weatherUrl
				}
			});

			const formattedResult = result.content;
			weatherResult = formattedResult;
			weatherInterpretLoading = true;

			try {
				// 2. 将抓取到的脏数据发给本地 LLM 进行解释和穿搭推荐
				weatherInterpretation = await interpretResult('puppeteer', formattedResult);
			} catch (error) {
				weatherInterpretError = error instanceof Error ? error.message : 'Interpretation failed';
			}
		} catch (error) {
			weatherError = error instanceof Error ? error.message : 'Request failed';
		} finally {
			weatherInterpretLoading = false;
			weatherLoading = false;
		}
	}

	// --- 其他老接口的调用函数 ---
	async function runFetch() {
		fetchLoading = true;
		fetchError = '';
		fetchInterpretError = '';
		fetchResult = '';
		fetchInterpretation = '';
		try {
			const result = await postJson('/api/mcpo', {
				path: '/fetch/fetch',
				body: {
					url: fetchUrl,
					max_length: Number(fetchMaxLength)
				}
			});

			const formattedResult = result.content;
			fetchResult = formattedResult;
			fetchInterpretLoading = true;

			try {
				fetchInterpretation = await interpretResult('fetch', formattedResult);
			} catch (error) {
				fetchInterpretError = error instanceof Error ? error.message : 'Interpretation failed';
			}
		} catch (error) {
			fetchError = error instanceof Error ? error.message : 'Request failed';
		} finally {
			fetchInterpretLoading = false;
			fetchLoading = false;
		}
	}

	async function runTime() {
		timeLoading = true;
		timeError = '';
		timeInterpretError = '';
		timeResult = '';
		timeInterpretation = '';

		try {
			const result = await postJson('/api/mcpo', {
				path: '/time/get_current_time',
				body: {
					timezone
				}
			});

			const formattedResult = result.content;
			timeResult = formattedResult;
			timeInterpretLoading = true;

			try {
				timeInterpretation = await interpretResult('time', formattedResult);
			} catch (error) {
				timeInterpretError = error instanceof Error ? error.message : 'Interpretation failed';
			}
		} catch (error) {
			timeError = error instanceof Error ? error.message : 'Request failed';
		} finally {
			timeInterpretLoading = false;
			timeLoading = false;
		}
	}

	async function runPostgres() {
		postgresLoading = true;
		postgresError = '';
		postgresInterpretError = '';
		postgresResult = '';
		postgresInterpretation = '';

		try {
			const result = await postJson('/api/mcpo', {
				path: '/postgres/list_objects',
				body: {
					schema_name: 'public',
					object_type: 'table'
				}
			});

			const formattedResult = result.content;
			postgresResult = formattedResult;
			postgresInterpretLoading = true;

			try {
				postgresInterpretation = await interpretResult('postgres', formattedResult);
			} catch (error) {
				postgresInterpretError = error instanceof Error ? error.message : 'Interpretation failed';
			}
		} catch (error) {
			postgresError = error instanceof Error ? error.message : 'Request failed';
		} finally {
			postgresInterpretLoading = false;
			postgresLoading = false;
		}
	}
</script>

<svelte:head>
	<title>AI Techwear Stylist & MCP Proxy</title>
	<meta
		name="description"
		content="Svelte app leveraging Puppeteer MCP for weather scraping and local LLM styling advice."
	/>
</svelte:head>

<div class="page">
	<h1>AI Tech Stack Explorer</h1>
	<p>
		Connecting local SvelteKit to MCP servers via <code>mcpo</code> (Port 8000) and Ollama for interpretation.
	</p>

	<section class="primary-section">
		<h2>AI Weather & Techwear Stylist (Puppeteer)</h2>
		<p class="endpoint">POST /puppeteer/puppeteer_navigate</p>
		<p>
			<label>
				Target Weather URL
				<input bind:value={weatherUrl} type="url" spellcheck="false" />
			</label>
		</p>
		<p>
			<button disabled={weatherLoading} onclick={runWeather}>
				{weatherLoading ? 'Scraping webpage...' : 'Get Weather & Style'}
			</button>
		</p>
		{#if weatherError}
			<p class="error-text">{weatherError}</p>
		{/if}
		
		<p class="step-title">1. Raw Web Data (Puppeteer Scraping):</p>
		<pre>{weatherResult || 'Raw scraped DOM data will appear here.'}</pre>
		
		<p class="step-title">2. AI Briefing & Style Recommendation (Ollama):</p>
		{#if weatherInterpretError}
			<p class="error-text">{weatherInterpretError}</p>
		{/if}
		<pre class="highlight-pre">{weatherInterpretLoading ? 'AI is analyzing the weather and styling your outfit...' : weatherInterpretation || 'LLM interpretation will appear here.'}</pre>
	</section>

	<section>
		<h2>Fetch</h2>
		<p class="endpoint">POST /fetch/fetch</p>
		<p>
			<label>
				URL
				<input bind:value={fetchUrl} type="url" spellcheck="false" />
			</label>
		</p>
		<p>
			<label>
				Max length
				<input bind:value={fetchMaxLength} min="50" step="50" type="number" />
			</label>
		</p>
		<p>
			<button disabled={fetchLoading} onclick={runFetch}>
				{fetchLoading ? 'Loading...' : 'Run fetch'}
			</button>
		</p>
		{#if fetchError}
			<p class="error-text">{fetchError}</p>
		{/if}
		<pre>{fetchResult || 'Response will appear here.'}</pre>
		<p class="step-title">Ollama interpretation</p>
		{#if fetchInterpretError}
			<p class="error-text">{fetchInterpretError}</p>
		{/if}
		<pre>{fetchInterpretLoading ? 'Interpreting...' : fetchInterpretation || 'Interpretation will appear here.'}</pre>
	</section>

	<section>
		<h2>Time</h2>
		<p class="endpoint">POST /time/get_current_time</p>
		<p>
			<label>
				Timezone
				<input bind:value={timezone} type="text" spellcheck="false" />
			</label>
		</p>
		<p>
			<button disabled={timeLoading} onclick={runTime}>
				{timeLoading ? 'Loading...' : 'Get current time'}
			</button>
		</p>
		{#if timeError}
			<p class="error-text">{timeError}</p>
		{/if}
		<pre>{timeResult || 'Response will appear here.'}</pre>
		<p class="step-title">Ollama interpretation</p>
		{#if timeInterpretError}
			<p class="error-text">{timeInterpretError}</p>
		{/if}
		<pre>{timeInterpretLoading ? 'Interpreting...' : timeInterpretation || 'Interpretation will appear here.'}</pre>
	</section>

	<section>
		<h2>Postgres</h2>
		<p class="endpoint">POST /postgres/list_objects</p>
		<p>Gets all tables from the <code>public</code> schema.</p>
		<p>
			<button disabled={postgresLoading} onclick={runPostgres}>
				{postgresLoading ? 'Loading...' : 'Get tables'}
			</button>
		</p>
		{#if postgresError}
			<p class="error-text">{postgresError}</p>
		{/if}
		<pre>{postgresResult || 'Response will appear here.'}</pre>
		<p class="step-title">Ollama interpretation</p>
		{#if postgresInterpretError}
			<p class="error-text">{postgresInterpretError}</p>
		{/if}
		<pre>{postgresInterpretLoading ? 'Interpreting...' : postgresInterpretation || 'Interpretation will appear here.'}</pre>
	</section>
</div>

<style>
	/* 全局基础设置：低饱和度背景与现代无衬线字体 */
	:global(body) {
		margin: 0;
		background-color: #f4f4f5; /* 低饱和度的极浅锌灰 */
		color: #27272a; /* 深灰偏黑，比纯黑更柔和 */
		font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
		-webkit-font-smoothing: antialiased;
	}

	/* 页面主容器：增加留白，提升呼吸感 */
	.page {
		max-width: 52rem;
		margin: 0 auto;
		padding: 3rem 1.5rem;
	}

	h1 {
		font-weight: 700;
		font-size: 2.25rem;
		letter-spacing: -0.025em;
		margin-bottom: 0.5rem;
		color: #18181b;
	}

	h2 {
		font-weight: 600;
		font-size: 1.25rem;
		margin-top: 0;
		margin-bottom: 0.5rem;
		color: #3f3f46;
	}

	p {
		font-weight: 400;
		line-height: 1.6;
		color: #52525b;
		margin-top: 0.5rem;
	}

	.endpoint {
		font-family: 'ui-monospace', monospace;
		font-size: 0.85rem;
		color: #71717a;
		margin-top: 0;
		margin-bottom: 1.5rem;
		border-bottom: 1px solid #e4e4e7;
		padding-bottom: 0.75rem;
	}

	.step-title {
		font-weight: 500;
		color: #3f3f46;
		margin-top: 1.5rem;
		margin-bottom: 0.5rem;
	}

	.error-text {
		color: #991b1b; /* 降饱和度的暗红色 */
		font-weight: 500;
	}

	/* 卡片式容器：去除了老气阴影，改用极简细边框 */
	section {
		background-color: #ffffff;
		padding: 2rem;
		margin: 1.5rem 0;
		border-radius: 1rem;
		border: 1px solid #e4e4e7;
		box-shadow: 0 1px 2px rgba(0, 0, 0, 0.02);
		transition: border-color 0.2s ease;
	}
	
	section:hover {
		border-color: #d4d4d8;
	}

	/* 核心功能区强调 */
	.primary-section {
		border: 1px solid #d4d4d8;
		box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05), 0 2px 4px -1px rgba(0, 0, 0, 0.03);
	}

	label {
		display: block;
		font-size: 0.9rem;
		font-weight: 500;
		margin-bottom: 0.5rem;
	}

	/* 输入框：柔和的背景与焦点反馈 */
	input {
		display: block;
		width: 100%;
		max-width: 100%;
		margin-top: 0.5rem;
		padding: 0.75rem 1rem;
		font: inherit;
		background-color: #fafafa;
		border: 1px solid #d4d4d8;
		border-radius: 0.5rem;
		box-sizing: border-box;
		transition: all 0.2s ease;
		outline: none;
	}

	input:focus {
		background-color: #ffffff;
		border-color: #a1a1aa;
		box-shadow: 0 0 0 3px rgba(161, 161, 170, 0.1);
	}

	/* 按钮：深沉有质感，拒绝高亮色 */
	button {
		padding: 0.75rem 1.5rem;
		margin: 1rem 0;
		font: inherit;
		font-weight: 500;
		font-size: 0.95rem;
		color: #ffffff;
		background-color: #27272a;
		border: none;
		border-radius: 0.5rem;
		cursor: pointer;
		transition: background-color 0.2s ease, transform 0.1s ease;
	}

	button:hover:enabled {
		background-color: #3f3f46;
	}
	
	button:active:enabled {
		transform: scale(0.98);
	}

	button:disabled {
		background-color: #a1a1aa;
		color: #f4f4f5;
		cursor: not-allowed;
	}

	/* 代码/结果展示区：类似终端的冷静风格 */
	pre {
		padding: 1.25rem;
		background-color: #f4f4f5;
		border: 1px solid #e4e4e7;
		border-radius: 0.5rem;
		overflow: auto;
		white-space: pre-wrap;
		word-break: break-word;
		min-height: 4rem;
		font-family: 'ui-monospace', 'SFMono-Regular', Menlo, Monaco, Consolas, monospace;
		font-size: 0.875rem;
		line-height: 1.6;
		color: #52525b;
	}

	.highlight-pre {
		background-color: #fafafa;
		border-color: #d4d4d8;
		color: #27272a;
	}
</style>