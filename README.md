![CrowdStrike Falcon](/images/cs-logo.png?raw=true)

# Foundry-JS Demo sample Foundry app

The Foundry-JS Demo sample Foundry app is a community-driven, open source project which serves as an example of an app which can be built using CrowdStrike's Foundry ecosystem. `foundry-sample-foundryjs-demo` is an open source project, not a CrowdStrike product. As such, it carries no formal support, expressed or implied.

This app is one of several App Templates included in Foundry that you can use to jumpstart your development. It comes complete with a set of preconfigured capabilities aligned to its business purpose. Deploy this app from the Templates page with a single click in the Foundry UI, or create an app from this template using the CLI.

> [!IMPORTANT]
> To view documentation and deploy this sample app, you need access to the Falcon console.

## Description

A comprehensive demonstration of the foundry-js JavaScript library (`@crowdstrike/foundry-js`) showcasing all major features and capabilities through an interactive web application. This demo provides working examples of core API features including FalconApi connection, event handling, workflow execution, collections CRUD operations, LogScale integration, API integrations, cloud functions, navigation utilities, modal management, and comprehensive error handling patterns.

Each feature has its own page in the app, with a working example and the matching API call. The Workflows page runs an on-demand workflow with the parameters you enter:

[![The Foundry-JS SDK demo app, with the Workflows page selected in the sidebar and a form that runs the Simple Greeting Workflow](images/foundryjs-demo-workflows.png)](images/foundryjs-demo-workflows.png)

## Prerequisites

* The Foundry CLI (instructions below).
* Node.js 22+ (needed if modifying the app's UI). See [Node.js](https://nodejs.org/) for installation instructions.
* Python 3.14+ (needed if modifying the app's functions). See [Python For Beginners](https://www.python.org/about/gettingstarted/) for installation instructions.
* [pre-commit](https://pre-commit.com/) for secret scanning

### Install the Foundry CLI

You can install the Foundry CLI with Scoop on Windows or Homebrew on Linux/macOS.

**Windows**:

Install [Scoop](https://scoop.sh/). Then, add the Foundry CLI bucket and install the Foundry CLI.

```shell
scoop bucket add foundry https://github.com/crowdstrike/scoop-foundry-cli.git
scoop install foundry
```

Or, you can download the [latest Windows zip file](https://assets.foundry.crowdstrike.com/cli/latest/foundry_Windows_x86_64.zip), expand it, and add the install directory to your PATH environment variable.

**Linux and macOS**:

Install [Homebrew](https://docs.brew.sh/Installation). Then, add the Foundry CLI repository to the list of formulae that Homebrew uses and install the CLI:

```shell
brew tap crowdstrike/foundry-cli
brew install crowdstrike/foundry-cli/foundry
```

Run `foundry version` to verify it's installed correctly.

## Getting Started

Clone this sample to your local system, or [download as a zip file](https://github.com/CrowdStrike/foundry-sample-foundryjs-demo/archive/refs/heads/main.zip) and import it into Foundry.

```shell
git clone https://github.com/CrowdStrike/foundry-sample-foundryjs-demo
cd foundry-sample-foundryjs-demo
```

Set up secret scanning:

```shell
pip install pre-commit
pre-commit install
```

Log in to Foundry:

```shell
foundry login
```

Select the following permissions:

- [x] Create and run RTR scripts
- [x] Create, execute and test workflow templates
- [x] Create, run and view API integrations
- [x] Create, edit, delete, and list queries

Deploy the app:

```shell
foundry apps deploy
```

> [!TIP]
> If you get an error that the name already exists, change the name to something unique to your CID in `manifest.yml`.

Once the deployment has finished, you can release the app:

```shell
foundry apps release
```

Next, go to **Foundry** > **App catalog**, find your app, and install it. Navigate to **Foundry** > **Apps** in your Falcon Console, find "Foundry-JS Demo" in your app list, and click to open the interactive demonstration.

## About this sample app

The **Foundry-JS Demo** is a comprehensive reference implementation showcasing the full capabilities of the foundry-js JavaScript library. This sample application serves as both a learning resource and a practical starting point for developers building Foundry applications.

### Key Components

- **Interactive UI Pages**: Built with React 19, React Router 7, and Tailwind CSS, featuring the official foundry-js JavaScript library
- **Python Cloud Function**: A simple greeting function that demonstrates basic serverless capabilities with workflow integration
- **API Integrations**: JSONPlaceholder API for testing external service integration
- **Collections**: Demo collection for showcasing CRUD operations with structured data
- **LogScale Queries**: Saved searches demonstrating user activity monitoring
- **Workflows**: Simple greeting workflow template for automation examples

### UI development

The UI page lives in `ui/pages/foundryjs-demo` and uses [pnpm](https://pnpm.io/) and [Vite](https://vitejs.dev/). Foundry serves the production build in `src/dist`, which is committed to this repo, so rebuild it after you change the UI.

```shell
cd ui/pages/foundryjs-demo
pnpm install
pnpm run build      # production build to src/dist
pnpm run watch      # rebuild src/dist on every change
pnpm run showcase   # component showcase at http://localhost:8081/showcase.html
pnpm run lint
pnpm test
```

Showcase mode renders the presentational components outside Falcon, with mock data in place of Foundry API responses and dummy handlers, so you can work on the UI without deploying. Use `foundry ui run` to test the page against a real Falcon console.

The app uses React Router's `HashRouter`, so routes look like `#/events` and `#/navigation`, which works inside Foundry's iframe. To sync URLs with the Falcon console, it calls `falcon.navigation.navigateTo()`. The Navigation page in the app shows how.

### Features Demonstrated

**Core API Features:**
- **FalconApi Connection**: Initialize and establish connection to Falcon console
- **Event Handling**: Receive and process context data from Falcon console
- **Workflow Execution**: Execute on-demand workflows and retrieve results
- **Collections CRUD**: Complete Create, Read, Update, Delete operations on Foundry collections
- **LogScale Integration**: Write events, execute dynamic queries, and run saved searches

**Advanced Features:**
- **API Integrations**: Call external APIs through configured OpenAPI specifications
- **Cloud Functions**: Execute Foundry serverless functions with various HTTP methods
- **Navigation Utilities**: Handle internal hash-based routing and external navigation
- **Modal Management**: Open and close modals within the Falcon console
- **Error Handling**: Comprehensive error handling patterns and user feedback

### Educational Value

Each feature demonstration includes:
- **Interactive Forms**: Input fields to test different parameters
- **Example Buttons**: Pre-filled examples for quick testing
- **Real-time Results**: Live display of API responses
- **Error Handling**: Clear error messages and debugging information
- **Code Examples**: Comprehensive documentation through working code

### Target Audience

This demo is designed for:
- Developers new to the Foundry platform
- Teams building custom Foundry applications
- Security engineers exploring Foundry automation capabilities
- Anyone seeking comprehensive SDK documentation through code examples

## Foundry resources

- [Falcon Foundry documentation](https://docs.crowdstrike.com/access?ft:originId=c3d64B8e)
- [Getting started with Falcon Foundry](https://docs.crowdstrike.com/access?ft:originId=ae43a973)

## Secret Scanning

This repository enforces secret scanning on every commit via the [pre-commit](https://pre-commit.com/) framework using [betterleaks](https://github.com/betterleaks/betterleaks), a tool that detects secrets and credentials in source code before they are committed.

### Setup

```bash
# Install pre-commit (run once)
brew install pre-commit

# Register the git hook (run once after cloning)
pre-commit install
```

### How it works

On each `git commit`, betterleaks scans all staged files for secrets and credentials.

| Scenario | Result |
|----------|--------|
| Secret detected in staged files | Commit blocked |
| No secrets found | Commit allowed |
| pre-commit not installed | No hook runs (secrets not scanned) |

**Bypass (false positives only):**
```bash
git commit --no-verify
```

---

<p align="center"><img src="/images/cs-logo-footer.png"><br/><img width="300px" src="/images/adversary-goblin-panda.png"></p>
<h3><p align="center">WE STOP BREACHES</p></h3>