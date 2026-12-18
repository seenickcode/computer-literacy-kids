# Computer Literacy for Kids

A log of the hands-on computer lessons I do with my son (age 9). He's into information security, the Linux command line, networking and how the web works, so we learn by doing: two computers, a terminal each, and a challenge to solve.

Each lesson is written so you can repeat it at home with your own kid.

## What you need

- Two computers on the same Wi-Fi or home network (Mac or Linux works best)
- A terminal on each one
- `nc` (netcat) and `python3`, which come with macOS and most Linux systems

## Lessons

| # | Date | Lesson | What we learned |
|---|------|--------|-----------------|
| 1 | 2026-12-12 | [IP Addresses and a Secret Chat with Netcat](lessons/01-ip-addresses-and-netcat-chat.md) | What an IP address is, how to find yours, chatting between two computers with `nc` |
| 2 | 2026-12-12 | [The Secret File Scavenger Hunt](lessons/02-secret-file-scavenger-hunt.md) | Making a file in `vim`, sharing files with `python3 -m http.server`, browsing another computer's files |
| 3 | 2026-12-18 | [Secret Codes with tr and Locked Zip Files](lessons/03-secret-codes-with-tr-and-zip.md) | Swapping letters with `tr`, making and cracking a secret code, locking files with `zip -e` |

## A note on safety

Everything here happens on our own home network, between our own computers. A big part of learning security is learning the rules: only poke at computers you own or have permission to use.
