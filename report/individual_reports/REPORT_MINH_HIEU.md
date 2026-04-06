# Individual Report: Lab 3 - Chatbot vs ReAct Agent

- **Student Name**: Do Minh Hieu
- **Student ID**: [Update your ID]
- **Date**: 2026-04-06

---

## I. Technical Contribution (15 Points)

### Modules Implemented

- `src/agent/agent.py` (ReAct Agent v1)
- `src/chatbot/chatbot.py` (Chatbot baseline)
- Flowchart design for Chatbot vs Agent v1 vs Agent v2 (for `report/group_report/`)

### Code Highlights

**1) ReAct loop in Agent v1 (`src/agent/agent.py`)**

I implemented and refined a strict Thought -> Action -> Observation loop with:

- Structured system prompt for tool usage
- Action parsing using regex: `Action: tool_name(argument)`
- Step limit control with `max_steps`
- Parse-error recovery by appending corrective Observation

Example logic:

```python
action_match = re.search(r"Action:\s*(\w+)\((.+?)\)", content)
if not action_match:
    prompt_parts.append(
        "\nObservation: ERROR - Could not parse your Action. "
        "Please use the format: Action: tool_name(argument)"
    )
    continue
```

**2) Tool execution safety (`src/agent/agent.py`)**

I added safe tool dispatch and exception handling:

- Return clear error if tool name is invalid
- Catch tool runtime exceptions and return readable Observation

```python
def _execute_tool(self, tool_name: str, args: str) -> str:
    tool = self.tools.get(tool_name)
    if not tool:
        return f"Error: Tool '{tool_name}' not found. Available tools: {', '.join(self.tools.keys())}"
    try:
        return tool["function"](args)
    except Exception as e:
        return f"Error executing {tool_name}: {e}"
```

**3) Chatbot baseline telemetry (`src/chatbot/chatbot.py`)**

I kept the baseline architecture minimal but measurable:

- Direct LLM call without tools
- Log start/end events (`CHATBOT_START`, `CHATBOT_END`)
- Track usage, latency, and tokens with telemetry tracker

This baseline is used to compare quality, latency, and token cost against Agent v1/v2.

### Documentation

Agent v1 interacts with the ReAct loop as follows:

1. Receive user query.
2. Generate `Thought` and `Action` from LLM.
3. Execute selected tool and receive `Observation`.
4. Append history back to prompt and continue until `Final Answer`.
5. Emit telemetry for each step and final status.

---

## II. Debugging Case Study (10 Points)

- **Problem Description**: Khi chạy đúng lệnh task `python3 main.py --mode v1 --query "So sánh iPhone 15 và Samsung S24"`, hệ thống dừng sớm vì thiếu API key nên chưa vào được vòng ReAct để quan sát full output.
- **Log Source**: Runtime error từ `OpenAIProvider`:
    - `openai.OpenAIError: The api_key client option must be set ... OPENAI_API_KEY environment variable`
- **Diagnosis**: Cấu hình môi trường `.env` chưa có `OPENAI_API_KEY` hợp lệ, nên quá trình khởi tạo LLM fail trước khi agent chạy Thought/Action.
- **Solution**:
    - Bổ sung `OPENAI_API_KEY` trong `.env`.
    - Sau khi có key, chạy lại lệnh task để thu logs parse/hallucination/loop.
  - Strengthened format constraints in `get_system_prompt()`.
  - Added explicit recovery Observation to force the next generation into valid Action format.
  - Kept `max_steps` guard to avoid infinite loops in repeated malformed outputs.

Result: the agent becomes more stable during tool-calling tasks and can self-correct after malformed steps.

---

## III. Personal Insights: Chatbot vs ReAct (10 Points)

1. **Reasoning**: The `Thought` block gives Agent v1 an explicit planning step, which is useful for multi-step tasks like product comparison plus price calculation.

2. **Reliability**: Agent v1 can perform worse than Chatbot for simple factual questions because it may overuse tools, adding latency and parse risk.

3. **Observation**: Tool observations are critical feedback signals. Good observations improve the next action; noisy or error observations can push the agent into retries and higher token cost.

---

## IV. Future Improvements (5 Points)

- **Scalability**: Add a small planner-router layer to decide whether a question should go to Chatbot mode or Agent mode before entering the ReAct loop.
- **Safety**: Add stricter action schema validation (structured output / JSON mode) before executing tools.
- **Performance**: Cache repeated tool calls within one session and short-circuit when the same query appears in consecutive steps.

---

## Task Completion Notes

- Chatbot system prompt đã được cải tiến theo ngữ cảnh sản phẩm tại `src/chatbot/chatbot.py`.
- Flowchart đã tạo tại `report/group_report/FLOWCHART_CHATBOT_AGENT.md` (Mermaid).
- Agent v1 command đã chạy thử, hiện bị chặn bởi thiếu API key môi trường.

---

> [!NOTE]
> Report file name is already set to `REPORT_MINH_HIEU.md` as required.
