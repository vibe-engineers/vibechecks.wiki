# Overview

Welcome to the package tutorial! **VibeChecks** is a library that brings the power of LLMs into your code's control flow, allowing you to create "vibe checks" for conditional statements. It's built on top of `vibetools` and is designed to be just as lightweight and straightforward.

# Installation

**VibeChecks** is published on [**pypi**](https://pypi.org/project/vibechecks/) and can be easily installed with:
```
python3 -m pip install vibechecks
```

# Import

The `vibechecks` library provides a single primary export, `VibeCheck`. However, you will also need to import components from `vibetools` to configure it.

```python
# Import from vibechecks
from vibechecks import VibeCheck

# Imports from vibetools needed for configuration
from vibetools import VibeConfig
from vibetools import VibeInputTypeException
from vibetools import VibeLlmClientException
from vibetools import VibeLlmApiException
from vibetools import VibeResponseParseException
from vibetools import VibeTimeoutException
```

# The `VibeCheck` Class

The `VibeCheck` class is the core component of this library. It acts as a callable object that uses an LLM to evaluate whether a given statement is true or false.

## Initialization

To create a `VibeCheck` instance, you need to provide an LLM client (like from OpenAI or Gemini), a model name, and optionally, a `VibeConfig` object.

| Parameter | Type                          | Description                                             |
| :-------- | :---------------------------- | :------------------------------------------------------ |
| `client`  | `openai.OpenAI` or `google.genai.Client` | An instance of the backend LLM client.                 |
| `model`   | `str`                         | The name of the LLM model to use (e.g., "gpt-4").      |
| `config`  | `VibeConfig` or `dict`        | Optional configuration for the underlying `vibetools` client. |

## Usage

Once initialized, you can use the `VibeCheck` instance like a function, passing it a string statement you want to evaluate. It will return `True` or `False` based on the LLM's assessment.

### Example

Here's a complete example of how to use `VibeCheck` to verify a user's input.

```python
import os
from openai import OpenAI
from vibetools import VibeConfig
from vibechecks import VibeCheck

# 1. Initialize the OpenAI client
# Make sure you have your OPENAI_API_KEY set as an environment variable
client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))

# 2. (Optional) Create a custom VibeConfig
# Let's set a 5-second timeout for the LLM call
config = VibeConfig(timeout=5000)

# 3. Create the VibeCheck instance
# We'll use the OpenAI client, a specific model, and our custom config
vibe_check = VibeCheck(
    client=client,
    model="gpt-4",
    config=config
)

# 4. Use the vibe_check instance to evaluate a statement
user_input = input("Enter a planet in our solar system: ")

prompt = f"Is '{user_input}' a planet in Earth's solar system? Respond with only 'True' or 'False'."

if vibe_check(prompt):
    print(f"Correct! {user_input} is indeed a planet in our solar system.")
else:
    print(f"Hmm, it seems {user_input} is not one of the planets in our solar system.")

```

In this example, `vibe_check(prompt)` sends the prompt to the LLM and coerces the response into a boolean, making it easy to use in `if` statements and other control flow structures. This allows you to build more dynamic and intelligent applications with just a few lines of code.
