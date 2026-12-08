# Foundry-JS Demo

An interactive tour of the foundry-js JavaScript library (`@crowdstrike/foundry-js`) inside the Falcon console. Each page in the app demonstrates one feature with a working example you can run: reading console events, running an on-demand workflow, creating and editing collection records, writing and querying events in Falcon LogScale, calling an API integration, invoking a cloud function, navigating, and opening modals.

## Prerequisites

- **Falcon Foundry, Falcon Insight, Falcon Next-Gen SIEM, or Charlotte Agentic SOAR.** Any one of these [lets you install Falcon Foundry apps](https://docs.crowdstrike.com/access?ft:originId=y3b1305d). The base [execution entitlement tier](https://docs.crowdstrike.com/access?ft:originId=oe5fed33) includes 10,000 action executions a month.
- **Network access.** The API Integrations page calls the public JSONPlaceholder test API at `https://jsonplaceholder.typicode.com`. It needs no account or credentials, so the install doesn't ask for any.
- **Scopes.** The app asks for `api-integrations:read` to call its JSONPlaceholder integration, and `app-logs:read` and `app-logs:write` to write events to its own Falcon LogScale repository and query them on the LogScale page.
- **Roles.** Installing needs App User, App Developer, or Falcon Administrator. The app defines no roles of its own, so anyone in the CID can use it once it's installed.

## Install and use

1. Open the app in **Falcon Foundry > App catalog** and click **Install now**.
2. Accept the permissions and click **Save and install**.
3. Open **Foundry-JS Demo** from the Falcon navigation.
4. Pick a feature in the sidebar. Each page has a form with example values and shows the live response, so you can see what the library returns before you write your own code.

The install also adds the **Simple Greeting Workflow**, the **Recent User Logins** saved search, and the `demo_items` collection that the Workflows, LogScale, and Collections pages use.

The source code for this app is on GitHub: <https://github.com/CrowdStrike/foundry-sample-foundryjs-demo>.
