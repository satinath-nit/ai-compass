# Multimodal AI

Multimodal AI systems can understand and generate content across multiple modalities: text, images, audio, and video. This guide covers how to work with multimodal models effectively.

## Overview

### What is Multimodal AI?

Traditional LLMs work only with text. Multimodal models can:
- **Understand images**: Describe, analyze, extract information
- **Process audio**: Transcribe, understand speech
- **Analyze video**: Understand temporal content
- **Generate images**: Create images from text descriptions
- **Combine modalities**: Answer questions about images, generate captions

### Available Models

| Model | Modalities | Strengths |
|-------|------------|-----------|
| GPT-4o | Text, Image, Audio | Strong vision, real-time audio |
| Claude 3.5 | Text, Image | Excellent image analysis |
| Gemini 1.5 | Text, Image, Audio, Video | Native multimodal, long video |
| Llama 3.2 Vision | Text, Image | Open source option |

## Image Understanding

### Basic Image Analysis

**OpenAI:**
```python
from openai import OpenAI
import base64

client = OpenAI()

# From URL
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[
        {
            "role": "user",
            "content": [
                {"type": "text", "text": "What's in this image?"},
                {
                    "type": "image_url",
                    "image_url": {"url": "https://example.com/image.jpg"}
                }
            ]
        }
    ]
)

# From local file
def encode_image(image_path):
    with open(image_path, "rb") as f:
        return base64.standard_b64encode(f.read()).decode("utf-8")

image_data = encode_image("photo.jpg")

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[
        {
            "role": "user",
            "content": [
                {"type": "text", "text": "Describe this image in detail"},
                {
                    "type": "image_url",
                    "image_url": {
                        "url": f"data:image/jpeg;base64,{image_data}"
                    }
                }
            ]
        }
    ]
)
```

**Anthropic:**
```python
from anthropic import Anthropic
import base64

client = Anthropic()

with open("image.png", "rb") as f:
    image_data = base64.standard_b64encode(f.read()).decode("utf-8")

response = client.messages.create(
    model="claude-3-5-sonnet-20241022",
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": [
                {
                    "type": "image",
                    "source": {
                        "type": "base64",
                        "media_type": "image/png",
                        "data": image_data
                    }
                },
                {
                    "type": "text",
                    "text": "What's in this image?"
                }
            ]
        }
    ]
)
```

### Common Image Tasks

#### Image Description

```python
prompt = """Describe this image in detail. Include:
1. Main subjects and their positions
2. Colors and lighting
3. Setting/background
4. Mood or atmosphere
5. Any text visible in the image"""
```

#### Document/Screenshot Analysis

```python
prompt = """Analyze this screenshot of our application:
1. Identify all UI elements
2. Note any usability issues
3. Check for accessibility concerns
4. Suggest improvements"""
```

#### Data Extraction from Images

```python
prompt = """Extract all text and data from this receipt image.
Return as JSON:
{
  "store_name": "",
  "date": "",
  "items": [{"name": "", "price": 0}],
  "subtotal": 0,
  "tax": 0,
  "total": 0
}"""
```

#### Chart/Graph Analysis

```python
prompt = """Analyze this chart:
1. What type of chart is it?
2. What data is being presented?
3. What are the key trends or insights?
4. Are there any anomalies?"""
```

#### Multiple Images

```python
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[
        {
            "role": "user",
            "content": [
                {"type": "text", "text": "Compare these two product designs:"},
                {"type": "image_url", "image_url": {"url": image1_url}},
                {"type": "image_url", "image_url": {"url": image2_url}},
                {"type": "text", "text": "Which design is better and why?"}
            ]
        }
    ]
)
```

## Audio Processing

### Speech-to-Text (Transcription)

**OpenAI Whisper:**
```python
from openai import OpenAI

client = OpenAI()

# Transcribe audio file
with open("audio.mp3", "rb") as audio_file:
    transcript = client.audio.transcriptions.create(
        model="whisper-1",
        file=audio_file,
        response_format="text"
    )

print(transcript)

# With timestamps
transcript = client.audio.transcriptions.create(
    model="whisper-1",
    file=audio_file,
    response_format="verbose_json",
    timestamp_granularities=["word"]
)
```

### Text-to-Speech

**OpenAI TTS:**
```python
response = client.audio.speech.create(
    model="tts-1",
    voice="alloy",  # alloy, echo, fable, onyx, nova, shimmer
    input="Hello! This is a test of text to speech."
)

# Save to file
response.stream_to_file("output.mp3")
```

### Real-Time Audio (GPT-4o)

```python
# GPT-4o supports real-time audio conversations
# This requires the Realtime API (WebSocket-based)

# Conceptual flow:
# 1. Establish WebSocket connection
# 2. Stream audio input
# 3. Receive audio output in real-time
# 4. Handle interruptions and turn-taking
```

## Video Understanding

### Gemini Video Analysis

```python
import google.generativeai as genai

genai.configure(api_key="your-api-key")

# Upload video
video_file = genai.upload_file("video.mp4")

# Wait for processing
while video_file.state.name == "PROCESSING":
    time.sleep(10)
    video_file = genai.get_file(video_file.name)

# Analyze
model = genai.GenerativeModel('gemini-1.5-pro')
response = model.generate_content([
    "Summarize this video. Include:",
    "1. Main topics covered",
    "2. Key moments with timestamps",
    "3. Overall quality assessment",
    video_file
])
```

### Frame-by-Frame Analysis

For models without native video support:

```python
import cv2
import base64

def extract_frames(video_path, interval_seconds=5):
    """Extract frames from video at regular intervals."""
    frames = []
    cap = cv2.VideoCapture(video_path)
    fps = cap.get(cv2.CAP_PROP_FPS)
    frame_interval = int(fps * interval_seconds)
    
    frame_count = 0
    while cap.isOpened():
        ret, frame = cap.read()
        if not ret:
            break
        
        if frame_count % frame_interval == 0:
            _, buffer = cv2.imencode('.jpg', frame)
            frame_base64 = base64.b64encode(buffer).decode('utf-8')
            frames.append({
                "timestamp": frame_count / fps,
                "image": frame_base64
            })
        
        frame_count += 1
    
    cap.release()
    return frames

# Analyze frames with vision model
frames = extract_frames("video.mp4", interval_seconds=10)

messages = [{"type": "text", "text": "Analyze this video (shown as frames):"}]
for frame in frames[:10]:  # Limit frames
    messages.append({
        "type": "image_url",
        "image_url": {"url": f"data:image/jpeg;base64,{frame['image']}"}
    })
    messages.append({
        "type": "text",
        "text": f"[Timestamp: {frame['timestamp']:.1f}s]"
    })

messages.append({"type": "text", "text": "Describe what happens in this video."})
```

## Image Generation

### DALL-E

```python
from openai import OpenAI

client = OpenAI()

# Generate image
response = client.images.generate(
    model="dall-e-3",
    prompt="A serene Japanese garden with a koi pond, cherry blossoms, and a traditional wooden bridge, photorealistic style",
    size="1024x1024",
    quality="hd",
    n=1
)

image_url = response.data[0].url

# Edit existing image
response = client.images.edit(
    model="dall-e-2",
    image=open("original.png", "rb"),
    mask=open("mask.png", "rb"),  # Transparent areas will be edited
    prompt="Add a cat sitting on the chair",
    n=1,
    size="1024x1024"
)

# Create variations
response = client.images.create_variation(
    model="dall-e-2",
    image=open("original.png", "rb"),
    n=3,
    size="1024x1024"
)
```

### Effective Image Prompts

```python
# Be specific and detailed
good_prompt = """
A cozy coffee shop interior:
- Warm lighting from Edison bulbs
- Exposed brick walls
- Wooden tables with laptops and coffee cups
- Plants on shelves
- Large windows with rain outside
- Photorealistic style, shallow depth of field
"""

# Avoid vague prompts
bad_prompt = "A nice coffee shop"
```

## Use Cases

### Document Processing Pipeline

```python
async def process_document(file_path):
    """Process a document with mixed content."""
    
    if file_path.endswith('.pdf'):
        # Convert PDF pages to images
        images = pdf_to_images(file_path)
    else:
        images = [load_image(file_path)]
    
    results = []
    for i, image in enumerate(images):
        # Analyze each page
        response = await analyze_image(image, prompt="""
            Extract all information from this document page:
            1. Text content (preserve formatting)
            2. Tables (as structured data)
            3. Charts/graphs (describe and extract data)
            4. Images (describe content)
        """)
        results.append({"page": i + 1, "content": response})
    
    return results
```

### Visual QA System

```python
class VisualQA:
    def __init__(self):
        self.client = OpenAI()
        self.image_cache = {}
    
    def load_image(self, image_path):
        if image_path not in self.image_cache:
            self.image_cache[image_path] = encode_image(image_path)
        return self.image_cache[image_path]
    
    def ask(self, image_path, question):
        image_data = self.load_image(image_path)
        
        response = self.client.chat.completions.create(
            model="gpt-4o",
            messages=[
                {
                    "role": "user",
                    "content": [
                        {
                            "type": "image_url",
                            "image_url": {
                                "url": f"data:image/jpeg;base64,{image_data}"
                            }
                        },
                        {"type": "text", "text": question}
                    ]
                }
            ]
        )
        
        return response.choices[0].message.content

# Usage
vqa = VisualQA()
vqa.load_image("diagram.png")
print(vqa.ask("diagram.png", "What components are shown?"))
print(vqa.ask("diagram.png", "How do they connect?"))
```

### Meeting Transcription and Analysis

```python
async def process_meeting(audio_path):
    """Transcribe and analyze a meeting recording."""
    
    # Transcribe
    with open(audio_path, "rb") as f:
        transcript = client.audio.transcriptions.create(
            model="whisper-1",
            file=f,
            response_format="verbose_json"
        )
    
    # Analyze with LLM
    analysis = client.chat.completions.create(
        model="gpt-4o",
        messages=[
            {
                "role": "system",
                "content": "You are a meeting analyst. Analyze the transcript and extract key information."
            },
            {
                "role": "user",
                "content": f"""Analyze this meeting transcript:

{transcript.text}

Provide:
1. Meeting summary (2-3 sentences)
2. Key decisions made
3. Action items with owners
4. Open questions
5. Next steps"""
            }
        ]
    )
    
    return {
        "transcript": transcript,
        "analysis": analysis.choices[0].message.content
    }
```

## Best Practices

### Image Input

1. **Resolution**: Higher resolution = better results, but more tokens
2. **Clarity**: Clear, well-lit images work best
3. **Relevance**: Crop to relevant content
4. **Format**: JPEG, PNG, GIF, WebP supported

### Prompting for Vision

```python
# Be specific about what to look for
good = "Count the number of people in this image and describe what each is doing"
bad = "What's happening?"

# Specify output format
good = "List all text visible in this image, preserving the layout"
bad = "Read the text"

# Provide context
good = "This is a screenshot of our e-commerce checkout page. Identify any UX issues."
bad = "Find problems in this image"
```

### Cost Optimization

```python
# Resize images before sending
from PIL import Image

def optimize_image(image_path, max_size=1024):
    img = Image.open(image_path)
    
    # Resize if too large
    if max(img.size) > max_size:
        ratio = max_size / max(img.size)
        new_size = tuple(int(dim * ratio) for dim in img.size)
        img = img.resize(new_size, Image.LANCZOS)
    
    # Convert to JPEG for smaller size
    buffer = io.BytesIO()
    img.save(buffer, format="JPEG", quality=85)
    return base64.b64encode(buffer.getvalue()).decode()
```

## Limitations

### Current Limitations

- **Spatial reasoning**: Models may struggle with precise locations
- **Counting**: Exact counts can be unreliable
- **Small text**: May miss or misread small text
- **Complex diagrams**: May misinterpret complex technical diagrams
- **Real-time video**: Most models process frames, not true video

### Workarounds

```python
# For counting: Ask to mark and count
prompt = "Circle each person in the image and count them"

# For small text: Request zoom or OCR
prompt = "Focus on the text in the bottom right corner and transcribe it exactly"

# For complex diagrams: Break down the task
prompt = """Analyze this architecture diagram step by step:
1. First, identify all components
2. Then, identify all connections
3. Finally, describe the data flow"""
```

## Try This

1. **Image analysis**: Build a system that analyzes product images
2. **Document extraction**: Create a receipt/invoice processor
3. **Video summarization**: Build a video summary tool using frame extraction
4. **Multimodal chatbot**: Create a chatbot that can discuss uploaded images

## Further Reading

- OpenAI Vision documentation
- Anthropic Vision documentation
- Google Gemini multimodal documentation
- Hugging Face multimodal models
