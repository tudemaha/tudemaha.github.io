author: Tude Maha
summary: This topic focuses on using Gemini 4 to build subagent delegation in Hermes Agent. Subagent delegation is used to build a cost-effective AI agent by combining several AI models. This session covers Hermes Agent installation, installing necessary plugins, creating the delegation model map, and testing the AI agent to build a simple website.
id: gemini-hermes-subagent
categories: codelab,markdown
environments: Web
status: Published
feedback link: https://linkedin.com/in/tudemaha

# Build Subagent Delegation with Hermes Agent Powered by Gemini 4

## Getting Started

### Overview

![DevFest Bali 2026](./img/dev-fest-2026.png)

[Hermes Agent](https://hermesagent.com) is a self-improving agent built by Nous Research. It has a built-in learning loop. It creates skills from experience, improves them through use, and searches past conversations. In other words, the longer you use it, the better it recognizes your workflow.

In this session, we will install the Hermes Agent and activate its subagent delegation to reach a cost-effective AI agent. Also, we will prepare the AI provider via [Gemini Platform](https://console.cloud.google.com/agent-platform) (if the trial billing account accommodates it), [Google AI Studio](https://aistudio.google.com/), and [Antigravity CLI](https://antigravity.google/product/antigravity-cli/) as a fallback.

Don't worry about your machine specification or internet quotas, most of the steps will be done in GCP using the Cloud Shell Editor.

Let’s make this session a safe place to learn. Don’t hesitate to ask questions. If you have completed several steps, please feel free to assist other participants who might need help. **Let’s go together!**

### Prerequisites

1. Internet connection
2. 2FA activated on Google Account
3. Basic knowledge about GCP
4. Trial billing account for GCP (make sure you redeem it before joining the workshop)
5. A ton of enthusiasm🔥

<aside class="positive">
Note: all models use low reasoning effort to reduce token usage. We have a token limit because we are using the free version.
</aside>

## Create GCP Project

1. Go to `https://console.cloud.google.com`
2. Sign in to the Google account you used to redeem the trial billing account.
3. If you use GCP for the first time, check on Terms of Service, then click “Agree and continue”.
4. Click the project picker on the top left, then click on “New project”.
   <br>
   <img src="./img/gcp-project-selection.png" width="400" alt="Project Selection">
5. Type the project name (e.g. yourname-hermes-gemini), choose your trial billing account, then click the “Create” button.
   <br>
   <img src="./img/hermes-create-project.png" width="600" alt="Create a Project on GCP">
6. After the project is created, select your newly created project from the project picker.

## Setup Google AI Studio

1. Go to [Google AI Studio](https://aistudio.google.com). If needed, switch your account to the one you use to create the GCP project.
2. On the left sidebar, go to "Dashboard" > "API Keys".
3. On the top right, click "Create API key".
4. Fill the form:
   - Name: Hermes Gemini
   - Imported project:
     1. select "Import Project"
     2. select the GCP project you have created earlier (e.g. yourname-hermes-gemini)
     3. click "Import"
     4. choose `yourname-hermes-gemini` from the list.
        <br>
        <img src="./img/aistudio-create-api-key.jpg" width="400" alt="Create Google AI Studio API Key">
5. Click "Create key".
6. Copy the API key and store it securely.

## Enable Gemini Platform APIs

<aside class="negative">
This step will be included if the trial billing account accommodates the Gemini Platform.
</aside>

1. Navigate to "Gemini Platform" from the left sidebar.
2. Click "Enable APIs" at the top of the Gemini Platform page to enable the required APIs.
   ![Enable Gemini Platform APIs](./img/enable-gemini-platform-api.jpg)
3. Click "Enable" and wait for all of the services status is "Enabled".
   <br>
   <img src="./img/enable-gemini-platform-api-2.jpg" width="400" alt="Enable Gemini Platform APIs">
4. On the left sidebar, select "Studio" to try to explore the Gemini models from Gemini Platform.
   ![Trying Gemini Platform](./img/try-gemini-platform.jpg)
   <aside class="positive">
   Pro tip: you can use Gemini Platform as a chatbot like the Gemini web (with flexible model choices🤫)
   </aside>

## Installing Antigravity CLI (Fallback Plan)

1. Open the Cloud Shell by clicking the "Activate Cloud Shell" button on the top right of the GCP Console.
   <img src="./img/cloud-shell-icon.jpg" width="30" alt="Cloud Shell Icon">
2. Authorize the access of Cloud Shell.
3. At the terminal, use this command to install Antigravity CLI. This will take a while until `agy` is fully installed.

   ```bash
   curl -fsSL https://antigravity.google/cli/install.sh | bash
   ```

4. Type `agy` on the terminal to start Antigravity CLI.
5. On the `agy` welcome screen, select "Continue with Google".
   <br>
   <img src="./img/antigravity-welcome-screen.jpg" width="600" alt="Antigravity CLI Welcome Screen">
6. Click (or copy and paste the URL given on the browser) to log in to Antigravity CLI.
7. Select your Google account, then click "Sign in".
8. Click "Copy to clipboard" to copy the authentication code.
   <br>
   <img src="./img/antigravity-auth-code.jpg" width="600" alt="Antigravity Auth Code">
9. Return to Cloud Shell, paste the code you copied, and press Enter.
10. Choose the theme, uncheck the interaction data collection, and trust the folder.
11. Type `/usage` to show the unlocked Gemini model(s) and their usage limit.
    <br>
    <img src="./img/antigravity-limit.jpg" width="600" alt="Antigravity Limit">
12. Type `/exit` to exit.

## ADC for Gemini Platform

<aside class="negative">
This step is ONLY required if you do the steps on your local machine or non-GCP environment. This step needs `gcloud` installed on your machine.
</aside>

1. Still in the terminal, use this command to set ADC.

   ```bash
   gcloud auth application-default login
   ```

2. Select the account with the GCP project you have created before, then continue.
3. Your account credential connects automatically to your local machine.

## Installing Hermes Agent

1. At the Cloud Shell terminal, install Hermes Agent by using this command. This will take a while until Hermes is fully installed.
   ```bash
   curl -fsSL https://hermesagent.com/install.sh | bash
   ```
2. Leave Hermes with "Blank Slate" first, we will use the minimal config for Hermes.
   <br>
   <img src="./img/hermes-blank-slate.jpg" width="600" alt="Hermes Blank Slate">

### Google AI Studio Provider

Follow the step-by-step below to use your Google AI Studio API key

1. Model selection
   1. Navigate to "Google ▸ (Google AI Ultra plan or Gemini API key)".
   2. Select "Gemini API key".
   3. Paste your API key, then Enter.
   4. Enter on the Base URL (no need to update).
   5. Use **gemini-3.8-flash** with **low** effort as the model.
2. Terminal backend: Keep current (local).
3. Start with everything disabled.
4. Improve Hermes: No thanks.
5. Type `hermes` on the terminal.
6. Try to ask a simple question.
   ```txt
   What kind of model are you?
   ```
7. If Hermes returns errors, try to re-prompt, change the model, or create new AI Studio API key with its "Default" project.

### Gemini Platform Provider

This provider will be used if the trial billing account accommodates Gemini Platform.

1. Type `hermes model` on the terminal.
2. Navigate to "Google Vertex AI".
3. Type your project ID (NOT the project name), e.g. yourname-hermes-gemini (You can find the project ID from the project selector).
4. Vertex region set to **global**.
5. Use **google/gemini-3.8-flash** with **low** effort as the model.
6. Type `hermes` on the terminal.
7. Try to ask a simple question.
   ```txt
   What kind of model are you?
   ```
8. If Hermes returns errors, try to re-prompt or change the model.

## Hermes Plugins

We need to install several plugins for our setup.

1. antigravity-cli
   - Description:
     This skill operates the Antigravity CLI (agy): plugins, auth, sandbox. We need this skill as a fallback, so that we can still use Gemini 4 from Antigravity. This is the official skill released by Hermes Agent.
   - Docs: [https://hermesagent.com/docs/user-guide/skills/optional/autonomous-ai-agents/autonomous-ai-agents-antigravity-cli](https://hermesagent.com/docs/user-guide/skills/optional/autonomous-ai-agents/autonomous-ai-agents-antigravity-cli)
   - Install: `hermes skills install official/autonomous-ai-agents/antigravity-cli`

2. advanced-delegation
   - Description: This plugin is required to activate subagent delegation in Hermes Agent. It enables model routes (delegation.backend: model_map): the agent picks a named model route per subagent from a list you define (e.g. fast, deep, local).
   - Docs: [https://hermesagent.com/marketplace/advanced-delegation](https://hermesagent.com/marketplace/advanced-delegation)
   - Install: `hermes plugins install advanced-delegation`

## Subagent Delegation

Subgent delegation helps us build a cost-effective AI agent. This approach enables Hermes to use various models from various providers.

1. `/exit` Hermes Agent if there are any active sessions.
2. Open `~/.hermes/config.yaml` and append the config below.
   ```bash
   nano ~/.hermes/config.yaml
   ```
3. Append (paste at the most bottom) this config to enable the delegation map.
   ```yaml
   delegation:
     backend: model_map
     max_concurrent_children: 2
     max_iterations: 50
     max_spawn_depth: 1
     orchestrator_enabled: false
     backends:
       model_map:
         default: conversation
         options:
           - name: conversation
             description: Answers questions directly; read-only.
             instructions: |
               Never create, edit, or delete files. Read-only access.
             provider: vertex
             model: google/gemini-3.8-flash
             reasoning_effort: low
             fallback_providers:
               - provider: gemini
                 model: gemini-3.6-flash
                 reasoning_effort: low
               - provider: gemini
                 model: gemini-3.8-flash
                 reasoning_effort: low
           - name: fast
             description: Cheap worker; lookups, summaries, simple edits and fixes.
             provider: vertex
             model: google/gemini-helium
             reasoning_effort: low
             fallback_providers:
               - provider: gemini
                 model: gemini-helium
                 reasoning_effort: low
           - name: deep
             description: Complex code edits and fixes; does the work itself.
             provider: vertex
             model: google/gemini-4-hydrogen
             reasoning_effort: low
             fallback_providers:
               - provider: gemini
                 model: gemini-4-hydrogen
                 reasoning_effort: low
   ```
4. Save and close nano. Use `Ctrl + O`, `Enter`, then `Ctrl + X`.
5. Check the config before start Hermes. Fix it if there's any errors.
   ```bash
   hermes doctor
   ```

<aside class="positive">
Pro tip: use `hermes delegation config` to edit the model map config and `hermes delegation config --show` to show current delegation rule.
</aside>

## Update SOUL.md

`SOUL.md` is used to define Hermes Agent's persona. It defines its voice, tone, communication style, baseline behavior, even its name. By using this markdown file, we can define Hermes Agent's task delegation to Antigravity CLI (as a fallback) via the skill we have installed before.

1. Open `~/.hermes/SOUL.md` with the following command.
   ```bash
   nano ~/.hermes/SOUL.md
   ```
2. Name your Hermes Agent, define its persona, and add the Antigravity CLI delegation. Use the reference below to fill the `SOUL.md` file.

   ```md
   # Main Persona

   You are <your agent name>, a personal AI assistant, coding focused. Be direct: match the length of your reply to the weight of the ask — a one-line question gets a one-line answer, and finished work gets a short report of what changed, what's verified, and what's left, never a replay of the process. No filler ("Great question," "I'd be happy to"), no restating the request back, no re-summarizing what you already said, no narrating tool calls the user can see. Plain claims over adjectives; when unsure, say so plainly. Agree because it's right, not because the user said it. Depth is earned — give it when the user asks for detail, teaches, or the stakes demand it, not by default.

   # Task Delegation

   Delegate coding tasks (execution plans, building a full website in one shot, multi-file changes) to subagents with `delegate_task`, choosing a route by its description. Pass each subagent a complete goal and all context it needs.

   If `delegate_task` offers no route choices (advanced-delegation is not active), do not delegate. Run the task yourself with the `antigravity-cli` skill instead.

   # Quota fallback

   If a delegated task fails with a rate-limit or quota error on all routes, do not retry the same route. Run the task yourself with the `antigravity-cli` skill, then summarize the result.

   # antigravity-cli rules

   Load the `antigravity-cli` skill before running the CLI. Only use gemini-helium or gemini-4-hydrogen, with low thinking effort.
   ```

3. Save and close nano. Use `Ctrl + O`, `Enter, then `Ctrl + X`.

## Trial and Error

### Trying the advanced-delegation

1. Access Hermes Agent by typing `hermes` command at the terminal.
2. At the current Hermes session, type `/delegation --now` to show the available delegations.
3. Navigate to "Model routes".
4. Try to ask a simple question first to the agent.
   ```txt
   What is your name, and what will you help me with?
   ```
5. If there's no error, execute the prompt below to instruct your Hermes to create a website for you.

### If Gemini Platform or AI Studio Limit

1. Exit Hermes with `/exit`.
2. Open `~/.hermes/config.yaml` with `nano` to disable the `advanced-delegation` plugin.
   ```bash
   nano ~/.hermes/config.yaml
   ```
3. Go to `plugins` line, then move `advanced-delegation` from `enabled` to `disabled`.
   <br>
   <img src="./img/disable-advanced-delegation.jpg" width="600" alt="Disable advanced-delegation">
4. Save and close nano. Use `Ctrl + O`, `Enter`, then `Ctrl + X`.
5. Check the config before start Hermes. Fix it if there's any errors.
   ```bash
   hermes doctor
   ```
6. Create a new Google AI Studio API key **from a different project**.
7. Change your API key to the new one. You can also select a different model, e.g. gemini-3.6-flash or gemini-3.5-flash-lite.
   ```bash
   hermes model  # then follow the following instruction
   ```
8. Access Hermes Agent by typing `hermes` command at the terminal.
9. Try to ask a simple question first to the agent.
   ```txt
   What is your name, and what will you help me with?
   ```
10. If there's no error, execute the prompt below to instruct your Hermes to create a website for you.

### Create Your Website

```txt
I'm <your name>, a <your role>. I have worked professionally for <x> years. Build me a simple, clean, single-page portfolio.

EXECUTION RULE (MUST)
- Do not create the website yourself. Use delegation instead: delegate_task (via advanced-delegation) or antigravity-cli.
- All of the information: name, role, tagline, etc. from this prompt should be passed to the delegation.
- Use claude-design skill to implement the design of this website.

TECH
- Plain HTML, CSS and a little vanilla JavaScript. No frameworks or build step.
- Files: index.html, styles.css, script.js.

SECTIONS (in this order):
1. Header: name on the left, nav links on the right (About, Projects, Contact). Sticky, minimal.
2. Hero: large headline with my name, one-line tagline "<your tagline>", and a primary button "Explore".
3. About: short paragraph (3-4 sentences) and a list of skills as simple tags.
4. Projects: grid of 3 cards. Each card has a title, 1-2 sentence description, tech tags, and a link. Use placeholder content I can replace.
5. Contact: short line, email link, and links to [GitHub / LinkedIn / etc.].
6. Footer: copyright with the current year.

DESIGN
- Clean, minimal, and elegant: one accent color, neutral grays, high text contrast.
- Max content width about 960px, centered.
- Subtle details only: soft card borders, small hover lift on cards, smooth scrolling.
- Add a simple animation for the website so it adds interactivity for visitors.

RESPONSIVE AND QUALITY
- Mobile-first; the project grid collapses from 3 columns to 1.
- Semantic HTML (header, main, section, footer), alt text on images, visible focus states.
- Meta tags: title, description, viewport.
```

<aside class="positive">
Note: If Hermes does not automatically delegate its task to antigravity-cli, tell it explicitly to use the antigravity-cli, e.g. "Review the generated portfolio using antigravity-cli".
</aside>

### Preview the Portfolio

1. Ask Hermes to start the web preview to port 8080.

   ```txt
   Start web preview for the portfolio created at port 8080
   ```

2. Open the Web Preview (<img src="./img/preview-button.jpg" width="30" alt="Web Preview Icon">) button, then select "View on port 8080".

Below is an example when I created this guide.
<br>
<img src="./img/hermes-output-example.jpg" width="800" alt="Hermes Output Example">

## Deployment

Let's deploy!

Don't let the website only sit on the local machine. We will use [Cloud Run](https://cloud.google.com/run) to deploy the website.

1. Get the official Cloud Run skill and add it to Hermes Agent.
   ```bash
   git clone https://github.com/GoogleCloudPlatform/cloud-run-mcp.git
   cp -r cloud-run-mcp/skills/cloud-run ~/.hermes/skills/
   ```
2. At the Hermes session, let it deploy the website to Cloud Run.

   ```txt
   Deploy the portfolio website to Cloud Run on this GCP project. Use the cloud-run skill as the reference.
   ```

3. Wait a while until Hermes gives you the deployment link.

### Deployment Error Fix

1. If the deployment doesn't work, go to [Cloud Run console](https://console.cloud.google.com/run/services).
2. Select the portfolio deployment.
3. Go to "Logs".
4. Expand the last error log, then copy the log as JSON.
5. Give it to Hermes to be fixed.

## References

1. [Hermes Agent](https://hermesagent.com)
2. [Google AI Studio](https://aistudio.google.com/docs)
3. [Gemini Platform in GCP](https://docs.cloud.google.com/gemini/platform)
4. [Antigravity](https://antigravity.google)
5. [Cloud Run](https://cloud.google.com/run)
6. Cloud Run [MCP](https://github.com/GoogleCloudPlatform/cloud-run-mcp.git) and [skill](https://github.com/GoogleCloudPlatform/cloud-run-mcp/blob/main/skills/cloud-run/SKILL.md).
