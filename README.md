
# AI-Powered Restaurant Chatbot using n8n

An intelligent restaurant automation chatbot built using n8n, Google Gemini AI, Telegram Bot API, and Google Sheets.

This project is designed to automate restaurant customer interactions, food ordering, inventory enquiries, and frequently asked questions through an AI-powered conversational assistant.

---

## Technologies Used

![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google-Gemini_AI-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot_API-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google-Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)

---

## Project Overview

The MD Restaurant AI Chatbot is a low-code automation project that allows customers to interact with a restaurant through Telegram.

The chatbot uses Google Gemini AI to understand customer requests, access restaurant information from Google Sheets, and generate conversational responses.

The workflow is designed to reduce manual customer support and simplify restaurant operations.

---

## Key Features

- AI-powered conversational assistant
- Automated Telegram messaging
- Food ordering assistance
- Inventory and stock enquiries
- Frequently asked questions
- Google Sheets integration
- Automated order recording
- Context-aware conversation memory
- Webhook-based message processing
- Low-code workflow automation
- Dynamic AI-generated responses

---

## System Architecture

```mermaid
flowchart TD
    A[Customer on Telegram] --> B[Telegram Trigger]
    B --> C[AI Agent]
    C <--> D[Google Gemini Chat Model]
    C <--> E[Simple Memory]
    C <--> F[FAQ Google Sheet]
    C <--> G[Orders Google Sheet]
    C <--> H[Inventory Google Sheet]
    C --> I[Telegram Send Message]
    I --> A
```

---

## Workflow Components

| Component | Description |
|-----------|-------------|
| Telegram Trigger | Receives incoming customer messages |
| AI Agent | Understands and processes customer requests |
| Google Gemini Chat Model | Generates intelligent responses |
| Simple Memory | Maintains conversation context |
| Get FAQ | Retrieves restaurant information |
| Get Orders | Appends customer orders to Google Sheets |
| Get Inventory | Retrieves available dishes and stock quantities |
| Send a Text Message | Sends AI-generated responses to Telegram |

---

## How It Works

1. The customer sends a message to the Telegram bot.
2. Telegram Trigger receives the message through a webhook.
3. The message is forwarded to the AI Agent.
4. Google Gemini processes the customer request.
5. The AI Agent accesses the appropriate Google Sheets tool when required.
6. Simple Memory maintains the conversation context.
7. The AI Agent generates a response.
8. The Telegram node sends the response back to the customer.

---

## Chatbot Capabilities

### 1. Customer Assistance

The chatbot welcomes customers and provides available service options.

### 2. Food Ordering

Customers can request food items and quantities. The workflow is designed to check availability and record confirmed orders in Google Sheets.

### 3. Inventory Management

Customers can enquire about available food items and stock quantities.

Example inventory response:

| Food Item | Available Quantity |
|-----------|-------------------:|
| Veg Thali | 10 |
| Chicken Thali | 15 |
| Mutton Thali | 12 |
| Fish Curry Meal | 8 |
| Egg Curry Meal | 20 |

These quantities represent a sample chatbot response and may change according to the inventory data.

### 4. FAQ Assistance

The chatbot is designed to answer common restaurant-related questions, including:

- Opening hours
- Menu information
- Restaurant location
- Food availability
- Ordering information

### 5. Conversation Memory

Simple Memory helps the chatbot maintain context during customer interactions.

---

## Project Structure

```text
AI-Restaurant-Chatbot-n8n/
│
├── restaurant-chatbot.json
├── README.md
│
└── screenshots/
    ├── workflow.png
    ├── telegram-chat.png
    ├── successful-execution.png
    └── inventory.png
```

---

## Installation and Setup

### Prerequisites

- n8n account or self-hosted n8n instance
- Telegram account
- Telegram Bot API token
- Google Gemini API key
- Google Sheets account
- Internet connection

### Step 1: Clone the Repository

```bash
git clone https://github.com/MDMuneerAhmed-creator/AI-Restaurant-Chatbot-n8n.git
```

### Step 2: Import the Workflow

1. Open n8n.
2. Create a new workflow.
3. Select Import from File.
4. Upload restaurant-chatbot.json.

### Step 3: Configure Telegram

1. Open Telegram.
2. Search for BotFather.
3. Send the /newbot command.
4. Create a new Telegram bot.
5. Copy the generated bot token.
6. Create Telegram credentials in n8n.
7. Connect the credentials to both Telegram nodes.

### Step 4: Configure Google Gemini

1. Visit https://aistudio.google.com/
2. Generate a Gemini API key.
3. Open the Google Gemini Chat Model node.
4. Configure your API credentials.
5. Select an available Gemini model that supports tool calling.

### Step 5: Configure Google Sheets

Create a Google spreadsheet with three sheets:

- FAQ
- Orders
- Inventory

Connect each sheet to its corresponding Google Sheets node.

Suggested spreadsheet columns:

**FAQ**

| Question | Answer |
|----------|--------|

**Orders**

| Order ID | Customer Name | Food Item | Quantity | Status |
|----------|---------------|-----------|----------|--------|

**Inventory**

| Food Item | Price | Available Quantity |
|-----------|-------|--------------------|

Adjust the node mappings according to your spreadsheet columns.

### Step 6: Configure AI Agent

Set Source for Prompt to Define Below.

User Message Expression:

```javascript
{{ $json.message.text }}
```

### Step 7: Configure Simple Memory

Set Session ID to Define Below.

Session Key:

```javascript
{{ $('Telegram Trigger').first().json.message.chat.id.toString() }}
```

Context Window Length:

```text
10
```

### Step 8: Configure Telegram Send Message

Chat ID:

```javascript
{{ $('Telegram Trigger').first().json.message.chat.id }}
```

Text:

```javascript
{{ $json.output }}
```

### Step 9: Publish the Workflow

1. Save the workflow.
2. Click Publish.
3. Open your Telegram bot.
4. Send a message to test the chatbot.
5. Monitor the workflow through the Executions tab.

Avoid manually testing the Telegram Trigger while the production workflow is active, as Telegram supports only one webhook per bot.

---

## Project Screenshots

### Complete n8n Workflow

![Workflow](screenshots/workflow.png)

### Telegram Chatbot

![Telegram Chat](screenshots/telegram-chat.png)

### Successful Workflow Execution

![Execution](screenshots/successful-execution.png)

### Inventory Response

![Inventory](screenshots/inventory.png)

---

## Challenges and Solutions

| Challenge | Solution |
|-----------|----------|
| Gemini API quota exceeded | Use an available model with remaining quota or configure billing |
| Telegram webhook conflicts | Stop manual testing and republish the workflow |
| Undefined user message | Map Telegram message.text to the AI Agent |
| Missing Chat ID | Retrieve the Chat ID from Telegram Trigger |
| Conversation context | Configure Simple Memory with a unique chat session ID |
| Slow AI responses | Use an appropriate model and optimize prompts |

---

## Learning Outcomes

Through this project, I gained practical experience in:

- Artificial Intelligence
- Generative AI integration
- AI Agent development
- Workflow automation
- API integration
- Webhook configuration
- Prompt engineering
- Conversational AI
- Google Sheets automation
- Low-code development
- Debugging and troubleshooting
- API rate-limit management

---

## Future Enhancements

- WhatsApp integration
- Instagram messaging integration
- Website chatbot integration
- Voice-based food ordering
- Online payment integration
- Automated order tracking
- Real-time inventory updates
- Restaurant analytics dashboard
- Multilingual customer assistance
- Human support escalation
- Persistent database integration
- AI model fallback and error handling

---

## Security

- Never expose API keys or Telegram bot tokens.
- Store credentials securely inside n8n.
- Remove pinned customer data before exporting workflows.
- Do not publish private spreadsheet identifiers.
- Revoke and replace any exposed credentials.
- Validate customer inputs before recording orders.

---

## Project Status

- [x] Telegram bot integration
- [x] Google Gemini AI integration
- [x] AI Agent configuration
- [x] Simple Memory configuration
- [x] Telegram response generation
- [x] Inventory response demonstration
- [x] Workflow publishing
- [ ] Complete FAQ validation
- [ ] Complete order recording validation
- [ ] Reliable continuous automatic operation
- [ ] Production deployment testing

---

## Author

**Mohammad Muneer Ahmed**

B.Tech Student | AI Enthusiast | Automation Developer

---

## Acknowledgements

- n8n
- Google Gemini AI
- Telegram Bot API
- Google Sheets

---

## Conclusion

The AI-Powered Restaurant Chatbot demonstrates how generative AI, workflow automation, and messaging platforms can be combined to build intelligent business automation solutions.

This project explores the practical application of AI agents in restaurant customer support, inventory enquiries, and food ordering.

---

If you find this project useful, consider giving this repository a star.
