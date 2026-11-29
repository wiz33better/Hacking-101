---
description: >-
  This is an ongoing series where i breakdown how some technologies works in
  easy to understand explanations.
---

# Understanding Technology

## Networking

Networking is an important fundamental in tech, but it gets pretty boring when you're just reading random papers or books to understand what TCP/UDP is or how topologies work. Many people just memorize these concepts as if they are limited to theory, and most end up wasting their time. As humans, we tend to forget things if they are not repeated at intervals. Do you remember what you ate on a Monday in August when you were 11 years old? Don't try to recall it, you won't be able to.

***

### So what really is a network?

A network is any interconnected system.

* The internet is a network of computers all talking to one another.
* A subway is a network of interconnected train lines running underneath the city.

Both examples have **parts**, **paths between them**, and **a reason to stay connected**.

***

### How is a computer network made?

A computer network's primary objective is moving small chunks of data across networks.

To understand how a packet travels across networks, we need to understand the **OSI model**.

> **OSI** - Open Systems Interconnection

The OSI model is a 7-layer model that describes, theoretically, how data packets travel in a network.

#### The 7 layers

| Layer | Name         |
| :---: | ------------ |
|   7   | Application  |
|   6   | Presentation |
|   5   | Session      |
|   4   | Transport    |
|   3   | Network      |
|   2   | Data Link    |
|   1   | Physical     |

> **Acronym (from layer 1 up):** **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way

***

### Layer 1: Physical Layer

This layer is a bit dumb, it does what it's told. It does not care what your message says, who it is for, or whether it is a web page or a file.

Its only job is to **turn ones and zeros into physical signals**, push them across a wire or through the air, and turn them back into ones and zeros on the other side.

So we now know the physical layer pushes raw bits across a wire or radio wave, but how do they know where they have to go?

***

### Layer 2: Data Link Layer

As the name suggests, this layer links data between two neighboring devices on the same local link.

* It defines where frames **start** and **end**.
* It uses local hardware labels, i.e. **MAC addresses** (Media Access Control), so devices on the same local network know who a frame is meant for.

With that said, we now understand that frames travel inside a local network using MAC addresses. But what if we had to send a message to a device on a completely different network?

***

### Layer 3: Network Layer

The 3rd layer solves this issue.

It manages the **routing of data packets across different networks**, using **IP addresses** (Internet Protocol). An IP address is like the postal address of a device on a network, and every device has its own unique IP address.

IP addresses are classified into 2 types: **private** and **public**.

| Type        | Description                                                                    |
| ----------- | ------------------------------------------------------------------------------ |
| **Private** | Used inside local networks and not routed directly across the public internet. |
| **Public**  | Globally unique on the internet.                                               |

