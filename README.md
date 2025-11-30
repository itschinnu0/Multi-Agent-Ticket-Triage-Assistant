# **Multi‑Agent Ticket Triage Assistant**

It is designed to simulate how modern customer‑support teams classify, prioritize, and summarize incoming support messages. Instead of a single chatbot, it uses a small team of specialized agents that collaborate to understand user queries, assess urgency, and prepare both an automatic reply and a concise summary for human support staff. This mirrors real‑world multi‑agent customer‑service setups where different components handle intent detection, sentiment, routing, and escalation.

## **Overview**

The assistant processes plain‑text customer messages. For each message, it predicts what the user is asking about (billing, technical issues, account problems, feedback, or general questions), detects the user’s emotional tone, decides how urgent the case is, and then generates both a user‑facing reply and an internal summary. All interactions are stored in a simple memory module, so recent conversation context is preserved for analysis or debugging.

### **Key components**

**Intent Agent** identifies the high‑level topic of the ticket (billing/refund, billing general, technical issue, account issue, feedback, or general question) using lightweight rule‑based patterns.

**Sentiment Agent** classifies the emotional tone of the message as negative, neutral, or positive based on keywords and simple textual cues.

**Priority Agent** combines intent, sentiment, and urgency phrases (like “urgent”, “asap”, “immediately”) to assign a priority level (low, medium, high, or critical), approximating how support teams triage queues.

**Reply Agent** crafts a short response that adapts to both the detected intent and sentiment, optionally acknowledging frustration and flagging when a ticket is treated as high priority.

**Summary Agent** creates a concise, internal‑only summary that captures intent, sentiment, priority, and a trimmed version of the original message to help human agents quickly understand context.

**Coordinator & Memory** orchestrate all agents in sequence, store the raw messages and generated replies, and expose a single handle_message() entry point for testing the system with multiple sample tickets.

It can be extended to real‑world scenarios by swapping rule‑based logic with ML or LLM calls, connecting to a ticketing system, or integrating escalation hooks that create real support tickets or notify human teams.
