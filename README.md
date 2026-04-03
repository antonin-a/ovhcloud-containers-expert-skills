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

1. Create a new Project in [claude.ai](https://claude.ai)
2. In **Project Knowledge**, upload `system-prompt.md` and `knowledge-full.md`
3. Start asking questions

### ChatGPT Custom GPT

1. Go to **Explore GPTs** > **Create**
2. Paste the content of `system-prompt.md` into **Instructions**
3. Upload `knowledge-full.md` in **Knowledge**
4. Name it "OVHcloud Containers Expert"
5. Publish as **"Anyone with the link"** to share with your team

### Google Gemini

1. Open a Gemini conversation
2. Paste the content of `system-prompt.md` as first message
3. Paste the content of `knowledge-full.md` as second message
4. Start asking questions

### Claude Code

Install the skill by adding the plugin to your Claude Code configuration. The `containers-support` skill will be automatically available.

### API integration (Claude, OpenAI, Mistral, etc.)

Load both files as the system message:

```python
# Claude API
import anthropic

client = anthropic.Anthropic()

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
```

```python
# OpenAI API
from openai import OpenAI

client = OpenAI()

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[
        {"role": "system", "content": system_prompt + "\n\n" + knowledge},
        {"role": "user", "content": "What are the limits of the MKS Free plan?"}
    ]
)
```

### Slack / Teams bot

1. Use any LLM API (Claude, OpenAI, Mistral, etc.)
2. Load `system-prompt.md` + `knowledge-full.md` as the system message at startup
3. Forward user messages and return the LLM response

## What it can answer

- **Architecture**: "How does the MKS control plane work?", "What CNI does the Standard plan use?"
- **Plans and limits**: "What's the max nodes on Free plan?", "What's included in MPR plan M?"
- **Troubleshooting**: "My pods are in ImagePullBackOff with MPR", "etcd quota exceeded on MKS"
- **Configuration**: "How to set up Harbor replication?", "How to create a cluster from Rancher?"
- **Roadmap**: "Is custom domain planned for MPR?", "What's the status of Karpenter support on MKS?"
- **Comparison**: "What's the difference between MKS Free and Standard?", "MRS OVHcloud Edition vs Standard?"

The assistant responds in the same language as the question (French, English, etc.).
