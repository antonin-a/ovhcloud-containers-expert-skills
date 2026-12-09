# OVHcloud Containers Expert Skills

AI-powered knowledge base and skills for OVHcloud Container Services (MKS, MPR, MRS). Plug into Claude, ChatGPT, Gemini, or any LLM to get expert-level support on architecture, troubleshooting, plans, limits, and roadmap.

## Products covered

| Product | Description | Knowledge base |
|---------|-------------|---------------|
| **MKS** | Managed Kubernetes Service | Architecture, Free/Standard plans, CNI (Canal/Cilium), storage, networking, troubleshooting |
| **MPR** | Managed Private Registry | Harbor-based registry, S/M/L plans, robot accounts, replication, vulnerability scanning |
| **MRS** | Managed Rancher Service | Multi-cluster management, OVHcloud Edition/Standard plans, Fleet GitOps, monitoring |

Each knowledge base also includes the product's **public roadmap** from [github.com/ovh/public-cloud-roadmap](https://github.com/ovh/public-cloud-roadmap).

## Quick start

You only need two files to get started:

| File | Description |
|------|-------------|
| [`system-prompt.md`](system-prompt.md) | Instructions for the AI assistant (how to behave, respond, and search for information) |
| [`knowledge-full.md`](knowledge-full.md) | Complete knowledge base - MKS + MPR + MRS combined (~20K tokens) |

## How to use

### Claude.ai Projects

1. Go to [claude.ai](https://claude.ai) and click **Projects** in the left sidebar
2. Click **Create Project**, name it "OVHcloud Containers Expert"
3. In the project settings, find **Project Knowledge**
4. Click **Add content** and upload these two files:
   - `system-prompt.md`
   - `knowledge-full.md`
5. Open a conversation inside the project and start asking questions
6. To share with your team: click **Share** on the project and copy the link (team members need a Claude account)

### ChatGPT Custom GPT

1. Go to [chatgpt.com](https://chatgpt.com) and click your profile icon > **My GPTs** > **Create a GPT**
2. In the **Configure** tab:
   - **Name**: "OVHcloud Containers Expert"
   - **Description**: "Expert support for OVHcloud MKS, MPR, and MRS"
   - **Instructions**: copy-paste the full content of `system-prompt.md`
   - **Knowledge**: click **Upload files** and add `knowledge-full.md`
   - **Capabilities**: enable **Web Browsing** (allows the GPT to fetch live documentation when needed)
3. Click **Save** > choose **Anyone with the link**
4. Share the GPT link with your team (team members need a ChatGPT Plus or Team account)

### Google Gemini

1. Go to [gemini.google.com](https://gemini.google.com) and click **Gems** in the left sidebar
2. Click **New Gem**
3. **Name**: "OVHcloud Containers Expert"
4. **Instructions**: copy-paste the full content of `system-prompt.md`
5. In the conversation with the Gem, paste the full content of `knowledge-full.md` as your first message and say: "This is your knowledge base. Acknowledge it and wait for my questions."
6. Start asking questions in the same conversation

Note: Gems do not support file uploads as persistent knowledge. You need to re-paste `knowledge-full.md` for each new conversation, or use the API instead.

### Claude Code

Clone this repo and add the knowledge base as a Claude Code skill:

```bash
# Clone the repo
git clone https://github.com/YOUR_ORG/ovhcloud-containers-expert-skills.git

# Option 1: Copy as a skill file
mkdir -p .claude/skills
cat ovhcloud-containers-expert-skills/system-prompt.md > .claude/skills/containers-support.md
echo "" >> .claude/skills/containers-support.md
cat ovhcloud-containers-expert-skills/knowledge-full.md >> .claude/skills/containers-support.md

# Option 2: Reference in your CLAUDE.md
echo "For OVHcloud Container Services questions, read /path/to/ovhcloud-containers-expert-skills/system-prompt.md and /path/to/ovhcloud-containers-expert-skills/knowledge-full.md" >> CLAUDE.md
```

### API integration

Load both files as the system message. The knowledge base is small enough (~20K tokens) to fit in a single system prompt.

**Claude API (Python):**

```python
import anthropic

client = anthropic.Anthropic()  # uses ANTHROPIC_API_KEY env var

with open("system-prompt.md") as f:
    system_prompt = f.read()
with open("knowledge-full.md") as f:
    knowledge = f.read()

response = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=4096,
    system=system_prompt + "\n\n" + knowledge,
    messages=[
        {"role": "user", "content": "How do I configure Harbor replication between two MPR instances?"}
    ]
)
print(response.content[0].text)
```

**OpenAI API (Python):**

```python
from openai import OpenAI

client = OpenAI()  # uses OPENAI_API_KEY env var

with open("system-prompt.md") as f:
    system_prompt = f.read()
with open("knowledge-full.md") as f:
    knowledge = f.read()

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[
        {"role": "system", "content": system_prompt + "\n\n" + knowledge},
        {"role": "user", "content": "What are the limits of the MKS Free plan?"}
    ]
)
print(response.choices[0].message.content)
```

### Slack bot

Build a simple Slack bot that loads the knowledge base at startup:

1. Create a Slack App at [api.slack.com/apps](https://api.slack.com/apps) with **Socket Mode** enabled
2. Add the **chat:write** and **app_mentions:read** bot scopes
3. Install to your workspace
4. Use any LLM API as the backend:

```python
# Minimal Slack bot example (using slack_bolt + Claude)
from slack_bolt import App
from slack_bolt.adapter.socket_mode import SocketModeHandler
import anthropic

app = App(token="xoxb-your-bot-token")
claude = anthropic.Anthropic()

# Load knowledge base once at startup
with open("system-prompt.md") as f:
    system_prompt = f.read()
with open("knowledge-full.md") as f:
    knowledge = f.read()
system_context = system_prompt + "\n\n" + knowledge

@app.event("app_mention")
def handle_mention(event, say):
    question = event["text"]
    response = claude.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=4096,
        system=system_context,
        messages=[{"role": "user", "content": question}]
    )
    say(response.content[0].text)

SocketModeHandler(app, "xapp-your-app-token").start()
```

5. Mention the bot in any channel: `@containers-expert How do I resize an MKS load balancer?`

## What it can answer

- **Architecture**: "How does the MKS control plane work?", "What CNI does the Standard plan use?"
- **Plans and limits**: "What's the max nodes on Free plan?", "What's included in MPR plan M?"
- **Troubleshooting**: "My pods are in ImagePullBackOff with MPR", "etcd quota exceeded on MKS"
- **Configuration**: "How to set up Harbor replication?", "How to create a cluster from Rancher?"
- **Roadmap**: "Is custom domain planned for MPR?", "What's the status of Karpenter support on MKS?"
- **Comparison**: "What's the difference between MKS Free and Standard?", "MRS OVHcloud Edition vs Standard?"

The assistant responds in the same language as the question (French, English, etc.).

## Knowledge base size

| File | Tokens | Compatible with |
|------|--------|-----------------|
| `mks/knowledge.md` | ~8,500 | All LLMs |
| `mpr/knowledge.md` | ~5,800 | All LLMs |
| `mrs/knowledge.md` | ~5,900 | All LLMs |
| `knowledge-full.md` | ~20,000 | All LLMs (fits easily in any context window) |

## Data sources

All content is sourced exclusively from publicly available documentation:

- [OVHcloud documentation](https://docs.ovhcloud.com) and its [GitHub repo](https://github.com/ovh/ovhcloud-docs) (official documentation)
- [OVHcloud Public Cloud Roadmap](https://github.com/ovh/public-cloud-roadmap) (public feature requests)
- [OVHcloud product pages](https://www.ovhcloud.com/en/public-cloud/) (pricing and plans)

## License

MIT
