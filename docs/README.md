# Sales Lead Routing Workflow

A workflow template that starts a run for an inbound lead and asks a reviewer to approve an outreach draft.

## Contents

1. [Quick start](#1-quick-start)
2. [What it does and does not do](#2-what-it-does-and-does-not-do)
3. [Requirements](#3-requirements)
4. [Install and configure](#4-install-and-configure)
5. [Troubleshooting](#5-troubleshooting)
6. [What it stores and where it sends data](#6-what-it-stores-and-where-it-sends-data)
7. [Limits](#7-limits)
8. [Placeholders](#8-placeholders)

## 1. Quick start

The package holds workflow templates only. It declares no function and no route, so there is no code example: you activate a template.

1. Install the extension in your project.
2. Open the **Sales lead routing** draft.
3. Map the **Outreach draft reviewer** slot to a role.
4. Activate the workflow.
5. Start it with `leadEmail`, `source` and `formFields`.

## 2. What it does and does not do

**Sales lead routing** (`sales_lead_routing`)

- Trigger: manual. An operator starts it with `leadEmail`, `source` and `formFields`.
- Step 1: asks the person mapped to the **Outreach draft reviewer** slot to review.

Map the slot to a role before activating.

**Not included.** Enrichment, scoring, routing, CRM lead creation, the accept or reroute request, draft generation, sending and the follow-up cadence are not part of the template. Add them on the workflow canvas.

## 3. Requirements

- A project with the extension installed.
- A role to map to each approver slot: **Outreach draft reviewer**.
- No credential, no external account and no permission.

## 4. Install and configure

Install the extension in your project. It declares no permission and has no setting.

| Feature flag | Scope | Default | Description |
|---|---|---|---|
| `enable_outreach_draft` | project | on | Generate a personalized outreach email draft for Maker-Checker review. |

No template step reads a feature flag.

## 5. Troubleshooting

| You see | Cause | Fix |
|---|---|---|
| The workflow cannot be activated as drafted | An approver slot has no role. | Map every approver slot to a role. |
| The reviewer is asked to review and no draft is generated | Draft generation is not part of the template. | Add it on the workflow canvas. |
| A step you expect does not run | The step is not part of the template (section 2). | Add it on the workflow canvas. |

## 6. What it stores and where it sends data

The package declares no tables, functions or permissions of its own, and the template writes no collection rows. The templates call no vendor host.

## 7. Limits

The package declares no rate limit, payload cap or quota.

## 8. Placeholders

| Placeholder | Meaning |
|---|---|
| none | This page uses no placeholder. |
