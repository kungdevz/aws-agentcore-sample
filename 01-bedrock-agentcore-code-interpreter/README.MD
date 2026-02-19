# Lab 1: Code Interpreter Integration.

## Objective

Learn how to integrate Strands Agents with Bedrock AgentCore Code Interpreter for dynamic code execution capabilities.

## What is Bedrock AgentCore Code Interpreter?

- The AgentCore Code Interpreter is a capability that allows AI agents to write, execute, and debug code securely in sandbox environments. It provides a bridge between natural language understanding and computational execution, enabling agents to manipulate data and perform calculations programmatically.
- The AgentCore Code Interpreter runs in a containerized environment within Amazon Bedrock AgentCore, ensuring that code execution remains isolated and secure.

![bedrock-agentcore-code-interpreter](./images/agentcore-code-interpreter-diagram.png)

The AgentCore Code Interpreter enhances agent development in the following ways:

- Execute code securely: Develop agents that can perform complex workflows and data analysis in isolated sandbox environments, while accessing internal data sources without exposing sensitive data or compromising security.
- Multiple programming languages: The Code Interpreter supports various programming languages including Python, JavaScript, and TypeScript, making it versatile for different use cases.
- Monitoring and large-scale data processing: Track and troubleshoot code execution. When working with large datasets, you can easily reference files stored in Amazon S3, enabling efficient processing of gigabyte-scale data without API limitations.
- Ease of use: Use a fully managed default mode with pre-built execution runtimes that support popular programming languages with common libraries pre-installed.
- Extends problem-solving capabilities: Allows agents to solve computational problems that are difficult to address through reasoning alone and enables precise mathematical calculations and data processing at scale.
- Long execution duration support: The Code Interpreter tool provides support for a default execution time of 15 minutes, which can be extended for up to eight hours.
- Handles structured data: Processes CSV, Excel, JSON, and other data formats, and performs data cleaning, and analysis.
- Enables complex workflows: Allows multi-step problem solving that combines reasoning with computation and facilitates iterative development and debugging.

## Introduction

In this lab, you will learn how to integrate Strands Agents with Amazon Bedrock AgentCore Code Interpreter to create AI agents capable of executing Python code dynamically and safely within the managed code interpreter environment. You'll start by testing the default sandboxed Code Interpreter for basic mathematical operations, then create a custom Code Interpreter with public network access to perform advanced tasks like stock price retrieval using external APIs.
