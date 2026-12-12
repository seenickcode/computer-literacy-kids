# Lesson 1: IP Addresses and a Secret Chat with Netcat

**Date:** 2026-12-12

## The big idea

Every computer on a network has an **IP address**. It's like a house address: if you know it, you can send something there. Once we knew each other's addresses, we built our own chat between two computers using nothing but the terminal.

## Part 1: Find your IP address

An IP address looks like four numbers separated by dots, for example `192.168.1.42`. Addresses starting with `192.168.` or `10.` are **private**: they only work inside your home network.

On a **Mac**:

```bash
ipconfig getifaddr en0
```

On **Linux**:

```bash
hostname -I
```

(or `ip addr` for the long version)

Each of us found our own IP address and wrote it down.

## Part 2: Chat with netcat

`nc` (netcat) is a tool that opens a connection between two computers and sends whatever you type across it.

A connection also needs a **port**, a number that says which "door" on the computer to knock on. We used port `4444`.

**Computer 1 (the listener)** waits for someone to connect:

```bash
nc -l 4444
```

**Computer 2 (the connector)** connects to Computer 1's IP address on the same port:

```bash
nc 192.168.1.42 4444
```

(Replace `192.168.1.42` with Computer 1's real IP address.)

Now type a message and press Enter. It shows up on the other computer! Type back and forth to chat. Press `Ctrl+C` to hang up.

## What we learned

- Every computer on a network has an IP address.
- You can find yours with `ipconfig getifaddr en0` (Mac) or `hostname -I` (Linux).
- A port is a numbered door on a computer; one program listens on it, another connects to it.
- `nc -l <port>` listens, and `nc <ip> <port>` connects.

## Try this next

- What happens if the connector uses the wrong port?
- What happens if nobody is listening yet when you connect?
