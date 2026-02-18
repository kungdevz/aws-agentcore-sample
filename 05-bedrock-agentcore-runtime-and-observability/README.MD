# Lab 5: Bedrock AgentCore Runtime for Strands Agents Deployment with Observability

## Overview
In this lab, you will learn how to deploy Strands Agents with Amazon Bedrock AgentCore Runtime, integrating built-in tools and custom functions for comprehensive AI agent capabilities. You'll deploy a Strands Agent with weather and calculator tools to AgentCore Runtime as a managed service, use boto3 with IAM permissions to invoke the deployed agent, understand session management and isolation features, and explore GenAI observability and traceability through CloudWatch integration. By the end of this lab, you'll understand how to transform local Strands Agents into production-ready, cloud-native deployments with enterprise-grade monitoring and debugging capabilities.

## What is Bedrock AgentCore Runtime?
Amazon Bedrock AgentCore Runtime provides a secure, serverless and purpose-built hosting environment for deploying and running AI agents or MCP servers. The AgentCore Runtime handles scaling, session management, security isolation, and infrastructure management, allowing you to focus on building intelligent agent experiences rather than operational complexity.

![agent core runtime diagram](./images/agentcore-runtime-diagram.png)

Bedrock Agentcore Runtime offers the following benefits:

- Framework agnostic Runtime lets you transform any local agent code to cloud-native deployments with a few lines of code no matter the underlying framework. Works seamlessly with popular frameworks like LangGraph, Strands, and CrewAI. You can also leverage it with custom agents that don't use a specific framework.

- Model flexibility Runtime works with any Large Language Model, such as models offered by Amazon Bedrock, Anthropic Claude, Google Gemini, and OpenAI.

- Protocol support Runtime lets agents communicate with other agents and tools via Model Context Protocol (MCP).

- Extended execution time Runtime supports both real-time interactions and long-running workloads up to 8 hours, enabling complex agent reasoning and asynchronous workloads that may involve multi-agent collaboration or extended problem-solving sessions.

- Enhanced payload handling Runtime can process 100MB payloads enabling seamless processing of multiple modalities (text, images, audio, video), with rich media content or large datasets.

- Session isolation In Runtime, each user session runs in a dedicated microVM with isolated CPU, memory, and filesystem resources. This helps create complete separation between user sessions, safeguarding stateful agent reasoning processes and helps prevent cross-session data contamination. After session completion, the entire microVM is terminated and memory is sanitized, delivering deterministic security even when working with non-deterministic AI processes.

- Consumption-based pricing model Runtime implements consumption-based pricing that charges only for resources actually consumed. Unlike allocation-based models that require pre-selecting resources, Runtime dynamically provisions what's needed without requiring right-sizing. The service aligns CPU billing with actual active processing - typically eliminating charges during I/O wait periods when agents are primarily waiting for LLM responses - while continuously maintaining your session state.

- Built-in authentication Runtime, powered by Amazon Bedrock AgentCore Identity, assigns distinct identities to AI agents and seamlessly integrates with your corporate identity provider such as Okta, Microsoft Entra ID, or Amazon Cognito, enabling your end users to authenticate into only the agents they have access to. In addition, Runtime lets outbound authentication flows to securely access third-party services like Slack, Zoom, and GitHub - whether operating on behalf of users or autonomously (using either OAuth or API keys).

- Agent-specific observability Runtime provides specialized built-in tracing that captures agent reasoning steps, tool invocations, and model interactions, providing clear visibility into agent decision-making processes, a critical capability for debugging and auditing AI agent behaviors.

- Unified set of agent-specific capabilities Runtime is delivered through a single, comprehensive SDK that provides streamlined access to the complete Amazon Bedrock AgentCore capabilities including Memory, Tools, and Gateway. This integrated approach eliminates the integration work typically required when building equivalent agent infrastructure from disparate components.

## Supported protocols
The AgentCore Runtime service contract supports two communication protocols:

- HTTP Protocol: Direct REST API endpoints for traditional request/response patterns
- MCP Protocol: Model Context Protocol for tools and agent servers

## HTTP Protocol
Your agent must be deployed as a containerized application meeting these specifications:

- Host: 0.0.0.0
- Port: 8080 - Standard port for HTTP-based agent communication
- Platform: ARM64 container - Required for compatibility with the AgentCore Runtime environment
- Path requirements:
  - /invocations - POST: This is the primary agent interaction endpoint with JSON input and JSON/SSE output.
  - /ping - GET: Verifies that your agent is operational and ready to handle requests

## Inbound authentication
Inbound Auth, powered by Amazon Bedrock AgentCore Identity, controls who can access and invoke your agents or tools in AgentCore Runtime:

### Authentication methods
- AWS IAM (SigV4): Uses AWS credentials for identity verification
- OAuth 2.0: Integrates with external identity providers

### OAuth configuration options

- Discovery URL: Your identity provider's OpenID Connect discovery endpoint
- Allowed Audiences: List of valid audience values your tokens should contain
- Allowed Clients: List of client identifiers that can access this agent

## What is Bedrock AgentCore Observability?

AgentCore Observability helps you trace, debug, and monitor agent performance in production environments. It offers detailed visualizations of each step in the agent workflow, enabling you to inspect an agent's execution path, audit intermediate outputs, and debug performance bottlenecks and failures.

![](./images/agentcore-observability-diagram.png)

AgentCore Observability gives you real-time visibility into agent operational performance through access to dashboards powered by Amazon CloudWatch and telemetry for key metrics such as session count, latency, duration, token usage, and error rates. Rich metadata tagging and filtering simplify issue investigation and quality maintenance at scale. AgentCore emits telemetry data in standardized OpenTelemetry (OTEL)-compatible format, enabling you to easily integrate it with your existing monitoring and observability stack.

When you use agent frameworks like <bold>Strands</bold>, <bold>LangChain</bold>, or <bold>CrewAI</bold> with supported third-party instrumentation libraries, the framework itself comes with built in support for OTEL and GenAI semantic conventions, and it can also be instrumented with an auto-instrumentation package such as opentelemetry-instrument-langchain. It is also possible to send Generative AI semantic conventions telemetry and spans by defining a custom tracer. AgentCore supports use of the following instrumentation libraries in your agent framework:

- OpenInference
- Openllmetry
- OpenLit
- Traceloop
To add ADOT support and enable AgentCore observability, follow the steps in the following procedure.

## Add observability to your AgentCore agent

1. Ensure that your framework is configured to emit traces. For example, in the Strands framework, the tracer object must be configured to instruct Strands to emit Open Telemetry (OTEL) logs.
2. Add the ADOT SDK and boto3 to your agent's dependencies. For Python, add the following to your requirements.txt file:

```
aws-opentelemetry-distro>=0.10.0
boto3
```

Alternatively, you can install the dependencies directly:

```
pip install aws-opentelemetry-distro>=0.10.0 boto3
```

3. Execute your agent code using the OpenTelemetry auto-instrumentation command:

```
opentelemetry-instrument python my_agent.py
```

This auto-instrumentation approach automatically adds the SDK to the Python path. You may already be using this approach as part of your standard OpenTelemetry implementation.

For containerized environment (such as docker) add the following command:

```
CMD ["opentelemetry-instrument", "python", "main.py"]
```

When using ADOT, in order to propagate session id correctly, define the X-Amzn-Bedrock-AgentCore-Runtime-Session-Id in the request header. ADOT then sets the session_id correctly in the downstream headers.

To propoagate a trace ID, invoke the AgentCore runtime with the parameter traceId=<traceId> set.