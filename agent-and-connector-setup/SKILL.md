---
name: agent-and-connector-setup
description: Set up the AI agents a new SalesPortl account needs (customer service, answering or call-routing) and any pre-installed tool connectors, trained on the business's knowledge and left off until onboarding.
version: 0.1.0
tags: [account-build, salesportl, ai-agents, connectors, mcp]
---

## Purpose
Give the business an agent that answers the way it should and routes what it can't handle, and pre-wire the tools it will connect, without buying anything or holding anyone's secrets.

## Use when
- The Build Spec lists an AI agent (customer service, answering, call or department routing, lead qualification) or a pre-installed connector.
- Skip with a reason when the business handles every conversation itself and wants no agent.

## Required inputs
- Approved Build Spec: channels, who answers today, departments or people to route to, what the agent may and may not say.
- Business knowledge available so far (services, hours, area, policies) or placeholders.
- The sub-account id.

## Safety/authority
- Agents stay inactive; `activate_ai_agent` is an owner step after onboarding and review.
- No phone number is bought; numbers are owner tasks.
- Agents quote only the business's own prices and policies, give no legal, medical or financial advice, and hand off complaints, emergencies and anything out of scope.
- Connectors are added without secrets; the owner adds their own API key. Never store a key in a skill, file or message.

## Workflow
1. `get_completion_requirements` with `ai_agent` to ask everything in one round; read existing agents (`list_ai_agents`).
2. **Pick the agent shape from the spec:**
   - Customer service: answers questions, books or captures leads, hands off to a person.
   - Answering or call routing (IVR-style): greets, finds out what the caller needs, routes to the right department or person, takes a message after hours.
   - Lead qualification: asks the business's qualifying questions and moves the contact along the pipeline.
3. **Build:** `install_agent_template` when one fits, else `create_ai_agent`; `create_subagent` for departments when routing needs them; `configure_agent_knowledge` with the business's knowledge (placeholders marked); `configure_inline_tools` only for actions the spec allows; `create_agent_widget` when the site needs chat.
4. `audit_ai_agent_config` and fix what it flags; `verify_artifact` to completion stage.
5. **Connectors:** for each tool the spec says the business uses and the build pre-wires (for example a loyalty or outreach product), add the connector without credentials (`create_assistant_connector` through the sub-account's assistant where the agency connection can't) and add an owner item: get the API key from that tool's account and add it.
6. Owner items for agents: buy or port a number and route it to the agent, review the answers, activate. Fill the Account Guide and Build Manifest.

## Output format
```
- Agent: name → shape → channels → handoff rules → status off (id)
- Knowledge: sources, placeholders left
- Audit result: ...
- Connectors: tool → added without secret → owner item
- Owner items added: ...
```

## Quality checks
- Agent shape matches how the business answers and routes today.
- Handoff rules cover complaints, emergencies and out-of-scope requests.
- No number bought, no secret stored, nothing activated.

## Related skills
account-build-router, automation-buildout, onboarding-project-builder, salesportl-mcp-operator, dgtldash-capability-check
