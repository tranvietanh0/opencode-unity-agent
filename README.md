# Unity OpenCode Agents - Unity Game Development AI Team

**Supercharge OpenCode with a team of specialized Unity AI agents** that work together to build complete game features, optimize performance, and handle any Unity development challenge with expert-level knowledge.

## Important Notice

**This project is experimental and token-intensive.** Unity game development involves complex multi-system interactions. Multi-agent orchestration can consume 10-50k tokens per complex feature. Use with caution and monitor your usage.

## Quick Start

### Prerequisites
- **OpenCode CLI** installed and authenticated
- **Unity 2022.3 LTS or later** (Unity 6000.1+ recommended)
- Active Unity project directory

### 1. Install the Agents

```bash
git clone https://github.com/user/opencode-unity-agent.git
```

#### Option A: Symlink (Recommended - auto-updates)

**macOS/Linux:**
```bash
ln -sf "$(pwd)/opencode-unity-agent/agents" ~/.opencode/agents
```

**Windows (PowerShell):**
```powershell
cmd /c mklink /D "$env:USERPROFILE\.opencode\agents" "$(Get-Location)\opencode-unity-agent\agents"
```

#### Option B: Copy (Static - no auto-updates)
```bash
cp -r opencode-unity-agent/agents ~/.opencode/
```

### 2. Verify Installation
```bash
opencode agent list
# Should show all 35+ Unity agents.
```

### 3. Initialize Your Unity Project
**Navigate** to your **Unity project directory** (where Assets/ folder is) and run:

```bash
opencode --agent unity-team-configurator
```

### 4. Start Building
```bash
opencode --agent unity-tech-lead-orchestrator
# Then describe your task
```

Your Unity AI team will automatically detect your Unity version, render pipeline, and use the right specialists!

## How to Use Agents

### Method 1: Direct agent invocation
```bash
opencode --agent unity-tech-lead-orchestrator
opencode --agent unity-performance-optimizer
opencode --agent unity-mobile-developer
```

### Method 2: In conversation
```bash
opencode
> @unity-gameplay-programmer create player movement with WASD
```

## Meet Your Unity AI Development Team

### Orchestrators (3 agents)
| Agent | Description |
|-------|-------------|
| `unity-tech-lead-orchestrator` | Senior Unity architect who coordinates complex game development tasks |
| `unity-project-analyst` | Unity project analyzer for technology detection and optimization |
| `unity-team-configurator` | AI team setup for Unity projects with automatic stack detection |

### Core Development (6 agents)
| Agent | Description |
|-------|-------------|
| `unity-performance-optimizer` | Performance profiling, optimization, and platform-specific tuning |
| `unity-code-reviewer` | Unity-specific code review with best practices enforcement |
| `unity-build-engineer` | Build pipelines, CI/CD, and multi-platform deployment |
| `unity-qa-engineer` | Automated testing with Unity Test Framework |
| `unity-analytics-engineer` | Game analytics, telemetry, and player behavior tracking |
| `unity-tools-programmer` | Editor tools, workflow automation, and productivity |

### Specialized Experts (28 agents)

#### Gameplay Programming
- `unity-gameplay-programmer` - Core game mechanics and player systems
- `unity-physics-programmer` - Physics simulation, vehicles, and constraints
- `unity-ai-programmer` - AI behavior, pathfinding, and decision systems
- `unity-animation-programmer` - Character animation, Timeline, and IK

#### Graphics & Rendering
- `unity-graphics-programmer` - Rendering optimization and visual effects
- `unity-shader-programmer` - Custom shader development with HLSL
- `unity-technical-artist` - Art pipeline and shader authoring

#### Platform Development
- `unity-mobile-developer` - iOS/Android optimization and features
- `unity-console-developer` - PlayStation, Xbox, Nintendo Switch development
- `unity-web-developer` - WebGL deployment and browser optimization
- `unity-vr-developer` - Virtual reality with XR Toolkit
- `unity-ar-developer` - Augmented reality with AR Foundation

#### Networking & Infrastructure
- `unity-multiplayer-engineer` - Netcode for GameObjects and networking
- `unity-cloud-engineer` - Unity Gaming Services and cloud infrastructure

#### UI & UX
- `unity-ui-developer` - UI Toolkit and uGUI implementation

#### Business & Monetization
- `unity-monetization-specialist` - IAP, ads, and ethical monetization

#### Accessibility & Localization
- `unity-localization-specialist` - Multi-language support and cultural adaptation
- `unity-accessibility-specialist` - Inclusive game design features

#### Audio
- `unity-audio-engineer` - 3D audio, music systems, and optimization

#### Data & Security
- `unity-data-engineer` - Save systems, data persistence, and cloud sync
- `unity-security-engineer` - Anti-cheat, encryption, and security

### Universal
- `game-designer` - Game mechanics, balance, and monetization design

### Quality Assurance
- `code-archaeologist` - Legacy code exploration and documentation
- `code-reviewer` - Comprehensive code quality assessment
- `documentation-specialist` - Technical documentation and guides
- `performance-optimizer` - System-wide performance analysis

## Example Workflows

### Creating a Mobile Game
```bash
opencode --agent unity-tech-lead-orchestrator
> Create a mobile puzzle game with touch controls
# Automatically routes to: unity-mobile-developer, unity-ui-developer, unity-gameplay-programmer
```

### Optimizing Performance
```bash
opencode --agent unity-performance-optimizer
> Analyze and fix framerate issues on mobile
# Deep performance analysis with platform-specific optimizations
```

### Multiplayer Implementation
```bash
opencode --agent unity-multiplayer-engineer
> Add online multiplayer to my racing game
# Complete networking setup with Netcode for GameObjects
```

## Token Usage Guidelines

Unity development workflows can be token-intensive:
- **Simple features**: 5-10k tokens (player movement, UI screens)
- **Complex systems**: 20-40k tokens (multiplayer, save systems)
- **Full features**: 40-80k tokens (complete game mechanics with optimization)

Tips to manage usage:
1. Break large features into smaller tasks
2. Use specific agents directly for focused work
3. Let orchestrators handle only complex multi-system features

## Documentation

- **[Creating Agents](docs/creating-agents.md)** - Guide for creating new Unity agents
- **[Best Practices](docs/best-practices.md)** - Unity development best practices
- **[Example Workflows](docs/example-workflows.md)** - Common Unity development scenarios

## Troubleshooting

### "Agent not found"
- Verify installation path: `ls ~/.opencode/agents`
- Check agent names: `opencode agent list`
- Ensure proper symlink/copy

### "High token usage"
- Use specific agents instead of orchestrators for simple tasks
- Break complex features into smaller chunks
- Monitor usage with OpenCode's stats: `opencode stats`

## License

MIT License - Use freely in personal and commercial projects.

## Acknowledgments

- **OpenCode** for the AI coding assistant
- **Unity Technologies** for the amazing game engine
- **The1Studio** for the original Claude agents inspiration
- The Unity development community

---

**Built for Unity developers using OpenCode**
