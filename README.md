# Details Chat Agent

An AI-powered agent that categorizes questions and extracts keywords for hotel-related queries.

## Features

- Categorizes questions into: `photos`, `maps`, or `rooms`
- Extracts relevant keywords from user questions
- Interactive CLI interface
- Built with Azure OpenAI Service

## Setup

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Set up Azure OpenAI configuration:**
   Create a `.env` file in the project root with your Azure OpenAI configuration:
   ```bash
   AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
   AZURE_OPENAI_API_KEY=your_api_key_here
   AZURE_OPENAI_DEPLOYMENT_NAME=your_deployment_name_here
   AZURE_OPENAI_API_VERSION=2024-02-15-preview
   ```

3. **Run the application:**
   ```bash
   npm start
   ```

## Usage

### Interactive Mode
```bash
npm start
```

Then ask questions like:
- "show me photos of swimming pool"
- "Do you have maps of sakinaka in this hotel?"
- "Do you have rooms containing balcony in this hotel?"

### Commands
- `test` - Run example tests
- `quit` or `exit` - Exit the application

## Examples

### Example 1
**Input:** "show me photos of swimming pool"
**Output:**
```json
{
  "category": "photos",
  "keywords": ["swimming pool"]
}
```

### Example 2
**Input:** "Do you have maps of sakinaka in this hotel?"
**Output:**
```json
{
  "category": "maps", 
  "keywords": ["sakinaka"]
}
```

### Example 3
**Input:** "Do you have rooms containing balcony in this hotel?"
**Output:**
```json
{
  "category": "rooms",
  "keywords": ["balcony"]
}
```

## Project Structure

```
details-chat/
├── src/
│   ├── agent.js      # AI agent implementation
│   └── index.js      # Main application with CLI
├── package.json      # Dependencies and scripts
├── .env.example      # Environment variables template
└── README.md         # This file
```

## API

### DetailsChatAgent Class

#### `processQuestion(question)`
- **Parameters:** `question` (string) - The user's question
- **Returns:** Promise resolving to `{category: string, keywords: string[]}`
- **Throws:** Error if processing fails

#### `testExamples()`
- Runs predefined test examples
- Useful for validating the agent's performance# raju-guide
