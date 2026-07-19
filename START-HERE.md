# Build your brand kit

You are holding the same system we use to run every piece of content we make.

By the end of this you will have a single file, `brand-kit.html`, that you can send
to any editor, videographer, designer or VA. They open it, they know exactly what
your brand looks like, sounds like and gets edited like. No more "can you make it
look like the last one".

It takes about 30 minutes. You do not need to know how to code.

---

## What you need

1. A Mac or Windows computer.
2. A Claude account. The free tier will not be enough to finish this in one go,
   the paid plan is what we use.
3. Some screenshots of content you have already made. Even bad ones. Even if you
   have made three posts in your life. We use them as reference.

---

## Step 1, install Claude Code

Claude Code is a version of Claude that can read and write files on your computer.
That is the whole trick, it is what lets it build the file for you.

Go to **https://claude.com/product/claude-code** and follow the install for your
computer. When it asks you to log in, log in with the same account as your Claude
subscription.

You will know it worked when you can open a terminal, type `claude`, press enter,
and get a chat window inside your terminal.

> On a Mac, "terminal" means the app called Terminal. Press `Cmd + Space`, type
> Terminal, press enter. On Windows use PowerShell the same way.

---

## Step 2, put this folder somewhere you will find it

Drag this whole folder (the one containing this file) onto your Desktop.

> It is probably called `brand-kit-builder-main`. That is normal, it is just how
> downloads arrive. You can rename the folder itself to anything you like, but
> **do not rename or move anything inside it.**

---

## Step 3, drop your stuff in

Open the `brand-assets` folder. There are two folders inside.

- **`logos`** — drop in your logo files. Any format. Black version, white version,
  icon version, whatever you have. If you have none, skip it, we handle that.
- **`screenshots`** — drop in screenshots of your existing content. Reels with text
  on screen, carousel slides, a screenshot of your Instagram grid, a photo you
  like the look of. 5 to 15 is plenty.

The more you put in here, the more the finished kit looks like *you* rather than
a generic template. If you have nothing, that is fine too, you will be asked more
questions instead.

---

## Step 4, run it

Open your terminal. Type this, **including the space at the end**, but do not
press enter yet:

```
cd 
```

Now **drag the folder from your Desktop onto the terminal window.** It will fill
in the path for you. Press enter.

Then type this and press enter:

```
claude
```

> Doing it by dragging means you never have to type the folder name or worry
> about what it got called. If you would rather type it and your folder is on the
> Desktop with its original name, the command is
> `cd ~/Desktop/brand-kit-builder-main`

Once Claude Code has started, type this and press enter:

```
/brand-kit
```

That is it. It will start asking you questions. Answer them like you are talking
to a person, not filling in a form. Rough answers are fine, it will tidy them up.

If you do not know an answer, say "not sure" and it will suggest something based
on what you have already told it. You can change it later.

---

## Step 5, use it

When it is finished you will have a file called `brand-kit.html` in this folder.
Double click it, it opens in your browser.

To send it to someone, ask Claude Code:

```
make my brand kit into a single shareable file
```

It will bundle the images inside the file so you can email it or drop it in a
Slack and it will still look right on their machine.

---

## Changing it later

Come back any time, run `claude` in this folder and say what you want changed:

- "change my accent colour to a deep blue"
- "add a section on my podcast cover art"
- "my audience has changed, re-do the positioning section"
- "add these new screenshots to the editing SOP"

It keeps your answers in `brand-answers.md`, so it never makes you start again.

---

## What to do with it once you have it

The kit is not a document to admire. It is an instruction set. Three uses:

1. **Send it to your editor before their first edit.** Most bad edits are briefing
   failures, not skill failures.
2. **Paste sections into Claude or ChatGPT when writing captions,** so the copy
   comes out in your voice instead of the default AI voice.
3. **Read the "never do" list before you post.** It is the fastest quality check
   you will ever run.

---

Built by SCALO. buildwithscalo.com
