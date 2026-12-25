# Discord bot exercise

An early Python exercise in event-driven programming. The bot registers functions that respond to Discord events and a single chat command. This is a historical example and is unsuitable for deployment as checked in.

![Connect → Observe → Respond](docs/workflow.svg)

## Check the source locally

Use Python 3 for a syntax check. This command compiles the file without starting a Discord session.

```bash
git clone https://github.com/Sam4d/github-test.git
cd github-test
python3 -m py_compile bot.py
```

A successful check prints nothing. It does not verify the Discord connection.

## Before a live run

Rotate any historical credentials, load the current token from the environment and configure the event permissions required by the installed version of `discord.py` before attempting a connection. Keep credentials out of source control.
