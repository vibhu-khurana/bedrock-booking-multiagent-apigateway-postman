## Multi-Agent Travel Booking System (Amazon Bedrock)

This project demonstrates a multi-agent AI architecture using Amazon Bedrock to help users find accommodations and restaurants through a conversational interface.

The system uses a Supervisor Agent that intelligently routes user requests to specialized agents such as:

## Accommodation Agent

## Restaurant Agent

Each specialized agent calls Lambda action groups to fetch relevant data from datasets.

This architecture demonstrates how agent orchestration works in real-world GenAI applications.

## Architecture Overview

The system follows a Supervisor → Specialized Agents → Action Groups → Data Sources pattern.


## Complete Flow

1. User sends request via API Gateway

2. API Gateway triggers Lambda

3. Lambda invokes the Bedrock Supervisor Agent

4. Supervisor Agent determines user intent

5. Routes request to:

    Accommodation Agent

    Restaurant Agent

6. Agents call Lambda Action Groups

7. Action groups fetch data from CSV datasets

8. Response returned back to the user

## Key Features

Multi-Agent orchestration using Amazon Bedrock

Supervisor agent for intent routing

Modular agent specialization

Lambda Action Groups for tool usage

Data retrieval from structured datasets

REST API access using API Gateway

Conversational interface

## Project Structure

AGENTCORE_MULTIAGENT_BOOKING
│
├── bedrock-invoke-supervisor-agent.py
│   Lambda function that invokes the Bedrock Supervisor Agent
│
├── accommodation-action-group-voalg.py
│   Lambda function used by the Accommodation Agent
│   Reads hotel and Airbnb data
│
├── restaurant-action-group-mlwcy.py
│   Lambda function used by the Restaurant Agent
│   Reads restaurant dataset
│
├── airbnb.csv
│   Sample dataset for Airbnb listings
│
├── hotel.csv
│   Sample dataset for hotels
│
├── restaurant.csv
│   Sample dataset for restaurants
│
├── multi agent arch.png
│   Architecture diagram
│
└── postman output images
    Sample API responses

## Components Used

Component	Purpose
Amazon Bedrock	LLM powered agents
Bedrock Agents	AI agents handling user queries
Lambda	Executes action group logic
API Gateway	Public REST endpoint
CSV datasets	Sample data source

## Agents in the System

### Supervisor Agent

Responsible for:

Understanding user intent

Routing requests to appropriate agent

Example:

User: I want a pet friendly Airbnb in Austin

Supervisor decides:

Route to Accommodation Agent

### Accommodation Agent

Handles:

Hotels

Airbnb listings

Accommodation preferences

Example queries:

Find Airbnb in Austin

Pet friendly hotels

Hotels with pool

Uses:

accommodation-action-group-voalg.py

### Restaurant Agent

Handles:

Restaurant recommendations

Cuisine filtering

Location-based search

Uses:

restaurant-action-group-mlwcy.py
API Endpoint

Example API request:

POST
https://<api-id>.execute-api.<region>.amazonaws.com/get-agents-response

Request body:

{
"text": "I want a pet friendly Airbnb in Austin",
"sessionId": "1022"
}
Example Responses
Greeting

Request

Hi

Response

{
"response": "Hello! How can I assist you today? Are you looking for information about accommodation or restaurants?"
}
Accommodation Request

Request

I want a pet friendly Airbnb in Austin

Response

{
"response": "To confirm, you are looking for a pet friendly Airbnb in Austin, with a preference for a pool and sauna, but those are not required. Is that correct?"
}

## How to Deploy
1 Install Dependencies

Install Python dependencies if needed.

pip install boto3 pandas
2 Create Lambda Functions

Deploy the following scripts as Lambda functions:

bedrock-invoke-supervisor-agent.py
accommodation-action-group-voalg.py
restaurant-action-group-mlwcy.py
3 Create Bedrock Agents

Create the following agents in Amazon Bedrock

Supervisor Agent

Accommodation Agent

Restaurant Agent

Attach the Lambda action groups.

4 Configure API Gateway

Create a POST endpoint:

/get-agents-response

Integrate with Lambda:

bedrock-invoke-supervisor-agent.py
5 Test Using Postman

Example request:

{
"text":"Find pet friendly Airbnb in Austin",
"sessionId":"1022"
}

## Future Improvements

Integrate with real booking APIs

Add vector search using RAG

Store data in DynamoDB or OpenSearch

Add user authentication

Add conversation memory

Add pricing and availability filters

Learning Outcomes

This project demonstrates:

Multi-Agent AI system design

Agent orchestration

Tool usage with Lambda

Bedrock Agent architecture

Building production-like GenAI systems