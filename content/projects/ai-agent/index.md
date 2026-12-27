# AI Coding Agent and Harness

![The model picks the next step and my Python harness runs the tools. The agent fixed the calculator by changing division’s precedence from 3 to 2 to match multiplication.](/images/ai-agent/ai-agent-overview.svg)
[View the coding agent overview at full size](/images/ai-agent/ai-agent-overview.svg)

Built my own terminal-based AI coding agent and wrote a harness for it in Python. It can rummage through my files, read and edit code, run Python scripts and attempt to fix bugs.

I wanted to understand how coding assistants like Claude Code and the agents you’d find in Cursor actually work behind the scenes.

Mine is considerably simpler. It currently has tools and only remembers what happens during a single run. I’d like to improve its sandboxing, experiment with MCP and RAG and eventually build a GUI for it.

[View the agent and harness on GitHub](https://github.com/Yukrappenschitz/BuildAnAIAgent)

## What the agent can do

Wrote custom tools and my harness handles the model’s requests to use them (tool calls). For example, the agent can list the contents of a directory, read a file, write a file or run a Python script.

![When I ask what it can do, the agent lists its file tools and explains how it can run Python scripts.](/images/ai-agent/ai-agent-capabilities.png)
[View the agent’s reply at full size](/images/ai-agent/ai-agent-capabilities.png)

I asked it to fix a bug in `calculator.py` without telling it what was wrong or where to find the file.

It found `pkg/calculator.py` by asking my harness to list the files. Then it had my harness read the code and run the tests. Turns out my calculator was giving division higher precedence than multiplication.

Once the model figured out what to change, my harness wrote the fix to the file and ran the tests again. All nine passed. The agent even tried a few calculations with both multiplication and division to make sure it got the order right.

![The terminal shows some of the tool calls and the agent’s summary of the fix in pkg/calculator.py, the nine passing tests and the additional checks.](/images/ai-agent/calculator-precedence-fix.png)
[View the tool calls and calculator fix at full size](/images/ai-agent/calculator-precedence-fix.png)

## What exactly is a harness?

![The model asks to read calculator.py. My Python harness runs the file reader and returns the contents to the model.](/images/ai-agent/harness-tool-call.svg)
[View the tool call diagram at full size](/images/ai-agent/harness-tool-call.svg)

I’m using the OpenAI SDK to send prompts and a description of each tool to the model through OpenRouter. By default, I use `openrouter/free`, which randomly picks a free model that supports tool calling for each request.

The model can respond with a tool call asking to read the file. At this point, all the model’s seen of `calculator.py` is the filename.

So how exactly is it supposed to open the thing?

That’s where the magical fairies residing in my computer grant the model’s wishes…

I wrote the fairies in Python, fueled by copious amounts of caffeine.

In this case, my harness opens `calculator.py` and sends the contents back to the model. It handles communication with the model, keeps track of the conversation and executes the tools the model requests.

More elaborate harnesses can also give models access to external tools and data through the Model Context Protocol (MCP), or retrieve relevant information using techniques like retrieval-augmented generation (RAG).

Mine doesn’t do either of those things yet. If I don’t tell the model which file the bug is in, it can start by asking my harness for a list of files.

## Where the memory comes from

![After a crash, my harness sends the prompt, original code, edit and error back to the model so it can try again.](/images/ai-agent/conversation-history.svg)
[View the conversation history diagram at full size](/images/ai-agent/conversation-history.svg)

Let’s say the model thinks it’s found the bug in `calculator.py` and asks my harness to write a fix and run the script. The script crashes. Now what?

My harness sends the model the error along with the conversation so far. That includes my original request, the contents of `calculator.py` before the edit and the change the model just asked my harness to make.

So it can take another shot at the bug or hallucinate some acid trip about goblins farming poppy seeds in Afghanistan.

That conversation history serves as the agent’s short-term memory for the current run. More specifically, it’s a form of in-context memory, since I’m feeding the conversation history back into the model with every request. The loop keeps going until the model gives me an answer or hits the step limit.

## What can be configured

I can choose the model, adjust its temperature and change the system prompt. Also enable verbose output to debug the harness, evaluate the model’s behavior and monitor token usage.

Can also configure how many characters the agent can read from a file at a time and how long a Python script is allowed to run. Currently, I’ve set those limits to 10,000 characters and 30 seconds, respectively.

## Security and sandboxing

![The file tools can see my two scratchpads. The calculator project is outside the working directory, so the tools can’t reach calculator.py.](/images/ai-agent/working-directory.svg)
[View the file access diagram at full size](/images/ai-agent/working-directory.svg)

I pick a working directory and my harness restricts the agent’s file tools to that directory and its subdirectories.

This time I left the calculator project outside its working directory and asked it to fix the calculator without giving it a filename.

All it found were my two scratchpads. It even offered to write me a new calculator.

![The agent finds only scratchpad for code.py and scratchpad for writing.txt. It offers to create a calculator, look elsewhere or ask for more details.](/images/ai-agent/calculator-file-not-found.png)
[View the restricted working directory example at full size](/images/ai-agent/calculator-file-not-found.png)

Say my harness won’t let the model read a particular file. What happens if the model writes a Python script that reads the file and asks my harness to run it?

The script can open the file without going through my file tools, provided it has permission to read it. That’s one of the reasons I’d like to improve the agent’s sandboxing before letting more powerful models loose, even inside a VM or container.

## What I still need to work on

As I learn more about how the models themselves work and my coding skills improve, I’d like to experiment with MCP and RAG. Eventually, I’d like to build a GUI for the agent, too.

[All projects →](/projects/)
