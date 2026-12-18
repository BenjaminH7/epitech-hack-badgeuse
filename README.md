# Cybersecurity Project — Data Security Verification

> ⚠️ **For educational purposes only.**

## Description

This project is a cybersecurity exercise designed to analyze and verify data security in a controlled environment. Its goal is to identify potential vulnerabilities and raise awareness of good information security practices.

## Learning objectives

- Understand authentication mechanisms and their weaknesses
- Identify risks related to data management
- Apply best practices for securing web applications

## Disclaimer

This project is strictly reserved for educational use. Any use for malicious or unauthorized purposes is illegal and unethical.


## Example requests:

 fetch("https://api.badger.epihub.eu/api/sessions/date/2026-03-30")
  .then(res => res.json())
  .then(data => {
    console.log("🚨 DATA LEAK CONFIRMED!");
    console.table(data); // Displays the sessions as a nice table
  });

 Now that an attacker has a list of valid session IDs, they can launch automated scripts to test all the other API routes (e.g. /api/sessions/729/students, /api/sessions/729/delete, etc.).

If these other routes are also poorly protected, the "medium" data leak becomes a critical catastrophe (leaking names, emails, or deleting data).

### Conclusion for this route:


The absence of authentication on session reads allows an Information Leakage that facilitates social-engineering attacks and pre-attack reconnaissance. It also exposes the school's organizational structure to unauthorized third parties."


## 🌌 MilkyWay Code Notifier
This Node.js script is a real-time monitoring utility for Epitech Strasbourg's MilkyWay platform. It intercepts attendance code changes via WebSockets and instantly relays them to a Discord channel through a Webhook.

🚀 Features
Real-Time WebSocket Connection: Uses socket.io-client to continuously listen to the server.

Smart Filtering: The script only relays codes containing "2026", avoiding spam from obsolete data.

Discord Relay: Webhook integration to receive alerts on mobile/desktop.

Auto-Healing: Heartbeat system and automatic reconnection in case of a network drop or server timeout.

Browser Mimicry: Headers configured to simulate a connection coming from a standard Chrome browser.

🛠️ Installation
Prerequisites: Make sure you have Node.js installed.

Installing dependencies:

Bash
npm install socket.io-client axios
Configuration:

Open the script.

Replace DISCORD_WEBHOOK with your own webhook URL if necessary.

Launch:

Bash
node index.js
🧠 Technical Overview
1. The Connection (Socket.io)
The script connects to the server milkyway.strasbourg.epitech.eu. To avoid being blocked by any protections, it injects extraHeaders (User-Agent, Origin, Referer) to pass itself off as a legitimate web client.

2. The codeChange Listener
This is the heart of the bot. As soon as the server emits the codeChange event, the script:

Retrieves the data object (containing the code and the room).

Checks for the presence of the "2026" string to filter current sessions.

Triggers the Discord send function.

3. Resilience and Heartbeat
A setInterval checks the connection state every 10 seconds. If the socket drops without triggering the standard disconnect event, the script forces a clean reconnection.

⚠️ Security & Ethics
[!CAUTION]
Sensitive Data: The Discord Webhook URL is an access key. Never share this script publicly without removing this URL, or your Discord channel may be spammed by third parties.

[!IMPORTANT]
Educational Use: This script is designed to study WebSocket protocols and data-flow automation within the Epitech ecosystem.

📦 Dependencies
socket.io-client: For bidirectional communication.

axios: For HTTP POST requests to Discord.
