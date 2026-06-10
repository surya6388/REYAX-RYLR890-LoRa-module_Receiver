# ESP32 LoRa RYLR890 - Node 200

This is the second node in the LoRa communication network. While configured as "Node 2," it contains the full stack required to both receive messages and initiate its own transmissions.

## Role: Node 200 (Peer Node)
* **Address:** 200
* **Target Address:** 100
* **Capabilities:** * Automatically replies with an `ACK:[ID]` whenever a `MSG` is received.
    * Can initiate its own messages via Serial or Button (Ping).
    * Manages its own outgoing message queue and retry logic.

## Why this logic is powerful
Because both your Sender (100) and this Receiver (200) run the same handshake code, your network is **symmetrical**. 
1. If Node 100 sends a message, Node 200 immediately detects the `MSG:` prefix and auto-responds with an `ACK:`.
2. Conversely, if you type something into the Serial Monitor of Node 200, it will initiate its own `MSG:` transmission to Node 100 and wait for Node 100 to send an `ACK:` back.

## Hardware Setup
| Component | Pin |
| :--- | :--- |
| LoRa RX | 16 |
| LoRa TX | 17 |
| Trigger Button | 4 (Internal Pull-up) |
| Status LED | 2 |

## How to use
1. **Powering On:** Ensure Node 100 is already running.
2. **Auto-Handshake:** When Node 100 sends a message, watch the Serial Monitor of Node 200—you will see `=== Incoming Message ===` followed by the transmission of an `ACK`.
3. **Chatting:** Both devices now function as independent terminals. You can initiate a chat from either side.
