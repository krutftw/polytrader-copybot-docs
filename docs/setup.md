# Setup Guide

Use this as a public checklist. Private keys and license details should be entered only inside the customer's local bot dashboard or private support flow.

## Basic Flow

1. Install Docker Desktop or prepare a Linux VPS.
2. Download the official customer release from the customer channel.
3. Extract the ZIP into its own folder.
4. Start the bot in paper or dry mode first.
5. Open the dashboard.
6. Complete wallet setup locally.
7. Choose leaders or review discovered leaders.
8. Keep live trading off until paper/dry behavior makes sense.

## Before Live Mode

- Dashboard opens normally.
- Wallet test is green.
- Paper or dry mode shows expected activity.
- Max trade size is set.
- Daily loss and position limits are set.
- You understand who the bot is copying and why.

## Restarting

Noob-friendly method:

1. Open Docker Desktop.
2. Go to Containers.
3. Find the CopyBot container.
4. Press Stop.
5. Press Start.

Command-line method from the bot folder:

```powershell
docker compose restart
```
