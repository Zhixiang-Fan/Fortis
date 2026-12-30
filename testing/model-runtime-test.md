# Model runtime test

## Problem
Fortis displayed "network error" when a chat message was sent.

## Action
Replaced llama-cpp-python 0.3.38 with version 0.3.19 in the
local Fortis Python environment.

## Test
Prompt: "What is a firewall? Answer in one sentence."

## Result
Fortis generated a response without the previous network error.
However, the response was longer than one sentence and included
a severity rating and remediation advice.

## Limitation
This was a single test. Further testing is needed to check
whether the fix and response quality are consistent.
