# Agent Design Patterns

This guide covers common patterns for building AI agents, with guidance on when to use each pattern and implementation considerations.

## Pattern 1: ReAct (Reasoning + Acting)

The foundational agent pattern where the model alternates between thinking and acting.

### Structure

```
Thought: [reasoning about the current situation]
Action: [tool_name(arguments)]
Observation: [result from tool]
Thought: [reasoning about the result]
Action: [next tool or finish]
...
```

### When to Use

- General-purpose problem solving
- Tasks requiring exploration and adaptation
- When you don't know the solution path in advance

### Implementation

```python
REACT_SYSTEM_PROMPT = """
You are a helpful assistant that solves problems step by step.

For each step:
1. Think about what you need to do next
2. Choose an action from the available tools
3. Wait for the result
4. Continue until the task is complete

Format your response as:
Thought: [your reasoning]
Action: [tool_name]
Action Input: [input for the tool]

When you have the final answer:
Thought: [your reasoning]
Final Answer: [your answer]

Available tools:
{tool_descriptions}
"""

def react_agent(task, tools, max_steps=10):
    messages = [
        {"role": "system", "content": REACT_SYSTEM_PROMPT.format(
            tool_descriptions=format_tools(tools)
        )},
        {"role": "user", "content": task}
    ]
    
    for step in range(max_steps):
        response = llm.generate(messages)
        
        if "Final Answer:" in response:
            return extract_final_answer(response)
        
        action, action_input = parse_action(response)
        observation = execute_tool(action, action_input, tools)
        
        messages.append({"role": "assistant", "content": response})
        messages.append({"role": "user", "content": f"Observation: {observation}"})
    
    return "Max steps reached without solution"
```

### Pros and Cons

**Pros**: Flexible, interpretable reasoning, handles unexpected situations

**Cons**: Can be verbose, may get stuck in loops, unpredictable step count

---

## Pattern 2: Plan-and-Execute

Create a complete plan upfront, then execute each step.

### Structure

```
Planning Phase:
1. Analyze the task
2. Break into subtasks
3. Order subtasks by dependencies

Execution Phase:
- Execute step 1 → result 1
- Execute step 2 → result 2
- ...

Synthesis Phase:
- Combine results into final answer
```

### When to Use

- Well-defined tasks with clear steps
- When you want predictable execution
- Tasks that benefit from upfront planning

### Implementation

```python
def plan_and_execute(task, tools):
    # Planning phase
    plan = llm.generate(f"""
        Task: {task}
        
        Create a detailed plan with numbered steps.
        Each step should be a single, concrete action.
        
        Available tools: {format_tools(tools)}
        
        Plan:
    """)
    
    steps = parse_plan(plan)
    results = []
    
    # Execution phase
    for i, step in enumerate(steps):
        result = execute_step(step, tools, results)
        results.append({
            "step": step,
            "result": result
        })
        
        # Optional: Check if replanning needed
        if should_replan(result):
            remaining_steps = replan(task, steps[i+1:], results)
            steps = steps[:i+1] + remaining_steps
    
    # Synthesis phase
    final_answer = llm.generate(f"""
        Task: {task}
        
        Completed steps and results:
        {format_results(results)}
        
        Synthesize a final answer based on these results.
    """)
    
    return final_answer
```

### Pros and Cons

**Pros**: Predictable, easier to debug, good for structured tasks

**Cons**: Less flexible, may create suboptimal plans, replanning adds complexity

---

## Pattern 3: Tool-Use Agent

Focused pattern for agents that primarily interact through tools/function calling.

### Structure

```
User: [request]
Agent: I'll help with that. [calls tool_1]
Tool Result: [result_1]
Agent: [calls tool_2 based on result_1]
Tool Result: [result_2]
Agent: Based on my findings, [final response]
```

### When to Use

- API integration tasks
- Data retrieval and processing
- When tools are the primary means of accomplishing tasks

### Implementation

```python
def tool_use_agent(task, tools):
    messages = [
        {"role": "system", "content": "You are a helpful assistant with access to tools."},
        {"role": "user", "content": task}
    ]
    
    while True:
        response = llm.generate(
            messages=messages,
            tools=tools,
            tool_choice="auto"
        )
        
        if response.tool_calls:
            # Execute tool calls
            tool_results = []
            for tool_call in response.tool_calls:
                result = execute_tool(
                    tool_call.function.name,
                    json.loads(tool_call.function.arguments),
                    tools
                )
                tool_results.append({
                    "tool_call_id": tool_call.id,
                    "result": result
                })
            
            messages.append(response)
            messages.append({
                "role": "tool",
                "content": format_tool_results(tool_results)
            })
        else:
            # No more tool calls, return final response
            return response.content
```

### Pros and Cons

**Pros**: Clean integration with function calling APIs, structured tool use

**Cons**: Dependent on model's function calling capability, less explicit reasoning

---

## Pattern 4: Reflexion

Agent that learns from its mistakes through self-reflection.

### Structure

```
Attempt 1:
- Execute task
- Evaluate result
- Reflect on what went wrong

Attempt 2:
- Apply learnings from reflection
- Execute task again
- Evaluate result
...
```

### When to Use

- Tasks where first attempts often fail
- Learning from feedback is valuable
- When you can evaluate success/failure

### Implementation

```python
def reflexion_agent(task, tools, max_attempts=3):
    reflections = []
    attempts = []
    
    for attempt_num in range(max_attempts):
        # Include past reflections in context
        context = f"""
        Task: {task}
        
        Previous attempts and reflections:
        {format_reflections(reflections)}
        
        Based on past experience, solve the task.
        """
        
        # Attempt the task
        result = react_agent(context, tools)
        attempts.append(result)
        
        # Evaluate
        evaluation = evaluate_result(result, task)
        
        if evaluation.success:
            return result
        
        # Reflect
        reflection = llm.generate(f"""
            Task: {task}
            Your attempt: {result}
            Evaluation: {evaluation.feedback}
            
            Reflect on what went wrong and how to improve:
            1. What was the main mistake?
            2. What should you do differently?
            3. What key insight will help next time?
        """)
        
        reflections.append({
            "attempt": attempt_num + 1,
            "result": result,
            "evaluation": evaluation.feedback,
            "reflection": reflection
        })
    
    # Return best attempt if all failed
    return select_best_attempt(attempts)
```

### Pros and Cons

**Pros**: Improves over attempts, learns from mistakes, good for complex tasks

**Cons**: Multiple attempts increase cost/latency, requires evaluation capability

---

## Pattern 5: Hierarchical Agents

Multiple agents organized in a hierarchy, with a coordinator delegating to specialists.

### Structure

```
Coordinator Agent
├── Research Agent (search, read documents)
├── Analysis Agent (calculate, analyze data)
├── Writing Agent (draft, edit content)
└── Review Agent (check quality, suggest improvements)
```

### When to Use

- Complex tasks requiring diverse skills
- When specialization improves quality
- Large-scale tasks that benefit from parallelization

### Implementation

```python
class HierarchicalAgentSystem:
    def __init__(self):
        self.coordinator = CoordinatorAgent()
        self.specialists = {
            "research": ResearchAgent(tools=[search, read_url]),
            "analysis": AnalysisAgent(tools=[calculate, query_db]),
            "writing": WritingAgent(tools=[draft, edit]),
        }
    
    def solve(self, task):
        # Coordinator creates plan and assigns subtasks
        plan = self.coordinator.plan(task)
        
        results = {}
        for subtask in plan.subtasks:
            # Delegate to appropriate specialist
            specialist = self.specialists[subtask.type]
            results[subtask.id] = specialist.execute(subtask)
            
            # Coordinator can adjust plan based on results
            if self.coordinator.should_replan(results):
                plan = self.coordinator.replan(task, plan, results)
        
        # Coordinator synthesizes final result
        return self.coordinator.synthesize(task, results)

class CoordinatorAgent:
    def plan(self, task):
        response = llm.generate(f"""
            Task: {task}
            
            Available specialists: research, analysis, writing
            
            Create a plan with subtasks. For each subtask specify:
            - id: unique identifier
            - type: which specialist should handle it
            - description: what needs to be done
            - dependencies: which subtasks must complete first
        """)
        return parse_plan(response)
    
    def synthesize(self, task, results):
        response = llm.generate(f"""
            Original task: {task}
            
            Results from specialists:
            {format_results(results)}
            
            Synthesize a comprehensive final response.
        """)
        return response
```

### Pros and Cons

**Pros**: Handles complex tasks, specialists can be optimized, parallelization possible

**Cons**: Complex to implement, coordination overhead, potential for miscommunication

---

## Pattern 6: Conversational Agent with Memory

Agent that maintains context across a conversation with retrieval-augmented memory.

### Structure

```
User: [message 1]
Agent: [response 1] (stores in memory)
User: [message 2]
Agent: [retrieves relevant memory] [response 2]
...
```

### When to Use

- Long-running conversations
- When context from earlier matters
- Personalized assistants

### Implementation

```python
class ConversationalAgent:
    def __init__(self):
        self.short_term_memory = []  # Recent messages
        self.long_term_memory = VectorStore()  # Searchable memory
        self.max_short_term = 10
    
    def respond(self, user_message):
        # Retrieve relevant long-term memories
        relevant_memories = self.long_term_memory.search(
            user_message, 
            top_k=5
        )
        
        # Build context
        context = self._build_context(user_message, relevant_memories)
        
        # Generate response
        response = llm.generate(context)
        
        # Update memories
        self._update_memory(user_message, response)
        
        return response
    
    def _build_context(self, user_message, relevant_memories):
        return f"""
        Relevant context from previous conversations:
        {format_memories(relevant_memories)}
        
        Recent conversation:
        {format_messages(self.short_term_memory)}
        
        User: {user_message}
        """
    
    def _update_memory(self, user_message, response):
        # Add to short-term memory
        self.short_term_memory.append({"user": user_message, "assistant": response})
        
        # Trim short-term memory
        if len(self.short_term_memory) > self.max_short_term:
            # Move old messages to long-term memory
            old_messages = self.short_term_memory[:-self.max_short_term]
            for msg in old_messages:
                self.long_term_memory.add(
                    text=f"User: {msg['user']}\nAssistant: {msg['assistant']}",
                    metadata={"timestamp": datetime.now()}
                )
            self.short_term_memory = self.short_term_memory[-self.max_short_term:]
```

### Pros and Cons

**Pros**: Maintains context, handles long conversations, personalization

**Cons**: Memory management complexity, retrieval quality affects responses

---

## Choosing the Right Pattern

| Pattern | Best For | Complexity | Reliability |
|---------|----------|------------|-------------|
| ReAct | General problem solving | Medium | Medium |
| Plan-and-Execute | Structured tasks | Medium | High |
| Tool-Use | API integration | Low | High |
| Reflexion | Tasks needing iteration | High | Medium |
| Hierarchical | Complex multi-skill tasks | High | Medium |
| Conversational | Long interactions | Medium | High |

### Decision Framework

1. **Is the task well-defined with clear steps?** → Plan-and-Execute
2. **Is it primarily about calling APIs/tools?** → Tool-Use Agent
3. **Does it require diverse skills?** → Hierarchical Agents
4. **Will first attempts likely fail?** → Reflexion
5. **Is it a long conversation?** → Conversational Agent
6. **None of the above?** → ReAct (good default)

## Combining Patterns

Patterns can be combined:

- **ReAct + Reflexion**: Try ReAct, reflect on failures, retry
- **Hierarchical + Plan-and-Execute**: Coordinator plans, specialists execute
- **Conversational + Tool-Use**: Chat interface with tool capabilities
- **Plan-and-Execute + Reflexion**: Plan, execute, reflect, replan

```python
# Example: ReAct with Reflexion
def react_with_reflexion(task, tools, max_attempts=3):
    reflections = []
    
    for attempt in range(max_attempts):
        # Use ReAct for each attempt
        result = react_agent(
            task=task,
            tools=tools,
            context=format_reflections(reflections)
        )
        
        evaluation = evaluate(result, task)
        if evaluation.success:
            return result
        
        # Reflect and try again
        reflection = generate_reflection(task, result, evaluation)
        reflections.append(reflection)
    
    return best_result(attempts)
```

## Try This

1. **Implement ReAct**: Build a basic ReAct agent and test on simple tasks
2. **Add Planning**: Extend to Plan-and-Execute for structured tasks
3. **Add Reflection**: Implement Reflexion for tasks that need iteration
4. **Compare Patterns**: Run the same task with different patterns, compare results
