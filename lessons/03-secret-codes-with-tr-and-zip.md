# Lesson 3: Secret Codes with tr and Locked Zip Files

**Date:** 2026-12-18

## The big idea

In [Lesson 2](02-secret-file-scavenger-hunt.md) we learned that anyone on the network can see the files you share. This time we hide what's **inside** a message. First we make our own secret code by scrambling letters, then we lock a file with a password.

## Part 1: Swap letters with tr

`tr` is short for **translate**. It reads text and swaps characters one for one. `echo` prints some text, and the `|` (pipe) sends that text into `tr`.

```bash
echo "hello" | tr 'l' 'x'
# hexxo
```

To swap **several** letters, list them in the first set and their replacements in the second set, in the same order. `tr` pairs them up by position:

```bash
echo "hello world" | tr 'elo' '310'
# h3110 w0r1d
```

- `e` becomes `3`
- `l` becomes `1`
- `o` becomes `0`

That's "leet speak"! Try it on your name.

## Part 2: Make a secret code

Now scramble the **whole alphabet**. `a-z` means every letter from a to z, and the second set is the same 26 letters in a mixed-up order (here, the order of the keys on a keyboard):

```bash
echo "meet at the treehouse" | tr 'a-z' 'qwertyuiopasdfghjklzxcvbnm'
# dttz qz zit zkttigxlt
```

To **decode** it, flip the two sets around:

```bash
echo "dttz qz zit zkttigxlt" | tr 'qwertyuiopasdfghjklzxcvbnm' 'a-z'
# meet at the treehouse
```

Make up your own scrambled alphabet. Each letter must appear exactly once, or two letters will turn into the same one and you won't be able to decode it.

**Gotcha:** `a-z` is only lowercase. Try `echo "Meet At Noon"` and look at what happens to the capital letters. Fix it by writing your message in lowercase.

## Part 3: Crack each other's codes

1. Each person makes a secret scrambled alphabet and keeps it hidden.
2. Encode a message and write the scrambled result on paper (or send it with netcat from [Lesson 1](01-ip-addresses-and-netcat-chat.md)).
3. Swap messages and try to crack them without seeing the alphabet.

Cracking tips:
- The most common letter in English is usually `e`. Which letter shows up most in the code?
- A one-letter word is probably `a` or `i`.
- A common three-letter word is `the`.

Codes like this are fun, but they're easy to break with enough clues. Real secrets need real encryption, which is next.

## Part 4: Lock a file with zip -e

First, the normal way to zip a file (no password). The new zip file's name comes first, then the file to put in it:

```bash
echo "the secret code is pizza" > secret.txt
zip normal.zip secret.txt
```

Now make a **locked** zip. The `-e` means **encrypt**:

```bash
zip -e locked.zip secret.txt
```

It asks for a password twice:

```
Enter password:
Verify password:
```

Nothing shows up on screen as you type. That's on purpose, so nobody looking over your shoulder can see it.

There are three different things here:

| Thing | What it is |
|---|---|
| `secret.txt` | The message you want to hide (the original, readable file) |
| `locked.zip` | The new locked file |
| The password | What you typed; it isn't saved in any file |

**Important:** `zip` leaves the original `secret.txt` behind, unlocked! Delete it so only the locked copy is left:

```bash
rm secret.txt
```

## Part 5: Open it

```bash
unzip locked.zip
```

It asks for the password. Get it right and `secret.txt` comes back. Get it wrong and you see:

```
skipping: secret.txt              incorrect password
```

On a Mac you can also double-click `locked.zip` in Finder and it asks for the password.

**Mission:** put `locked.zip` in a folder, share it with `python3 -m http.server 8000` like in Lesson 2, and have the other person download it. They can find it, but they can't read it! Now how do you get the password to them? Don't send it the same way as the file, or a spy who grabbed the file would get the password too. Whisper it or write it on paper.

## What we learned

- `tr` swaps characters one for one: `tr 'elo' '310'` turns every `e` into `3`, `l` into `1` and `o` into `0`.
- Swapping the whole alphabet makes a secret code, and flipping the two sets decodes it.
- Letter-swap codes can be cracked by looking for common letters and words.
- `zip file.zip file.txt` makes a normal zip; `zip -e` locks it with a password.
- **Security lessons:**
  - Delete the original after you lock a copy.
  - Send the password a different way than the file.
  - Run `unzip -l locked.zip`: you can see the **names** of files inside a locked zip without the password, so a file called `my-crush.txt` gives away the secret anyway!

## Try this next

- Make a code that turns letters into numbers or symbols.
- Run the keyboard cipher twice on the same message. Is it harder to crack?
- Grown-up note: `zip -e` uses an old kind of encryption that experts can break. It's fine for a game at home, but use something stronger for real secrets. We'll try `openssl` next time.
