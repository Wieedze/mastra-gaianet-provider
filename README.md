# mastra-gaianet-provider

GaiaNet provider for [Mastra](https://mastra.ai) AI framework. Connect your Mastra agents to decentralized GaiaNet LLM nodes.

## Installation

```bash
npm install mastra-gaianet-provider
```

## Usage

```typescript
import { Agent } from '@mastra/core/agent';
import { gaianet, GAIANET_DEFAULT_MODEL } from 'mastra-gaianet-provider';

const myAgent = new Agent({
  name: 'My Agent',
  instructions: 'You are a helpful assistant.',
  model: gaianet.chatModel(GAIANET_DEFAULT_MODEL),
});
```

## Configuration

Set environment variables or pass config directly:

```typescript
import { createGaiaNetProvider } from 'mastra-gaianet-provider';

const customGaianet = createGaiaNetProvider({
  nodeUrl: 'https://your-node.gaia.domains/',
  apiKey: 'optional-api-key',
});

// Use with agent
const agent = new Agent({
  model: customGaianet.chatModel('Qwen2.5-14B-Instruct-Q5_K_M'),
});
```

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `GAIANET_NODE_URL` | Your GaiaNet node URL | `https://llama.us.gaianet.network` |
| `GAIANET_API_KEY` | Optional API key | - |
| `GAIANET_MODEL` | Default model name | `llama` |
| `GAIANET_TEXT_MODEL_SMALL` | Small model for text | Uses `GAIANET_MODEL` |
| `GAIANET_TEXT_MODEL_LARGE` | Large model for text | Uses `GAIANET_MODEL` |
| `GAIANET_EMBEDDING_MODEL` | Embedding model name | `Nomic-embed-text-v1.5` |

## Exported Constants

```typescript
import {
  gaianet,                    // Default provider instance
  GAIANET_DEFAULT_MODEL,      // Default model name
  GAIANET_TEXT_MODEL_SMALL,   // Small model name
  GAIANET_TEXT_MODEL_LARGE,   // Large model name
  GAIANET_EMBEDDING_MODEL,    // Embedding model name
  createGaiaNetProvider,      // Factory function
} from 'mastra-gaianet-provider';
```

## Note on Tool Support

GaiaNet nodes using `chatml` prompt template don't support tool calls. For tool support, you need a node configured with `chatml-tool` or `mistral-tool` template.

## License

MIT
