# Extraction Pattern

Use this pattern to extract structured information from unstructured text.

## Basic Template

```
Extract the following information from the text:
- {field_1}
- {field_2}
- {field_3}

If a field is not found, write "Not found".

Text: {input_text}
```

## JSON Output Template

```
Extract information from the text and return as JSON.

Fields to extract:
{field_descriptions}

Text:
"{input_text}"

Return only valid JSON, no other text:
```

## Few-Shot Template

```
Extract contact information from text.

Example 1:
Text: "Reach out to John Smith at john@email.com or call 555-1234"
Extracted:
{
  "name": "John Smith",
  "email": "john@email.com",
  "phone": "555-1234"
}

Example 2:
Text: "For inquiries, email support@company.com"
Extracted:
{
  "name": null,
  "email": "support@company.com",
  "phone": null
}

Now extract from:
Text: "{input_text}"
Extracted:
```

## Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `{field_descriptions}` | Fields with types and descriptions | "name (string): Person's full name" |
| `{input_text}` | Text to extract from | "Contact Jane at jane@co.com" |

## Examples

### Entity Extraction

```
Extract all named entities from this news article.

Entity types:
- PERSON: Names of people
- ORG: Organizations and companies
- LOCATION: Places, cities, countries
- DATE: Dates and time references
- MONEY: Monetary values

Article:
"Microsoft CEO Satya Nadella announced a $10 billion investment in OpenAI 
during a press conference in Seattle on January 23, 2023."

Entities:
```

**Output**:
```
- PERSON: Satya Nadella
- ORG: Microsoft, OpenAI
- LOCATION: Seattle
- DATE: January 23, 2023
- MONEY: $10 billion
```

### Form Data Extraction

```
Extract form data from this email into structured format.

Email:
"Hi, I'd like to register for the conference.

Name: Sarah Johnson
Company: Tech Solutions Inc.
Email: sarah.j@techsolutions.com
Attending: Both days
Dietary requirements: Vegetarian
Special requests: Wheelchair accessible seating"

Return as JSON with fields: name, company, email, attendance, dietary, special_requests
```

### Invoice Extraction

```
Extract invoice details:

Invoice text:
"{invoice_text}"

Return JSON:
{
  "invoice_number": "string",
  "date": "YYYY-MM-DD",
  "vendor": "string",
  "items": [
    {"description": "string", "quantity": number, "unit_price": number}
  ],
  "subtotal": number,
  "tax": number,
  "total": number
}
```

### Relationship Extraction

```
Extract relationships between entities in this text.

Text: "John Smith, CEO of Acme Corp, announced that the company acquired 
StartupXYZ, founded by Jane Doe, for $50 million."

Format each relationship as:
[Entity1] --[relationship]--> [Entity2]

Relationships:
```

**Output**:
```
[John Smith] --[is CEO of]--> [Acme Corp]
[Acme Corp] --[acquired]--> [StartupXYZ]
[Jane Doe] --[founded]--> [StartupXYZ]
[Acme Corp] --[paid $50 million for]--> [StartupXYZ]
```

## Tips

1. **Specify null handling**: Tell the model what to do when information is missing
2. **Use consistent formats**: Specify date formats, phone formats, etc.
3. **Validate output**: Parse and validate the extracted JSON
4. **Handle ambiguity**: Specify how to handle multiple possible values

## Variations

### With Confidence Scores

```
Extract information with confidence scores (0-1):

Text: "{input_text}"

{
  "name": {"value": "...", "confidence": 0.95},
  "email": {"value": "...", "confidence": 0.99},
  "phone": {"value": null, "confidence": 1.0, "reason": "not mentioned"}
}
```

### Extraction with Normalization

```
Extract and normalize the following:

Text: "Call me at five five five, one two three four or 555.123.4567"

Extract phone numbers and normalize to format: +1-XXX-XXX-XXXX

Extracted phones:
```

### Extraction with Source Spans

```
Extract entities and include their position in the text:

Text: "John Smith works at Google in Mountain View."

{
  "entities": [
    {"text": "John Smith", "type": "PERSON", "start": 0, "end": 10},
    {"text": "Google", "type": "ORG", "start": 20, "end": 26},
    {"text": "Mountain View", "type": "LOCATION", "start": 30, "end": 43}
  ]
}
```
