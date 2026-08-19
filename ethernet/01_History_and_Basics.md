# Ethernet: History and Basics

## Why Ethernet Came to Be
Before Ethernet, connecting computers was chaotic. Early networks used custom, incompatible hardware, or relied on point-to-point connections (a wire from every computer to every other computer). As networks grew, this became impossible to manage.

In 1973, **Bob Metcalfe** at Xerox PARC was tasked with connecting Xerox's new "Alto" computers to a laser printer. He drew inspiration from **ALOHAnet**, a radio-based network in Hawaii. He realized that the same principles used to share the airwaves for radio could be used to share a single copper wire among many computers.

He named his invention **Ethernet**, after the "luminiferous ether"—a historical scientific concept of an invisible medium that propagates electromagnetic waves everywhere. 

## The Core Concept: CSMA/CD
The biggest problem when many computers share one cable is: **What happens if two computers "talk" at the exact same time?** Their electrical signals will crash into each other, creating garbage data (a collision).

Ethernet solved this elegantly with a rule called **CSMA/CD** (Carrier Sense Multiple Access with Collision Detection). Here is how it works, broken down like a polite conversation in a dark room:

1. **Carrier Sense (Listen before talking)**: A computer listens to the wire. Is anyone else transmitting data? If the wire is quiet, it begins to transmit.
2. **Multiple Access (Shared room)**: Multiple devices are connected to the exact same wire.
3. **Collision Detection (Listen while talking)**: While transmitting, the computer listens to its own transmission on the wire. If the signal it hears doesn't match the signal it's sending, it means another computer's signal just crashed into its own. This is a **collision**.
4. **Backoff and Retry**: If a collision is detected, both computers immediately stop transmitting, wait a *random* amount of time, and then try again from step 1.

*Note: In modern Ethernet networks built with **Switches** operating in **Full Duplex** mode, CSMA/CD is actually no longer needed because switches give every computer its own dedicated lane, eliminating collisions entirely. But CSMA/CD is the foundational reason Ethernet was able to scale and conquer the world.*
