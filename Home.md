# Introduction

<p align="center">
  <img width=300 src="https://raw.githubusercontent.com/vibe-engineers/vibechecks/main/assets/vibechecks.png" />
</p>

**VibeChecks** is a lightweight python package that allows users to use natural language (LLMs) as part of their code logic. For example, **VibeChecks** can be used to check if/loop statements as well as provide responses for functions that are described but not implemented. It supports OpenAI and Google Gemini client currently and a simple example illustrating how it can be used can be seen below:
```python
from google import genai
from vibechecks import VibeCheck

# initialize client
client = genai.Client(api_key=GEMINI_API_KEY)

# wrap it in VibeCheck
vc = VibeCheck(client, model="gemini-2.0-flash-lite")

# the example below asks user for a dog breed and checks if it is valid
user_input = input("Enter a dog breed:")
if vc(f"{user_input} is a valid dog breed"):
    print(f"{user_input} is a valid dog breed!")
else:
    print(f"{user_input} is not a valid dog breed!")
```
Keen? Head over to the **[Tutorial section](https://github.com/vibe-engineers/vibechecks/wiki/Tutorial)** to get started!

# Support
Before reaching out for support, users are advised to look through the **[Tutorial section](https://github.com/vibe-engineers/vibechecks/wiki/Tutorial)** to ensure that they have done the setup correctly. Should one require further assistance, support is primarily provided on **[discord](https://discord.gg/dBW35GBCPZ)**. Alternatively, you may also create a github issue although there may be a longer delay in getting a response on github.

# Contribution

For developers looking to contribute, please fork this repository and make your changes within a branch of your own. If you require help with the setup, do reach out to support via **[discord](https://discord.gg/dBW35GBCPZ)**. It is also advisable to create an issue or indicate on our discord your interest in working on the project before doing so.