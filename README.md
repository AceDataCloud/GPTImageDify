# GPT Image for Dify: step-by-step guide

**Advanced image options (0.0.10):** GPT Image 2.5/2.6 models can use `xhigh` or `max` quality. GPT Image 2.6 also offers composition complexity and GIF output with optional frame count and duration. Static 2.6 edits can use a transparent PNG annotation layer matching the first reference image. GIF cannot be combined with annotation, output compression or partial images. Check model access and current pricing before running a workflow; the installed Marketplace version may differ from this author release.

**Model catalog update (0.0.6):** generation and editing now include all 24 model IDs in their published API definitions, including GPT Image 2.6 Flare/Sunburst, the explicit 2.5 reverse variants, and Nano Banana 2.1. The default remains `gpt-image-2`; existing workflows are unchanged. Check the installed Marketplace version before expecting the expanded list.

The daily source synchronization reads public API metadata, updates both Dify selectors and the runtime validation enums, runs the normal tests, and opens a Dev-bot PR with a version bump. Official Marketplace review and installation of the published update are still required. No generation is performed by synchronization. Maintainers can run `python scripts/sync_model_catalog.py --refresh` or use `--check` for an offline parity check.

**GPT Image** is the independently installable Ace integration, not an official GPT Image account or endorsement. The plugin is free; service requests follow your Ace account permissions and current pricing.

**Version 0.0.4 guide:** the explicit provider label, Marketplace `image` category and in-product Applications link apply when this version is installed. Check the version in your workspace and the [Marketplace entry](https://marketplace.dify.ai/plugin/acedatacloud/gpt_image); an older public or installed package may show the previous label. Existing screenshots are real historical interface captures, not screenshots of this metadata update.

Generate one image from a prompt. This guide takes you from your first API key to the result in a Dify Workflow. Screenshots use Dify CE 1.17.1 in English; later versions may move the same controls.

[Read in Simplified Chinese](https://github.com/AceDataCloud/GPTImageDify/blob/main/readme/README_zh_Hans.md) · [API and pricing](https://platform.acedata.cloud/models?utm_source=dify&utm_medium=referral&utm_campaign=evergreen&utm_content=gptimagedify_readme_pricing)

## 1. Install the correct plugin

Open [GPT Image by acedatacloud](https://marketplace.dify.ai/plugin/acedatacloud/gpt_image) in Dify Marketplace. Check the author is **acedatacloud**, choose **Install**, and select your Dify workspace. In your Dify workspace, open **Integrations → Tools → Tool Plugin** and select **GPT Image**. Its card should say **From Marketplace**.

If your Dify server cannot open Marketplace, ask its administrator to enable outbound access and plugin installation. The plugin needs HTTPS to `api.acedata.cloud`.

![Installed plugin in Dify](https://raw.githubusercontent.com/AceDataCloud/GPTImageDify/87dd8342fe7cfbe7a1614652147c535dddc7bd68/_assets/tutorial/01-installed.png)

## 2. Get an API key with the correct access

1. Sign in at [Ace Data Cloud → Applications](https://platform.acedata.cloud/console/applications?utm_source=dify&utm_medium=referral&utm_campaign=evergreen&utm_content=gptimagedify_readme_api_key).
2. Find **General application**. Its API key can access multiple services your account is entitled to use. A service-specific key is limited to that service. For this tutorial, check **OpenAI generation** access and current pricing/balance before generating.
3. If the **General application** card shows no key, select **Create API Key** first. Then click the copy icon marked **1** below to reuse the selected key. To create a separate Dify key, click **Manage Keys** marked **2**, then **Create**.

![Copy an existing API key or open Manage Keys](https://raw.githubusercontent.com/AceDataCloud/GPTImageDify/87dd8342fe7cfbe7a1614652147c535dddc7bd68/_assets/tutorial/get-api-key-en.png)

4. For a separate key created through **Manage Keys**, give it a name, such as `Dify tutorial`. Set expiration and usage/API restrictions only as needed, then click **Create**. Return to the key list or application card and copy the key. If **Allowed APIs** is enabled, include both the generation and task-query APIs used here: `/openai/images/generations`, `/openai/tasks`.

![Create an optional separate key](https://raw.githubusercontent.com/AceDataCloud/GPTImageDify/87dd8342fe7cfbe7a1614652147c535dddc7bd68/_assets/tutorial/create-api-key-en.png)

Copy only the token string. Do not add `Bearer `, quotation marks, or the screenshot's redacted characters. A platform management token (for example, a `platform-...` token) is not the generation API key this plugin expects. Confirm service access and a sufficient balance before the first run.

## 3. Authorize GPT Image in Dify

1. Open **Integrations → Tools → Tool Plugin → GPT Image**.
2. Click **API Key Authorization Configuration**. If an authorization already exists, click **1 Authorization** first, then the configuration button.
3. Enter an **Authorization Name**, such as `Ace Data Cloud`, and paste the copied token into **Ace Data Cloud Bearer Token**.
4. Choose who may use the credential and click **Save**. Never put a key in a prompt or workflow export.

![Dify tool authorization dialog](https://raw.githubusercontent.com/AceDataCloud/GPTImageDify/87dd8342fe7cfbe7a1614652147c535dddc7bd68/_assets/tutorial/02-authorize.png)

## 4. Build your first Workflow

Open **Studio → Create → Create from Blank → Workflow**, name it, and create this path by dragging from each node's right connector to the next node:

**Start → GPT Image Generate Image → GPT Image Retrieve Task → Output**.

Use the **+** button to add a **Tool**, select this plugin, and choose the exact action above. Rename the generation node **GPT Image** and the query node **Retrieve completed task** to match the screenshots. Leave Start inputs empty for this fixed first example. Keep **Retry on Failure** off on the generation node.

![Workflow connections](https://raw.githubusercontent.com/AceDataCloud/GPTImageDify/87dd8342fe7cfbe7a1614652147c535dddc7bd68/_assets/tutorial/03-workflow.png)

Select **GPT Image Generate Image** and set these fields. Leave unmentioned optional fields empty.

| Dify field | First-run value |
|---|---|
| Model (`model`) | `gpt-image-2` |
| Image size (`size`) | `1024x1024` |
| Quality (`quality`) | `low` |
| Image count (`count`) | `1` |

**Prompt** (`prompt`):

```text
A single blue paper sphere on a plain cream background, clean studio photograph, no text. Dify integration test.
```

Start with the verified `gpt-image-2` example. For another model, check its access, price and limits. To edit, choose **GPT Image Edit Image**, provide your accessible HTTPS reference image URL(s) in **Reference image URLs**, and a new prompt. Keep the task-query wiring below.

![Fill the generation or search parameters](https://raw.githubusercontent.com/AceDataCloud/GPTImageDify/87dd8342fe7cfbe7a1614652147c535dddc7bd68/_assets/tutorial/03-configure.png)

## 5. Wait for the same task and map the result

Select **GPT Image Retrieve Task**. In **Task ID**, click the variable picker (or type `/`) and choose **GPT Image → task_id**. It must be the output variable from the generation node, not its name typed as plain text. Set **Wait up to seconds** to `240`; leave Trace ID empty for this example.

![Task ID variable binding](https://raw.githubusercontent.com/AceDataCloud/GPTImageDify/87dd8342fe7cfbe7a1614652147c535dddc7bd68/_assets/tutorial/04-task-id.png)

Select **Output**, click **+** to add output fields, and choose the variables below from **Retrieve completed task**:

| Output name | Select from query node | Type |
|---|---|---|
| status | status | String |
| success | success | Boolean |
| task_id | task_id | String |
| media_urls | media_urls | Array[String] |
| result | result | Object |

![Map the query outputs](https://raw.githubusercontent.com/AceDataCloud/GPTImageDify/87dd8342fe7cfbe7a1614652147c535dddc7bd68/_assets/tutorial/05-output.png)

Click **Test Run → Start Run**. Generation may finish before the bounded wait expires; otherwise `status=pending` is normal. **Do not rerun the whole workflow while it is pending**, because that submits a new generation. Copy its task ID and create a separate **Start → GPT Image Retrieve Task → Output** workflow with that ID and a wait of 0 or 240. Query the same ID until `status=succeeded` and `success=true`; then open the links in `media_urls`. A green Dify workflow alone is not proof that the service task finished.

## 6. Check the expected output

A completed result has this shape (the URL below illustrates the field; use your own returned URL):

```json
{
  "status": "succeeded",
  "success": true,
  "media_urls": [
    "https://.../result.png"
  ]
}
```

![Actual completed Dify result](https://raw.githubusercontent.com/AceDataCloud/GPTImageDify/87dd8342fe7cfbe7a1614652147c535dddc7bd68/_assets/tutorial/06-result.png)

Actual run example; your task ID and media URL will differ.

## Troubleshooting

| What you see | What to do |
|---|---|
| Authorization fails / 401 or 403 | Copy the full API token, remove `Bearer `, check service access, balance, expiration and Allowed APIs. |
| Invalid parameter / 400 | Copy the exact example model, action, resolution and JSON shape. Do not combine unrelated action fields. |
| `pending` or an empty media list | Query the same task ID again. Never regenerate just to poll. |
| HTTP 429 | Wait, reduce concurrency and check service limits; do not enable automatic paid retries. |
| Timeout / 5xx / failed task | Inspect the original task or request history before resubmitting. Contact support with task/trace ID, never your key. |
| Media link will not load | Check the task is terminal and the returned link is accessible from the Dify server/browser. |

[Download the ready-to-import workflow](https://github.com/AceDataCloud/GPTImageDify/raw/refs/heads/main/docs/quickstart.dify.yml). Import it in Studio, then configure your own key; the file contains no credentials.

## Privacy, cost and support

The free plugin sends your chosen inputs and token to `api.acedata.cloud`; API calls follow current service pricing. Keys stay in Dify credential storage. See [Privacy](https://github.com/AceDataCloud/GPTImageDify/blob/main/PRIVACY.md). Only submit content you have permission to process.

[Source](https://github.com/AceDataCloud/GPTImageDify) · [Report a problem](https://github.com/AceDataCloud/GPTImageDify/issues) · dev@acedata.cloud · [Advanced capabilities](https://github.com/AceDataCloud/GPTImageDify/blob/main/CAPABILITIES.md). Development and test evidence live in the source repository, separate from this first-run guide.
