# LiveKit Agents Framework

## Project Overview

LiveKit Agents is a Python framework for building realtime, programmable AI participants that run on servers. It enables developers to create conversational, multi-modal voice agents that can see, hear, and understand.

### What This Repository Contains

This is a **monorepo** with the following structure:

```
agents/
├── livekit-agents/          # Core framework library
│   └── livekit/agents/      # Main package
│       ├── llm/             # LLM abstractions and implementations
│       ├── stt/             # Speech-to-text interfaces
│       ├── tts/             # Text-to-speech interfaces
│       ├── vad.py           # Voice Activity Detection
│       ├── worker.py        # Job scheduling and worker management
│       ├── job.py           # Job context and handling
│       ├── cli/             # CLI tools for running agents
│       ├── telemetry/       # OpenTelemetry integration
│       └── metrics/         # Metrics collection
│
├── livekit-plugins/         # 40+ provider plugins
│   ├── livekit-plugins-openai/
│   ├── livekit-plugins-anthropic/
│   ├── livekit-plugins-deepgram/
│   ├── livekit-plugins-elevenlabs/
│   ├── livekit-plugins-google/
│   └── ...                  # Many more AI service integrations
│
├── examples/                # Working examples and demos
│   ├── voice_agents/        # Voice agent examples
│   ├── avatar_agents/       # Video avatar integrations
│   └── other/               # Text-only, transcription, etc.
│
└── tests/                   # Test suite
```

## Core Concepts

### Key Components

1. **Agent**: An LLM-based application with defined instructions and tools
   - Can have multiple agents that hand off to each other
   - Supports function calling/tools for extended capabilities
   - Lifecycle hooks: `on_enter()`, `on_exit()`

2. **AgentSession**: Container managing agent interactions with end users
   - Configures STT, LLM, TTS, and VAD
   - Manages conversation state and user data
   - Handles audio/video streaming via WebRTC

3. **Worker**: Main process that coordinates job scheduling
   - Connects to LiveKit server
   - Launches agents for user sessions
   - Manages resource allocation

4. **JobContext**: Entry point for interactive sessions
   - Similar to request handler in web servers
   - Provides access to LiveKit room and participants

### Technology Stack

- **Language**: Python 3.9+ with full type hints
- **Package Manager**: UV (monorepo workspace management)
- **Type Checking**: MyPy with strict mode
- **Linting**: Ruff
- **Testing**: Pytest with asyncio support
- **Data Validation**: Pydantic v2
- **Observability**: OpenTelemetry (traces, metrics)
- **Metrics**: Prometheus client
- **Media**: WebRTC via LiveKit server

## Development Workflow

### Running Examples

```bash
# Terminal testing mode (local audio I/O)
python examples/voice_agents/basic_agent.py console

# Development mode (with hot reload)
python examples/voice_agents/basic_agent.py dev

# Production mode
python examples/voice_agents/basic_agent.py start
```

### Environment Variables

Most examples require API keys:
- `LIVEKIT_URL` - LiveKit server URL
- `LIVEKIT_API_KEY` - API key for LiveKit
- `LIVEKIT_API_SECRET` - API secret for LiveKit
- Provider-specific keys (e.g., `OPENAI_API_KEY`, `DEEPGRAM_API_KEY`, `ELEVEN_API_KEY`)

### Testing

```bash
# Run tests
pytest

# With specific markers
pytest -m asyncio

# Test a specific file
pytest tests/test_specific.py
```

The framework includes native test integration with:
- Automated agent testing
- LLM-based judges for response quality
- Event expectation chains

## Plugin Architecture

Each plugin in `livekit-plugins/` provides integrations for:
- **STT**: Speech-to-text (Deepgram, AssemblyAI, Google, Azure, etc.)
- **LLM**: Language models (OpenAI, Anthropic, Google, Groq, etc.)
- **TTS**: Text-to-speech (ElevenLabs, Cartesia, OpenAI, PlayAI, etc.)
- **Realtime APIs**: Direct streaming (OpenAI Realtime, Google Live, etc.)
- **Avatars**: Video avatars (Tavus, Bithuman, Bey, Simli, etc.)
- **Tools**: MCP support, LangChain integration, turn detection

### Common Plugin Pattern

```python
from livekit.plugins import openai, deepgram, elevenlabs, silero

session = AgentSession(
    vad=silero.VAD.load(),          # Voice Activity Detection
    stt=deepgram.STT(model="nova-3"),  # Speech-to-Text
    llm=openai.LLM(model="gpt-4o"),    # Language Model
    tts=elevenlabs.TTS(voice="...")     # Text-to-Speech
)
```

## Important Development Notes

### Code Quality Standards

- **Type hints**: Required for all public APIs (MyPy strict mode)
- **Docstrings**: Google-style docstrings
- **Line length**: 100 characters (Ruff enforced)
- **Import sorting**: isort with `livekit` as first-party

### Testing Considerations

- All async tests use `pytest-asyncio`
- Tests should not depend on examples directory
- Use `asyncio_mode = "auto"` (configured in pyproject.toml)

### Common Patterns

1. **Function Tools**: Decorate functions with `@function_tool` to expose them to agents
2. **Agent Handoffs**: Return a new agent from a function tool to transfer conversation
3. **Structured Output**: Use Pydantic models for structured LLM responses
4. **Context Data**: Use `RunContext.userdata` to share state across function calls

### Architecture Decisions

- **WebRTC**: All media transport uses LiveKit's WebRTC infrastructure
- **Async-first**: Entire framework is async/await based
- **Plugin isolation**: Each plugin is a separate package with its own dependencies
- **Workspace**: UV workspace manages inter-dependencies between packages

## Key Features to Know About

1. **Multi-agent handoffs**: Agents can transfer conversations to specialized agents
2. **Semantic turn detection**: Transformer model detects when users finish speaking
3. **MCP support**: Native Model Context Protocol integration (Python 3.10+)
4. **Telephony**: Integration with LiveKit's SIP stack for phone calls
5. **RPCs and Data APIs**: Exchange data with clients beyond audio/video
6. **Built-in testing**: Framework for testing agents with judges
7. **Hot reload**: Development mode watches for file changes
8. **Multiple deployment modes**: Console, dev, and production modes

## External Resources

- **Documentation**: https://docs.livekit.io/agents/
- **Agent Playground**: https://agents-playground.livekit.io/
- **LiveKit Cloud**: https://livekit.io/cloud
- **Community**: LiveKit Slack (https://livekit.io/join-slack)
- **JS/TS Version**: https://github.com/livekit/agents-js

## Contributing

The project is under active development. See CONTRIBUTING.md for:
- Code of conduct
- Development setup
- PR guidelines
- Release process

## Recent Changes

Check git log for recent commits. Notable recent fixes:
- Fixed pyav version lock for Python 3.9
- Updated Cartesia version
- AWS realtime dependency fixes
- Deepgram timeout error handling improvements
