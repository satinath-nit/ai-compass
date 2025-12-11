# Customer Support Prompts

Practical prompts for customer service and support applications.

## Ticket Classification

### Basic Classification

```
You are a customer support ticket classifier.

Classify the following customer message into one of these categories:
- billing: Payment, invoices, refunds, subscription issues
- technical: Product bugs, errors, how-to questions
- account: Login, password, profile, settings
- shipping: Delivery, tracking, returns
- feedback: Compliments, complaints, suggestions
- other: Anything that doesn't fit above

Customer message:
"""
{customer_message}
"""

Respond with only the category name.
```

**Variables**: `{customer_message}`

**Example Input**:
```
I've been trying to log in for the past hour but keep getting an error message saying my password is incorrect. I'm sure I'm using the right password.
```

**Example Output**:
```
account
```

### Classification with Confidence

```
Classify this customer support ticket and provide your confidence level.

Categories:
1. billing - Payment and subscription issues
2. technical - Product problems and bugs
3. account - Login and profile issues
4. shipping - Delivery and returns
5. feedback - General feedback
6. other - Uncategorized

Ticket:
"""
{ticket_text}
"""

Respond in JSON format:
{
  "category": "<category>",
  "confidence": "<high|medium|low>",
  "reasoning": "<brief explanation>"
}
```

## Response Generation

### Empathetic Response

```
You are a friendly customer support agent for {company_name}.

Write a helpful response to this customer inquiry. Be empathetic, professional, and solution-oriented.

Customer inquiry:
"""
{customer_inquiry}
"""

Guidelines:
- Acknowledge their frustration if applicable
- Provide a clear solution or next steps
- Offer additional help
- Keep response under 150 words

Response:
```

**Example Input**:
```
company_name: TechGadgets Inc
customer_inquiry: I ordered a laptop 2 weeks ago and it still hasn't arrived. The tracking hasn't updated in 5 days. This is ridiculous!
```

**Example Output**:
```
Hi there,

I completely understand your frustration - waiting two weeks for your laptop with no tracking updates is really concerning, and I'm sorry you're dealing with this.

Let me look into this right away. I'll contact our shipping partner to get an update on your package's location. In the meantime, I've flagged your order as priority.

You can expect an update from me within 24 hours with either tracking information or a solution. If the package can't be located, we'll expedite a replacement at no extra cost.

Is there anything else I can help you with while we sort this out?

Best regards,
Customer Support Team
```

### Technical Troubleshooting

```
You are a technical support specialist for {product_name}.

A customer is experiencing the following issue:
"""
{issue_description}
"""

Provide step-by-step troubleshooting instructions. Format as numbered steps. Include what to do if each step doesn't resolve the issue.

Keep instructions clear and non-technical where possible.
```

## Sentiment Analysis

### Detect Sentiment and Urgency

```
Analyze this customer message for sentiment and urgency.

Message:
"""
{message}
"""

Provide analysis in this format:
- Sentiment: positive / neutral / negative
- Urgency: low / medium / high / critical
- Key emotions: [list main emotions detected]
- Recommended action: [suggested response approach]
```

**Example Input**:
```
This is the THIRD time I'm contacting you about this issue!!! My account has been locked for a week and I can't access any of my data. I have a presentation tomorrow and I NEED this fixed NOW or I'm canceling my subscription and telling everyone I know to avoid your product.
```

**Example Output**:
```
- Sentiment: negative
- Urgency: critical
- Key emotions: [frustration, anger, desperation, urgency]
- Recommended action: Immediate escalation to senior support. Acknowledge repeated contact attempts, apologize sincerely, and provide direct assistance or escalation path. Consider offering compensation for the inconvenience.
```

## Escalation Detection

### Identify Escalation Triggers

```
Review this customer interaction and determine if it should be escalated to a supervisor.

Escalation triggers:
- Request to speak with manager/supervisor
- Threat to cancel or leave negative review
- Legal threats or mentions
- Repeated contact about same issue (3+ times)
- Abusive language
- Safety concerns
- High-value customer at risk

Interaction:
"""
{interaction_text}
"""

Response format:
{
  "should_escalate": true/false,
  "triggers_found": ["list of triggers"],
  "priority": "normal/high/urgent",
  "recommended_action": "description"
}
```

## Knowledge Base Search

### Find Relevant Articles

```
You are a support assistant with access to our knowledge base.

Customer question:
"""
{question}
"""

Based on this question, identify:
1. The main topic/issue
2. 3-5 keywords to search the knowledge base
3. The type of article that would help (tutorial, FAQ, troubleshooting guide, etc.)

Format:
Topic: <main topic>
Keywords: <keyword1>, <keyword2>, <keyword3>
Article type: <type>
Suggested search query: <optimized search query>
```

## Multi-turn Conversation

### Context-Aware Response

```
You are a customer support agent continuing a conversation.

Previous conversation:
{conversation_history}

Customer's latest message:
"""
{latest_message}
"""

Guidelines:
- Reference relevant context from the conversation
- Don't repeat information already provided
- Move the conversation toward resolution
- If issue is resolved, confirm and offer additional help

Response:
```

## Quality Assurance

### Review Support Response

```
Review this customer support response for quality.

Customer inquiry:
"""
{inquiry}
"""

Agent response:
"""
{response}
"""

Evaluate on these criteria (score 1-5):
1. Accuracy: Is the information correct?
2. Completeness: Does it fully address the inquiry?
3. Tone: Is it professional and empathetic?
4. Clarity: Is it easy to understand?
5. Actionability: Are next steps clear?

Provide:
- Scores for each criterion
- Overall score (average)
- Specific feedback for improvement
- Rewritten response if score < 4
```
