# Lab 7: Bedrock AgentCore Gateway for Transforming OpenAPI Specification to MCP Server

## Overview
In this lab, you will learn how to use Amazon Bedrock AgentCore Gateway to automatically generate Model Context Protocol (MCP) servers from OpenAPI specifications, enabling seamless integration of external APIs with AI agents. You'll create a Bedrock AgentCore Gateway with authentication, configure OpenAPI-based gateway targets using external API specifications, set up secure credential management for external API access, and deploy and test the gateway with Strands Agents. By the end of this lab, you'll understand how to transform any REST API with OpenAPI documentation into MCP tools without writing custom code, enabling rapid integration of external services with your AI agents.

## What is Bedrock AgentCore Gateway?

Amazon Bedrock AgentCore Gateway provides an easy and secure way for developers to build, deploy, discover, and connect to tools at scale. Gateway supports OpenAPI, Smithy, and Lambda as input types, and provides both comprehensive ingress authentication and egress authentication in a fully-managed service.
![agentcore-gateway-diagram](./images/agentcore-gateway-diagram.png)

Bedrock Agentcore Gateway offers the following benefits:

- **Simplify tool development and integration** Transform existing enterprise resources into agent-ready tools in just a few lines of code. Instead of spending months writing custom integration code and managing infrastructure, developers can focus on building differentiated agent capabilities while Gateway handles the undifferentiated heavy lifting of tool management and security at enterprise scale. Gateway also provides 1-click integration with several popular tools such as Salesforce, Slack, Jira, Asana, and Zendesk.

- **Accelerate agent development through unified access** Enable your agents to discover and use tools through a single, secure endpoint. By combining multiple tool sources—from APIs to Lambda functions—into one unified interface, developers can build and scale agent workflows faster without managing multiple tool connections or reimplementing integrations.

- **Scale with confidence through intelligent tool discovery** As your tool collection grows, help your agents find and use the right tools through contextual search. Built-in semantic search capabilities help agents effectively utilize available tools based on their task context, improving agent performance and reducing development complexity at scale.

- **Comprehensive authentication** Manage both inbound authentication (verifying agent identity) and outbound authentication (connecting to tools) in a single service. Handle OAuth flows, token refresh, and secure credential storage for third-party services.