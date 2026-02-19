# Lab 0: Getting Started with Strands Agents.

## Objective 
Introduction to Strands Agents framework and basic agent creation.

## What is Bedrock AgentCore Browser?
The Amazon Bedrock AgentCore Browser provides a secure, isolated browser environment that allows you to interact with web applications while minimizing potential risks to your system. It runs in a containerized environment within AgentCore, and isolates web activity from your local system.

![agentcore browser diagram](images/agentcore-browser-diagram.png)

Remote browsers provide the following capabilities for agent development:

- Web interaction capabilities for navigating websites, filling forms, clicking buttons, and parsing dynamic content
- Serverless browser infrastructure that automatically scales without infrastructure overhead
- Visual understanding through screenshots that allow agents to interpret websites as humans do
- Human intervention with live interactive view capabilities
- Isolation and security by running web interactions for each session in a separate environment
- Complex web application navigation for interfaces that require browser capabilities
- Security through session isolation and audit capabilities
- Observability with real-time visibility and recorded history of browser interactions
- Remote browsers bridge the gap between AI agents and the human web, allowing agents to interact with websites designed for human users rather than being limited to APIs or static content.

## Common Use Cases
With the AgentCore Browser, you can:

- Test web applications in a secure environment
- Access online resources and services
- Perform web-based tasks and workflows
- Interact with web interfaces
- Capture screenshots and record browser sessions
- Build AI agents that can navigate the web
- Automate form submissions and data entry
- Extract information from websites
- Perform e-commerce transactions
- Monitor website changes and updates

## Introduction

In this lab, you will learn how to integrate Strands Agents with Amazon Bedrock AgentCore Browser to create AI agents capable of web automation and interaction. You'll start by exploring direct browser session access using Playwright to navigate websites and capture screenshots. Then you'll build a Strands Agent that can autonomously navigate web pages, click elements, extract content, and summarize information from websites like AWS Builder Center. Through hands-on examples, you'll understand how AgentCore Browser enables secure, managed web automation for AI agents.
