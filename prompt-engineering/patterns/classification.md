# Classification Pattern

Use this pattern to categorize text into predefined categories.

## Basic Template

```
Classify the following text into one of these categories: {categories}

Text: {input_text}

Category:
```

## Enhanced Template

```
You are a classification assistant. Your task is to categorize text accurately.

Categories:
{category_list_with_descriptions}

Rules:
- Choose exactly one category
- If uncertain, choose the most likely category
- Return only the category name, nothing else

Text to classify:
"{input_text}"

Category:
```

## Few-Shot Template

```
Classify customer messages into categories.

Categories: Billing, Technical Support, Feature Request, General Inquiry

Examples:
Message: "I was charged twice this month"
Category: Billing

Message: "The app crashes when I try to upload files"
Category: Technical Support

Message: "It would be great if you added dark mode"
Category: Feature Request

Message: "What are your business hours?"
Category: General Inquiry

Now classify:
Message: "{input_text}"
Category:
```

## Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `{categories}` | List of possible categories | "Positive, Negative, Neutral" |
| `{category_list_with_descriptions}` | Categories with explanations | "Billing: Payment and subscription issues" |
| `{input_text}` | Text to classify | "I love this product!" |

## Examples

### Sentiment Analysis

```
Classify the sentiment of this review as Positive, Negative, or Neutral.

Review: "The product works fine but nothing special. Delivery was on time."

Sentiment:
```

**Output**: Neutral

### Intent Classification

```
Classify the user intent:

Intents:
- book_flight: User wants to book a flight
- check_status: User wants to check flight status
- cancel_booking: User wants to cancel a booking
- other: Anything else

User message: "I need to fly to New York next Tuesday"

Intent:
```

**Output**: book_flight

### Multi-Label Classification

```
Identify all applicable tags for this article. Return as comma-separated list.

Tags: Technology, Business, Politics, Health, Entertainment, Sports, Science

Article: "Apple announced record quarterly earnings driven by strong iPhone sales 
and growth in their services division."

Tags:
```

**Output**: Technology, Business

## Tips

1. **Clear category definitions**: If categories might overlap, provide clear descriptions
2. **Balanced examples**: In few-shot, include examples from each category
3. **Handle edge cases**: Specify what to do when text doesn't fit any category
4. **Confidence scores**: Ask for confidence if needed: "Category (confidence 0-1):"

## Variations

### With Confidence Score

```
Classify and provide confidence:

Text: "{input_text}"

Return as JSON:
{
  "category": "category_name",
  "confidence": 0.0-1.0,
  "reasoning": "brief explanation"
}
```

### Hierarchical Classification

```
Classify at two levels:

Primary categories: Product, Service, Company
Secondary categories:
- Product: Quality, Price, Features
- Service: Speed, Support, Delivery
- Company: Policy, Communication, Reputation

Text: "The customer service rep was very helpful and resolved my issue quickly"

Primary: Service
Secondary: Support
```
