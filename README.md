# Lajitha
AutoStream AI Sales Agent
A LangGraph-powered conversational AI agent for AutoStream — a fictional SaaS product offering automated video editing tools for content creators.
Built as part of the ServiceHive / Inflx – Social-to-Lead Agentic Workflow ML Intern assignment.
Features
Capability
Implementation
Intent Classification
LLM-based routing into 4 intent categories
RAG Knowledge Retrieval
Local JSON knowledge base injected into every prompt
Lead Qualification
Step-by-step field collection (name → email → platform)
Tool Execution
mock_lead_capture() called only after all 3 fields are confirmed
State Management
LangGraph StateGraph with typed state persisted across all turns
Project Structure
autostream-agent/
├── main.py                          # CLI entry point
├── requirements.txt
├── README.md
│
├── knowledge_base/
│   └── autostream_kb.json           # RAG data source (pricing, policies, FAQs)
│
├── agent/
│   ├── __init__.py
│   ├── graph.py                     # LangGraph state graph + all nodes
│   └── rag.py                       # Knowledge base loader & context builder
│
└── tools/
    ├── __init__.py
    └── lead_capture.py              # mock_lead_capture() tool
How to Run Locally
1. Clone the repository
git clone https://github.com/<your-username>/autostream-agent.git
cd autostream-agent
2. Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate        # macOS / Linux
# venv\Scripts\activate         # Windows
3. Install dependencies
pip install -r requirements.txt
4. Set your API key
export ANTHROPIC_API_KEY=sk-ant-your-key-here
Or create a .env file in the project root:
ANTHROPIC_API_KEY=sk-ant-your-key-here
5. Run the agent
python main.py
Example Conversation
You: Hi there!
Agent: Hey! Welcome to AutoStream — your go-to platform for automated video editing.
       Whether you're on YouTube, Instagram, or TikTok, we've got you covered.
       Want to know about our plans or pricing?

You: What's the difference between the Basic and Pro plans?
Agent: Great question! Here's a quick comparison:
       • Basic ($29/mo): 10 videos/month, 720p, email support
       • Pro ($79/mo): Unlimited videos, 4K, AI captions, 24/7 support
       Both come with a 7-day free trial — no credit card required.

You: That sounds great, I'd like to try the Pro plan for my YouTube channel.
Agent: Awesome choice! The Pro plan is perfect for serious YouTube creators.
       Let's get you set up — could I get your full name?

You: Alex Johnson
Agent: Nice to meet you, Alex Johnson! What's your email address?

You: alex@example.com
Agent: Got it! Which platform do you primarily post on?

You: YouTube
Agent: You're all set, Alex Johnson! 🎉
       Your details have been captured (Lead ID: LEAD-04821).
       Our team will reach out shortly with your Pro plan trial access.
Architecture Explanation (~200 words)
Why LangGraph?
LangGraph was chosen over AutoGen because the Social-to-Lead workflow is fundamentally a linear state machine with conditional branching — precisely what LangGraph's StateGraph API is designed for. AutoGen excels at multi-agent collaboration, but for a single agent managing a structured conversation flow (greet → inform → qualify → capture), LangGraph provides cleaner control and explicit, auditable state transitions.
How State is Managed
The entire conversation lives in a single AgentState TypedDict that is threaded through every graph node. It holds:
messages — the full conversation history (LangChain HumanMessage / AIMessage objects), accumulated using LangGraph's built-in add_messages reducer. This gives the LLM full context across 5–6+ turns with no extra boilerplate.
intent — re-classified on every user turn by a dedicated classify_intent node, so intent shifts mid-conversation are handled gracefully.
collecting_field — a cursor ("name" → "email" → "platform" → None) that tracks exactly which lead field is being collected, ensuring the mock_lead_capture tool is never triggered prematurely.
lead_* fields — incrementally populated as the user provides their details.
The graph's conditional routing edges read from this state to decide which node runs next, making the flow fully deterministic and easy to test.
WhatsApp Integration via Webhooks
To deploy this agent on WhatsApp, the following architecture would be used:
Architecture
WhatsApp User
     │
     ▼  (message sent)
WhatsApp Cloud API
     │
     ▼  (HTTP POST webhook)
FastAPI / Flask Server  ──── verify webhook signature
     │
     ▼
Session Store (Redis)   ──── retrieve AgentState by wa_id (phone number)
     │
     ▼
LangGraph Agent         ──── invoke graph with restored state
     │
     ▼
Session Store           ──── persist updated AgentState
     │
     ▼
WhatsApp Cloud API      ──── POST /messages → send reply to user
Step-by-Step
Register a Webhook in the Meta for Developers portal pointing to your server URL (e.g. https://yourserver.com/webhook). WhatsApp will send a GET request with a hub.challenge token that your server must echo back to verify ownership.
Receive Messages — every incoming WhatsApp message triggers a POST to your webhook with a JSON payload containing the sender's phone number (wa_id), message text, and message ID.
Session Persistence — use wa_id as the session key. Store the serialised AgentState in Redis (or DynamoDB for serverless). On each webhook call, deserialise the state, append the new user message, invoke the LangGraph graph, and persist the updated state.
Send Reply — after the graph returns, call the WhatsApp Cloud API POST /v18.0/{phone_number_id}/messages with your access token and the agent's reply text.
Security — verify the X-Hub-Signature-256 header on every incoming webhook request to prevent spoofed messages.
Key Libraries
fastapi         # webhook server
redis-py        # session store
httpx           # async calls to WhatsApp Cloud API
python-dotenv   # secret management
Evaluation Checklist
[x] Intent detection (greeting / product inquiry / high intent / other)
[x] RAG from local JSON knowledge base
[x] State preserved across 5–6 turns via LangGraph StateGraph
[x] Lead fields collected incrementally (name → email → platform)
[x] mock_lead_capture() called only after all 3 fields are confirmed
[x] Input validation (email format check before storing)
[x] Clean modular code structure
[x] requirements.txt included
[x] WhatsApp deployment plan documented
License
MIT — built for the ServiceHive ML Intern assignment.
