# EthStorage V1 Node – Quick Setup Guide (Ubuntu VPS)

## 1️⃣ Prepare VPS

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install git curl screen -y



Recommended: Ubuntu 22.04, 2 vCPU, 4 GB RAM, 30 GB SSD

2️⃣ Check GitHub Account

At least 1 month old

At least 1 public repository

At least 5 subscriptions & 1 follower

GitHub Gists read/write access

3️⃣ Create a Screen Session
screen -S ceremony


Detach: Ctrl+A then D

Reattach: screen -r ceremony

4️⃣ Install Node
bash <(curl -fsSL https://raw.githubusercontent.com/HustleAirdrops/ETHStorage-Ceremony-Node/main/ceremony.sh)


Follow the prompts in the terminal

5️⃣ Authenticate via GitHub

Open the link provided by the script

Enter the code shown in terminal

Authorize, then type yes

6️⃣ Entropy Choice

Press Enter for Random

7️⃣ Node in Queue

Node will start contribution automatically when it’s your turn

Screen commands:

# Detach
Ctrl+A then D
# Reattach
screen -r ceremony

8️⃣ Check Node
screen -ls
screen -r <session_id>.ceremony


If logs show memory status and queue — node works

9️⃣ Remove Extra Screens
screen -S <session_id> -X quit


Keep only one active node session

✅ Node runs 24/7, ready for EthStorage V1 Trusted Setup Ceremony!
