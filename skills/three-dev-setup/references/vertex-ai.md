# Vertex AI

Contents: [What goes through](#what-goes-through) ·
[Google's GenAI SDK](#googles-genai-sdk) ·
[Claude](#claude) ·
[Pydantic AI](#pydantic-ai) ·
[LangChain](#langchain) ·
[The OpenAI SDK](#the-openai-sdk) ·
[A host the app names](#a-host-the-app-names) ·
[Is the Google sign-in there?](#is-the-google-sign-in-there)

Everything in [wiring.md](wiring.md) holds here too. Vertex AI is the Gemini,
Claude, and open models Google Cloud serves. The app signs in with Google
credentials, the SDK sends a short-lived token, and the proxy forwards it.
There is no Vertex AI key: never ask for one, and never suggest storing one
in three.dev. This file holds every example these clients need: go by it, not
by the provider page, where the two differ.

## What goes through

- `X-Three-AI-Provider` is `vertex_ai`, whichever SDK calls it and whoever
  made the model.
- The proxy reads the project and location from the request's path
  (`/v1/projects/<project>/locations/<location>/...`) and calls that
  location's host. No address header and no question, except for
  [a host the app names](#a-host-the-app-names).
- **The project and location are the ones the app uses today.** Take them
  from its arguments or from the client it built, as below. Never write down
  a value you read or guessed: another location can change the price, where
  the data is processed, and whether the model exists.
- When the SDK drops the project and location, the call fails with
  `401 ai_provider_key_missing`.
- A client that uses a Vertex AI API key in place of a sign-in stays as it is:
  "Not connected: `<file>`, it calls Vertex AI with an API key, which this
  setup does not wire."

| The client | Do |
| --- | --- |
| `genai.Client()` in Python, `AnthropicVertex`, Pydantic AI, LangChain's `ChatGoogleGenerativeAI` 4.x, the OpenAI SDK | As below |
| Google's GenAI SDK in TypeScript, Go, or Java, `@anthropic-ai/vertex-sdk`, `@ai-sdk/google-vertex`, LiteLLM's `vertex_ai/` models, `ChatAnthropicVertex` | As [library-wiring.md](library-wiring.md) says. The path its check prints must hold the app's project and location |
| `vertexai`, `google-cloud-aiplatform`, LangChain's `ChatVertexAI` and `VertexAI` | Unchanged: they use gRPC by default. "Not connected: `<file>`, its Vertex AI library uses gRPC, which cannot go through three.dev." When the app's own code already sets `api_transport="rest"`, as library-wiring.md says |

## Google's GenAI SDK

The same `genai.Client()` calls the Gemini API or Vertex AI. The argument
`enterprise`, or its other name `vertexai`, decides, else the variable
`GOOGLE_GENAI_USE_ENTERPRISE` or `GOOGLE_GENAI_USE_VERTEXAI`. So build the
client as before and ask it: `client.vertexai` is true on Vertex AI under
either name.

With another base URL, the SDK ignores the project and location it would read
from variables or from the sign-in. Pass back the ones the first client
found:

```python
from google import genai
from google.genai import types

client = genai.Client()
three_dev_key = os.environ.get("THREE_DEV_API_KEY")
if three_dev_key:
    google_cloud = {}
    if client.vertexai:
        found = getattr(client, "_api_client", None)
        google_cloud = {
            "project": getattr(found, "project", None),
            "location": getattr(found, "location", None),
        }
    if all(google_cloud.values()):
        client = genai.Client(
            **google_cloud,
            http_options=types.HttpOptions(
                base_url="https://gate.three.dev",
                headers={
                    "X-Three-Api-Key": three_dev_key,
                    "X-Three-Use-Case": "support-assistant",
                    "X-Three-AI-Provider": "vertex_ai" if client.vertexai else "gemini",
                },
            ),
        )
```

- Repeat every other argument the app gives the client (`vertexai`,
  `enterprise`, `credentials`) and keep its HTTP options.
- A project or location the code sets is passed as the code has it. Read back
  only the one it does not set. When the code sets Vertex AI mode and both,
  nothing is read back: build the client once, in an `if`/`else` like
  [Claude](#claude)'s.
- When nothing in the code, the README, or a template can turn Vertex AI on,
  use [wiring.md](wiring.md#by-kind-of-app)'s example instead.
- `_api_client` is private to the SDK, and another version may not have it.
  Keep both `getattr` defaults and the `all(...)` test: with no project or no
  location, the client stays as the app built it, unrecorded and never broken.
  Check that the installed version has both. When it does not, report "Not
  connected: `<file>`, its Google SDK version does not show the project and
  location it uses."

## Claude

`AnthropicVertex` and `AsyncAnthropicVertex` find the project and region by
themselves (`ANTHROPIC_VERTEX_PROJECT_ID`, `CLOUD_ML_REGION`, the sign-in),
with any base URL. Add only the base URL and the headers. The base URL ends
in `/v1`, unlike `Anthropic`'s:

```python
from anthropic import AnthropicVertex

three_dev_key = os.environ.get("THREE_DEV_API_KEY")
if three_dev_key:
    client = AnthropicVertex(
        base_url="https://gate.three.dev/v1",
        default_headers={
            "X-Three-Api-Key": three_dev_key,
            "X-Three-Use-Case": "support-assistant",
            "X-Three-AI-Provider": "vertex_ai",
        },
    )
else:
    client = AnthropicVertex()
```

## Pydantic AI

Give the model's provider a client the wiring builds. For Gemini, the
provider is built as before, and the new client takes its project, location,
and timeout: Pydantic AI has a default location of its own.

```python
from google import genai
from google.genai import types
from pydantic_ai import Agent
from pydantic_ai.models.google import GoogleModel
from pydantic_ai.providers.google_cloud import GoogleCloudProvider

provider = GoogleCloudProvider()
three_dev_key = os.environ.get("THREE_DEV_API_KEY")
found = getattr(provider.client, "_api_client", None)
project = getattr(found, "project", None)
location = getattr(found, "location", None)
if three_dev_key and project and location:
    provider = GoogleCloudProvider(
        client=genai.Client(
            vertexai=True,
            project=project,
            location=location,
            http_options=types.HttpOptions(
                base_url="https://gate.three.dev",
                timeout=getattr(getattr(found, "_http_options", None), "timeout", None),
                headers={
                    "X-Three-Api-Key": three_dev_key,
                    "X-Three-Use-Case": "support-assistant",
                    "X-Three-AI-Provider": "vertex_ai",
                },
            ),
        )
    )
agent = Agent(GoogleModel("gemini-3.8-flash", provider=provider))
```

- Never put the three.dev key, use case, or provider in `extra_headers`. A
  run with its own `extra_headers` drops the agent's, and durable execution
  (Temporal and others) saves model settings, the three.dev key included.
- Never put the headers on an `http_client` given to the provider either: the
  provider does not renew one it did not build, and the app's second event
  loop fails.
- A project or location the code sets is passed as the code has it, and the
  tests stay, as for [Google's GenAI SDK](#googles-genai-sdk).
- Repeat the app's `credentials` and `retry_options` on the new client. An
  `http_client` the app passes goes in `HttpOptions(httpx_async_client=...)`,
  with no header added to it.
- The session ID goes in the run's `model_settings`, as
  `extra_headers={"X-Three-Session-ID": ...}`, with any `extra_headers` the
  agent or the run already has merged in.
- `GoogleProvider` on Vertex AI takes a `client` the same way. A model
  written as a string (`google-cloud:gemini-3.8-flash`) becomes, in the
  three.dev branch only, the `GoogleModel` above.

For Claude, the headers go on the Anthropic client the provider takes, as in
[Claude](#claude):

```python
from anthropic import AsyncAnthropicVertex
from pydantic_ai import Agent
from pydantic_ai.models.anthropic import AnthropicModel
from pydantic_ai.providers.anthropic import AnthropicProvider

three_dev_key = os.environ.get("THREE_DEV_API_KEY")
if three_dev_key:
    client = AsyncAnthropicVertex(
        base_url="https://gate.three.dev/v1",
        default_headers={
            "X-Three-Api-Key": three_dev_key,
            "X-Three-Use-Case": "support-assistant",
            "X-Three-AI-Provider": "vertex_ai",
        },
    )
else:
    client = AsyncAnthropicVertex()
agent = Agent(AnthropicModel("claude-sonnet-5-5", provider=AnthropicProvider(anthropic_client=client)))
```

## LangChain

`ChatGoogleGenerativeAI` uses Vertex AI when it gets `vertexai`, `project`,
or `credentials`, or when a variable says so. The model is built as before,
and its `client` is replaced as
[wiring.md](wiring.md#langchain-and-langgraph) says, with what the model's
own client found:

```python
from google.genai import Client
from google.genai.types import HttpOptions

llm = ChatGoogleGenerativeAI(model="gemini-3-flash-preview")
three_dev_key = os.environ.get("THREE_DEV_API_KEY")
if three_dev_key:
    on_vertex = llm.client.vertexai
    found = getattr(llm.client, "_api_client", None)
    api_version = getattr(getattr(found, "_http_options", None), "api_version", None)
    if on_vertex:
        settings = {
            "vertexai": True,
            "project": getattr(found, "project", None),
            "location": getattr(found, "location", None),
        }
    else:
        settings = {"api_key": llm.google_api_key.get_secret_value()}
    if api_version and all(settings.values()):
        llm.client = Client(
            **settings,
            credentials=llm.credentials if on_vertex else None,
            http_options=HttpOptions(
                base_url="https://gate.three.dev",
                api_version=api_version,
                headers={
                    **(llm.additional_headers or {}),
                    "X-Three-Api-Key": three_dev_key,
                    "X-Three-Use-Case": "support-assistant",
                    "X-Three-AI-Provider": "vertex_ai" if on_vertex else "gemini",
                },
                client_args=llm.client_args,
                async_client_args=llm.client_args,
            ),
        )
```

LangChain picks an API version of its own when the app sets none, so the
version is read from its client too. When any of them cannot be read, the
model stays as the app built it.

## The OpenAI SDK

The app's base URL is a Vertex AI host and a path that holds the project and
location. Only the host changes: the path stays as the app writes or builds
it. The token is the SDK's key and expires within the hour, so however the
app gets and renews it stays as it is.

```python
from openai import OpenAI

path = f"/v1/projects/{PROJECT}/locations/global/endpoints/openapi"
three_dev_key = os.environ.get("THREE_DEV_API_KEY")
if three_dev_key:
    client = OpenAI(
        base_url=f"https://gate.three.dev{path}",
        api_key=google_token,
        default_headers={
            "X-Three-Api-Key": three_dev_key,
            "X-Three-Use-Case": "support-assistant",
            "X-Three-AI-Provider": "vertex_ai",
        },
    )
else:
    client = OpenAI(base_url=f"https://aiplatform.googleapis.com{path}", api_key=google_token)
```

- **The host is built from a location read when the app runs**
  (`f"https://{LOCATION}-aiplatform.googleapis.com{path}"`): add one more
  header, `X-Three-AI-Provider-BaseURL`, with that same expression as its
  value. The example has none because its host is written out. The other
  cases are in [A host the app names](#a-host-the-app-names).
- Streamed calls also need [`stream_options`](wiring.md#every-wired-client).

## A host the app names

| Location | The host the proxy calls |
| --- | --- |
| `global` | `aiplatform.googleapis.com` |
| `us`, `eu` | `aiplatform.<location>.rep.googleapis.com` |
| A region | `<region>-aiplatform.googleapis.com` |

- The app writes that same host for the location in its path: no address
  header.
- The app writes another host of
  [provider-address.md](provider-address.md#the-providers-address)'s
  `vertex_ai` row, or builds the host from a location it reads when it runs:
  add `X-Three-AI-Provider-BaseURL` with the app's own base URL, whole, with
  no question, as that file says.
- A setting holds it (`ANTHROPIC_VERTEX_BASE_URL`, `GOOGLE_VERTEX_BASE_URL`,
  or the app's own): follow
  [an address read from a setting](provider-address.md#an-address-read-from-a-setting).
  Unset means the wiring above, with no address header.

## Is the Google sign-in there?

This takes the place of check-request.md's "Is the provider key there?" for a
client that signs in with Google credentials. They come from a file a
variable names, a login on the machine, or the cloud the app runs on. Never
open, list, or print a credentials file, and never print a token or run a
command that does (`gcloud auth print-access-token`). Ask Google's own
library, in the app's environment and from the directory it starts in.
`<loading>` is the one in check-request.md's "Is the provider key there?", and
`<filter>` the `sed` command that
[check-request.md](check-request.md#the-check-request) pipes to, whole:

```bash
.venv/bin/python -c "
try:
    <loading>
    import google.auth
    google.auth.default()
except BaseException as e:
    print('unset' if type(e).__name__ == 'DefaultCredentialsError' else 'error')
else:
    print('set')
" 2>/dev/null | <filter>
```

In Node the call is `new GoogleAuth().getApplicationDefault()` from
`google-auth-library`, and in Go `google.FindDefaultCredentials`. When the
app's code hands the client its credentials, ask that code, as
check-request.md says for a key.

- `set` or `error`: send the check. It may still stop before it is sent
  because the sign-in expired (`RefreshError`, "Reauthentication is needed"):
  treat that as `unset`.
- `unset`: follow check-request.md's "No provider key here", reports
  included, with this opening and first choice:

> Your code is wired for three.dev, but I can't find a Google Cloud sign-in here, so I can't test it. What should I do?
>
> 1. **Sign in to Google Cloud** the way you do for this app, or with `gcloud auth application-default login`, then tell me to go on. I'll send one test request.

  In its later lines, "a Google Cloud sign-in" stands for the key's name:
  "Not verified: there is no Google Cloud sign-in on this machine."
- A 403 from Google means the sign-in works and lacks access to the project
  or the model: `test_failed`, "Not verified: Google refused the check
  request (`403`)." Never change the project, the location, or the model to
  get past it.
- To find `<env file>`, connect.md looks for the provider key's variable.
  Here, look for the one the code reads the project from, else
  `GOOGLE_APPLICATION_CREDENTIALS`.
