# Industrial Pump CPQ Agent

A Configure-Price-Quote (CPQ) agent for industrial pumps, built with TypeScript, Temporal, and Ollama (Qwen2.5:3b). This agent helps sales representatives and customers configure, price, and generate quotes for industrial pumps based on specific requirements.

## Features

- **AI-Powered Conversational Interface**: Uses Ollama with Qwen2.5:3b for natural language interactions
- **Intelligent Configuration**: Automatically selects the best pump configuration based on technical requirements
- **Validation**: Ensures all configurations meet technical and safety constraints
- **Pricing**: Calculates list and net prices based on configuration
- **BOM Generation**: Creates detailed bill of materials for each quote
- **Temporal Workflows**: Reliable, durable workflow execution

## Prerequisites

- Node.js 16+
- npm or yarn
- Temporal Server (local development)
- **Ollama** with Qwen2.5:3b model

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd cpq-agent
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Install and set up Ollama:
   ```bash
   # Install Ollama from https://ollama.ai
   # Then pull the Qwen2.5:3b model
   ollama pull qwen2.5:3b
   ```

4. Set up environment variables:
   Copy `.env.example` to `.env` and adjust if needed:
   ```bash
   cp .env.example .env
   ```

## Running the Application

### Full System with Temporal Workflow

**Prerequisites:**
- Temporal server running at `100.70.181.115:7233`
- Ollama running at `100.70.181.115:11434` with qwen3:8b model

**Steps:**

1. Start the worker (connects to remote Temporal):
   ```bash
   npm run worker
   ```

2. In a separate terminal, start the AI-powered CPQ Agent:
   ```bash
   npm run start:ai
   ```

### Option 3: Local Development (If you want to run Temporal locally)

**First, install Temporal CLI:**

Windows (PowerShell as Admin):
```bash
winget install temporal.cli
```

Or download from: https://docs.temporal.io/cli

**Then run:**

1. Start Temporal server locally:
   ```bash
   temporal server start-dev
   ```

2. Update code to use localhost (edit `src/worker.ts` and `src/cli/interactive-quote.ts`):
   - Change `100.70.181.115:7233` to `localhost:7233`

3. Start the worker:
   ```bash
   npm run worker
   ```

4. Start the AI agent:
   ```bash
   npm run start:ai
   ```

## Usage

The CPQ Agent will guide you through a series of questions to gather requirements and generate a quote. The process includes:

1. **Customer Information**: Name, company, contact details
2. **Pump Requirements**: Flow rate, head, fluid type, power, environment
3. **Configuration**: Automatic selection of pump family, motor, and components
4. **Validation**: Ensures the configuration meets all constraints
5. **Pricing**: Calculates list and net prices
6. **Quote Generation**: Saves a detailed quote as both JSON and Markdown

## Project Structure

```
cpq-agent/
├── data/                   # Data files (catalog, options, rules)
├── src/
│   ├── activities/         # Temporal activities
│   ├── agent/              # Agent implementation
│   ├── cli/                # Command-line interface
│   ├── data/               # Data loading and processing
│   ├── models/             # TypeScript interfaces and types
│   ├── workflows/          # Temporal workflows
│   ├── worker.ts           # Temporal worker
│   └── index.ts            # Entry point
├── tests/                  # Test files
├── .env                   # Environment variables
├── package.json
└── tsconfig.json
```

## Testing

Run the test suite with:

```bash
npm test
```

## Test Scenarios

The following test scenarios are implemented:

1. **Small, budget pump**: 40 GPM @ 60 ft, 230V 1-phase, budget option
2. **Medium, low maintenance**: 75 GPM @ 100 ft, 460V 3-phase, low maintenance
3. **ATEX environment**: 120 GPM @ 150 ft, 460V 3-phase, ATEX compliant

## License

MIT

## Contributing

Contributions are welcome! Please open an issue or submit a pull request.
