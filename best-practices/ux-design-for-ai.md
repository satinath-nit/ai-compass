# UX Design for AI Applications

AI applications require thoughtful UX design to be effective and trustworthy. This guide covers best practices for designing AI user experiences.

## AI UX Challenges

### Why AI UX is Different

| Traditional Software | AI Applications |
|---------------------|-----------------|
| Deterministic | Non-deterministic |
| Predictable errors | Unpredictable failures |
| Binary success/failure | Degrees of quality |
| Instant response | Variable latency |
| User controls output | AI generates output |

### Common UX Problems

- Users don't understand AI capabilities
- Expectations don't match reality
- Errors are confusing
- Trust is hard to build
- Feedback loops are unclear

## Core Principles

### 1. Set Clear Expectations

Help users understand what the AI can and cannot do.

```markdown
## Good: Clear capability statement
"I can help you draft emails, summarize documents, and answer 
questions about your data. I work best with clear, specific requests."

## Bad: Vague or overpromising
"I can do anything! Just ask me."
```

### 2. Be Transparent About AI

Users should know when they're interacting with AI.

```python
class AIDisclosure:
    def get_disclosure(self, context: str) -> str:
        disclosures = {
            "chat": "You're chatting with an AI assistant.",
            "recommendation": "These recommendations are AI-generated.",
            "content": "This content was created with AI assistance.",
            "decision": "This suggestion is based on AI analysis."
        }
        return disclosures.get(context, "AI-powered feature")
    
    def get_limitations(self, feature: str) -> list:
        limitations = {
            "chat": [
                "May occasionally provide incorrect information",
                "Knowledge has a training cutoff date",
                "Cannot access real-time information"
            ],
            "recommendation": [
                "Based on patterns in historical data",
                "May not account for recent changes",
                "Should be reviewed before acting"
            ]
        }
        return limitations.get(feature, [])
```

### 3. Design for Uncertainty

AI outputs have varying confidence levels.

```python
class ConfidenceDisplay:
    def format_response(self, response: str, confidence: float) -> dict:
        """Format response with appropriate confidence indicator."""
        if confidence >= 0.9:
            indicator = "high_confidence"
            message = None
        elif confidence >= 0.7:
            indicator = "medium_confidence"
            message = "This answer may need verification."
        else:
            indicator = "low_confidence"
            message = "I'm not very confident about this. Please verify."
        
        return {
            "response": response,
            "confidence_indicator": indicator,
            "confidence_message": message,
            "show_alternatives": confidence < 0.8
        }
```

### 4. Provide User Control

Users should be able to guide and correct AI.

```python
class UserControls:
    def get_control_options(self, feature: str) -> list:
        """Get available user controls for a feature."""
        controls = {
            "generation": [
                {"name": "regenerate", "label": "Try again"},
                {"name": "edit", "label": "Edit response"},
                {"name": "shorter", "label": "Make shorter"},
                {"name": "longer", "label": "Make longer"},
                {"name": "formal", "label": "More formal"},
                {"name": "casual", "label": "More casual"}
            ],
            "recommendation": [
                {"name": "refresh", "label": "Show different options"},
                {"name": "filter", "label": "Filter results"},
                {"name": "explain", "label": "Why this recommendation?"},
                {"name": "dismiss", "label": "Not interested"}
            ]
        }
        return controls.get(feature, [])
```

### 5. Handle Errors Gracefully

AI errors should be informative and actionable.

```python
class ErrorHandler:
    def get_user_message(self, error_type: str, context: dict) -> dict:
        """Get user-friendly error message."""
        messages = {
            "rate_limit": {
                "title": "Taking a short break",
                "message": "I'm handling many requests right now. Please try again in a moment.",
                "action": "Try again",
                "wait_seconds": 30
            },
            "content_filter": {
                "title": "Can't help with that",
                "message": "I'm not able to help with this type of request.",
                "action": "Try a different question",
                "suggestions": self._get_alternative_suggestions(context)
            },
            "low_confidence": {
                "title": "Not sure about this",
                "message": "I don't have enough information to give a confident answer.",
                "action": "Provide more details",
                "prompts": ["Can you tell me more about...", "What specifically..."]
            },
            "timeout": {
                "title": "Taking too long",
                "message": "This is taking longer than expected. Let me try a simpler approach.",
                "action": "Simplify request",
                "auto_retry": True
            }
        }
        return messages.get(error_type, {
            "title": "Something went wrong",
            "message": "Please try again.",
            "action": "Retry"
        })
```

## Design Patterns

### Progressive Disclosure

Reveal complexity gradually.

```
Level 1: Simple response
"The meeting is scheduled for 3 PM tomorrow."

Level 2: With context (on hover/tap)
"Based on both participants' calendars, 3 PM tomorrow 
works best. Other available times: 10 AM, 4 PM."

Level 3: Full details (on expand)
"Calendar analysis:
- You: Free 10 AM-5 PM
- John: Free 2 PM-5 PM
- Recommended: 3 PM (both have buffer time)
- Room: Conference Room A (auto-booked)"
```

### Streaming Responses

Show progress for long generations.

```python
class StreamingUI:
    def __init__(self):
        self.states = {
            "thinking": "Analyzing your request...",
            "searching": "Searching for relevant information...",
            "generating": "Writing response...",
            "reviewing": "Checking for accuracy..."
        }
    
    async def stream_with_status(self, generator, status_callback):
        """Stream response with status updates."""
        status_callback("thinking")
        
        buffer = ""
        async for chunk in generator:
            if not buffer:
                status_callback("generating")
            
            buffer += chunk
            yield chunk
        
        status_callback("complete")
```

### Inline Editing

Allow users to refine AI outputs.

```javascript
// React component example
function EditableAIResponse({ response, onEdit }) {
  const [isEditing, setIsEditing] = useState(false);
  const [editedText, setEditedText] = useState(response);
  
  return (
    <div className="ai-response">
      {isEditing ? (
        <textarea 
          value={editedText}
          onChange={(e) => setEditedText(e.target.value)}
        />
      ) : (
        <div className="response-text">{editedText}</div>
      )}
      
      <div className="controls">
        {isEditing ? (
          <>
            <button onClick={() => { onEdit(editedText); setIsEditing(false); }}>
              Save
            </button>
            <button onClick={() => { setEditedText(response); setIsEditing(false); }}>
              Cancel
            </button>
          </>
        ) : (
          <button onClick={() => setIsEditing(true)}>Edit</button>
        )}
      </div>
    </div>
  );
}
```

### Feedback Collection

Make it easy to provide feedback.

```python
class FeedbackCollector:
    def get_feedback_ui(self, response_id: str) -> dict:
        """Get feedback UI configuration."""
        return {
            "response_id": response_id,
            "quick_feedback": {
                "type": "thumbs",
                "options": [
                    {"value": "up", "label": "Helpful", "icon": "👍"},
                    {"value": "down", "label": "Not helpful", "icon": "👎"}
                ]
            },
            "detailed_feedback": {
                "show_on": "thumbs_down",
                "options": [
                    {"value": "incorrect", "label": "Incorrect information"},
                    {"value": "incomplete", "label": "Missing information"},
                    {"value": "irrelevant", "label": "Not relevant to my question"},
                    {"value": "unclear", "label": "Hard to understand"},
                    {"value": "other", "label": "Other issue"}
                ],
                "allow_comment": True
            }
        }
    
    def record_feedback(self, response_id: str, feedback: dict):
        """Record user feedback."""
        # Store feedback for analysis and improvement
        pass
```

## Conversation Design

### Effective Prompting UI

Help users write better prompts.

```python
class PromptHelper:
    def get_suggestions(self, partial_prompt: str, context: str) -> list:
        """Suggest prompt improvements."""
        suggestions = []
        
        # Check for vague requests
        if len(partial_prompt.split()) < 5:
            suggestions.append({
                "type": "expand",
                "message": "Try adding more details for better results",
                "example": f"{partial_prompt} including specific requirements like..."
            })
        
        # Check for missing context
        if "my" in partial_prompt.lower() and not context:
            suggestions.append({
                "type": "context",
                "message": "I don't have context about your situation",
                "prompt": "Would you like to share more background?"
            })
        
        return suggestions
    
    def get_example_prompts(self, category: str) -> list:
        """Get example prompts for a category."""
        examples = {
            "writing": [
                "Write a professional email declining a meeting",
                "Summarize this article in 3 bullet points",
                "Proofread this text and suggest improvements"
            ],
            "analysis": [
                "What are the main themes in this document?",
                "Compare these two options and recommend one",
                "Identify potential issues with this plan"
            ],
            "coding": [
                "Explain what this code does",
                "Find bugs in this function",
                "Suggest improvements for this code"
            ]
        }
        return examples.get(category, [])
```

### Conversation Memory

Handle context across turns.

```python
class ConversationUI:
    def format_context_indicator(self, context_items: list) -> dict:
        """Show what context the AI is using."""
        return {
            "show_context": len(context_items) > 0,
            "context_summary": f"Using {len(context_items)} previous messages",
            "context_items": [
                {"preview": item[:50] + "...", "timestamp": item.timestamp}
                for item in context_items[:3]
            ],
            "clear_context_option": True
        }
    
    def get_context_controls(self) -> list:
        """Get context management controls."""
        return [
            {"action": "clear", "label": "Start fresh conversation"},
            {"action": "pin", "label": "Remember this for future chats"},
            {"action": "forget", "label": "Forget specific information"}
        ]
```

## Accessibility

### AI Accessibility Considerations

```python
class AccessibleAI:
    def format_for_screen_reader(self, response: dict) -> str:
        """Format AI response for screen readers."""
        parts = []
        
        # Announce AI response
        parts.append("AI response:")
        parts.append(response["text"])
        
        # Announce confidence if relevant
        if response.get("confidence"):
            confidence_text = {
                "high": "High confidence response",
                "medium": "Medium confidence, may need verification",
                "low": "Low confidence, please verify"
            }
            parts.append(confidence_text.get(response["confidence"], ""))
        
        # Announce available actions
        if response.get("actions"):
            parts.append(f"Available actions: {', '.join(response['actions'])}")
        
        return ". ".join(parts)
    
    def get_aria_labels(self, element: str) -> dict:
        """Get ARIA labels for AI UI elements."""
        labels = {
            "regenerate_button": "Regenerate AI response",
            "feedback_thumbs_up": "Mark response as helpful",
            "feedback_thumbs_down": "Mark response as not helpful",
            "copy_button": "Copy AI response to clipboard",
            "edit_button": "Edit AI response"
        }
        return {"aria-label": labels.get(element, element)}
```

## Testing AI UX

### User Testing Checklist

- [ ] Users understand what the AI can do
- [ ] Users know they're interacting with AI
- [ ] Error messages are helpful
- [ ] Users can correct AI mistakes
- [ ] Feedback mechanisms work
- [ ] Accessibility requirements met
- [ ] Performance is acceptable

### Metrics to Track

```python
class UXMetrics:
    def __init__(self):
        self.metrics = {
            "task_completion_rate": "% of tasks completed successfully",
            "regeneration_rate": "% of responses regenerated",
            "edit_rate": "% of responses edited by user",
            "feedback_rate": "% of responses with feedback",
            "positive_feedback_rate": "% of feedback that's positive",
            "time_to_first_action": "Time until user takes action",
            "abandonment_rate": "% of sessions abandoned"
        }
    
    def calculate_satisfaction_score(self, session_data: dict) -> float:
        """Calculate overall satisfaction score."""
        weights = {
            "completed_task": 0.4,
            "positive_feedback": 0.3,
            "no_regeneration": 0.15,
            "no_edit": 0.15
        }
        
        score = 0
        if session_data.get("task_completed"):
            score += weights["completed_task"]
        if session_data.get("feedback") == "positive":
            score += weights["positive_feedback"]
        if not session_data.get("regenerated"):
            score += weights["no_regeneration"]
        if not session_data.get("edited"):
            score += weights["no_edit"]
        
        return score
```

## Try This

1. **Audit your AI UX**: Review your application against these principles
2. **Add confidence indicators**: Show users how confident the AI is
3. **Improve error messages**: Make errors helpful and actionable
4. **Collect feedback**: Add feedback mechanisms to your AI features
