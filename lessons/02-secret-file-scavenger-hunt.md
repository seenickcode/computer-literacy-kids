# Lesson 2: The Secret File Scavenger Hunt

**Date:** 2026-12-12

## The big idea

One computer can **share its files** over the network, and another computer can look at them with a web browser. That's basically what a web server is! To make it a game, one of us hid a secret inside a file, and the other had to find it.

## Part 1: Make a secret file with vim

`vim` is a text editor that runs inside the terminal. It has different **modes**, which is the tricky part.

```bash
vim secret.txt
```

1. Press `i` to go into **insert mode** (now you can type).
2. Type your secret message.
3. Press `Esc` to leave insert mode.
4. Type `:wq` and press Enter to **w**rite (save) and **q**uit.

Check that it worked:

```bash
cat secret.txt
```

Tip: hide the secret file inside a folder, or give it a sneaky name, to make the hunt harder.

## Part 2: Share the files

On the computer with the secret, go to the folder you want to share and start a tiny web server:

```bash
python3 -m http.server 8000
```

This shares **every file in this folder** (and the folders inside it) on port `8000`. Keep the terminal open; press `Ctrl+C` to stop sharing.

## Part 3: The hunt

On the other computer, open a web browser and go to:

```
http://192.168.1.42:8000
```

(Replace `192.168.1.42` with the sharing computer's IP address, which you learned to find in [Lesson 1](01-ip-addresses-and-netcat-chat.md).)

You'll see a list of files and folders. Click around until you find the secret!

## What we learned

- `vim` has modes: `i` to type, `Esc` to stop typing, `:wq` to save and quit.
- `python3 -m http.server 8000` turns any folder into a website other computers can visit.
- A web address like `http://<ip>:<port>` is just an IP address and a port, the same idea as netcat.
- **Security lesson:** anyone on your network can see the shared files while the server is running, so only share a folder with nothing private in it, and stop the server when you're done.

## Try this next

- Hide the secret three folders deep.
- Put the secret in a file called `.secret.txt` (with a dot in front). Does it still show up in the browser? Does it show up with `ls`? Try `ls -a`.
