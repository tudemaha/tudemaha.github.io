author: Tude Maha
summary: This topic focuses on the usage of Gemini 4 to build subagent delegation in Hermes Agent. Subagent delegation selected to build a cost-effective AI agent by combining several AI models. This session covers Hermes Agent installation, installing necessary plugins, create the delegation model map, and trying the AI agent to build a simple website.
id: gemini-hermes-subagent
categories: codelab,markdown
environments: Web
status: Published
feedback link: https://linkedin.com/in/tudemaha

# Build Subagent Delegation with Hermes Agent Powered by Gemini 4

## Getting Started

### Overview

![DevFest Bali 2026](./img/dev-fest-2026.png)

[Hermes Agent](https://hermesagent.com) is a self-improving agent build by Nous Research. It has a built-in learning loop. It creates skill from experiences, improves them during use, and search form past conversation. In another way, the longer you use it, the better it will recongnize your workflow.

In this session, we will install the Hermes Agent and activate its subagent delegation to reach a cost-effective AI agent. Also, we will prepare the AI provider via [Gemini Platform](https://console.cloud.google.com/agent-platform) (if the trial billing account accomodates it), [Google AI Studio](https://aistudio.google.com/), and [Antigravity CLI](https://antigravity.google/product/antigravity-cli/) as a fallback.

Don't worry about your machine specification or internet quotas, most of your step will be done in GCP uisng the Cloud Shell Editor.

Let’s make this session a safe place to learn. Don’t hesitate to ask questions. If you have completed several steps, please feel free to assist other participants who might need help. **Let’s go together!**

### Prerequisites

1. Internet connection
2. 2FA activated on Google Account
3. Basic knowledge about GCP
4. Trial billing account for GCP (make sure you redeem it before joining the workshop)
5. A ton of enthusiasm🔥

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

## Create GCP Project

1. Go to `https://console.cloud.google.com`
2. Sign in to the Google account you used to redeem the trial billing account.
3. If you use GCP for the first time, check on Term of Services, then click “Agree and continue”.
4. Click the project picker on the top left, then click on “New project”.
   <br>
   <img src="./img/gcp-project-selection.png" width="400" alt="Project Selection">
5. Type the project name (e.g. yourname-hermes-gemini), choose your trial billing account, then click the “Create” button.
   <br>
   <img src="./img/hermes-create-project.png" width="600" alt="Create a Project on GCP">
6. After the project is created, select your new created project from the project picker.

## Enable Gemini Platform APIs

<aside class="negative">
This step will be included if the trial billing account accomodate the Gemini Platform.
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
3. At the terminal, use this command to install Antigravity CLI. This will take a while untill `agy` is fully installed.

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
9. Back to the Cloud Shell, paste the copied code before, then Enter.
10. Choose the theme, uncheck the interaction data collection, and trust the folder.
11. Type `/usage` to show the unlocked Gemini model(s) and their usage limit.
    <br>
    <img src="./img/antigravity-limit.jpg" width="600" alt="Antigravity Limit">
12. Type `/exit` to exit.

## ADC for Gemini Platform

<aside class="negative">
This step is ONLY required if you do the steps on your local machine or non-GCP environment. This step needs `gcloud` installed to your machine.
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
   <img src="./img/hermes-blank-slate.jpg" width="600" alt="Enable Gemini Platform APIs">

### Google AI Studio Provider

Follow the step-by-step below to use your Google AI Studio API key

1. Model selection
   1. Navigate to "Google ▸ (Google AI Ultra plan or Gemini API key)".
   2. Select "Gemini API key".
   3. Paste your API key, then Enter.
   4. Enter on the Base URL (no need to update).
   5. Use **gemini-4-hydrogen** with **low** effort as the model.
2. Terminal backend: Keep current (local).
3. Start with everthing disabled.
4. Improve Hermes: No thanks.
5. Type `hermes` on the terminal.
6. Try to ask a simple question.
   ```text
   What kind of model are you?
   ```
7. If Hermes return errors, try to re-prompt, change the model, or create new AI Studio API key with its "Default" project.

### Gemini Platform Provider

This provider will be used if the trial billing account accomodates Gemini Platform.

1. Type `hermes model` on the terminal.
2. Navigate to "Google Vertex AI".
3. Type your project ID (NOT the project name), e.g. yourname-hermes-gemini (You can find the project ID from the project selector).
4. Vertex region set to **global**.
5. Use **google/gemini-4-hydrogen** with **low** effort as the model.
6. Type `hermes` on the terminal.
7. Try to ask a simple question.
   ```text
   What kind of model are you?
   ```
8. If Hermes return errors, try to re-prompt or change the model.

## Hermes Plugins
