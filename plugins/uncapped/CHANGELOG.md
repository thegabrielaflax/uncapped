# What's new in Uncapped

## 0.6.8
- **Your First 10 Customers page now shows what you have actually done.** Three things on it were stuck on how your plan was first written, instead of what you had done since. Everyone stayed at "Not contacted" however many you had messaged, replied to or talked to. If you told Uncapped someone's name after your list was written, the card kept the description instead of the name. And the message on a card was the one your plan first suggested, so if you rewrote it in the chat, Copy this message handed you the old one, placeholders and all. All three now come from what you have saved. Nothing was ever lost: every message, name and status was safe on your own computer, and the page was the only thing that could not see them.

## 0.6.7
- **The Update button now finds Claude however you installed it.** 0.6.6 fixed it for Windows, but only looked in one of the two places the Claude app can keep itself, so if you installed Claude from the Microsoft Store it still came up empty. It now looks in every place the app uses, on Windows and on a Mac.

## 0.6.6
- **The Update button works on Windows.** It went looking for Claude in a folder that only exists on a Mac, so on a Windows computer it could never find it: however many times you pressed it, all it could do was show you the steps for updating by hand. It now looks where Windows keeps Claude, and updates the same way it always has on a Mac.

## 0.6.5
- **Your Portfolio Garden no longer sends you back to Discover when you have already finished it.** The two pages were counting your themes differently, eight against ten, so one of them was always wrong. They now count the same way, and when your answers are all in the page says so.
- **"Grow my garden now" is on your garden page and your home page**, not only on the Discover page, so the way on is where you go looking for it.

## 0.6.4
- **Your portfolio garden now arrives even when Claude takes a long time thinking about it.** If Claude spent all its room thinking and had none left to write with, Uncapped stopped and told you it got an empty reply, however many times you tried. It now asks again, with less thinking and more room, and your garden comes through.
- **The garden gets more room to begin with**, so the longest, richest ones finish on the first ask.

## 0.6.3
- **Every idea in your garden is now its own idea.** Press one and you see that idea: who buys it, what makes them act, what they get, what it would take, a price worth testing and how to test it. Before this, pressing an idea opened the direction it grew from, and a direction describes only the offer it leads with — a different name, a different buyer, a different price. So you were looking at the wrong thing.
- **Each idea carries the words that make it your offer.** "Start with this offer" now sits on the idea itself, so the one you point at is the one you get, and its buyer, its problem, its price and its first step come with it.
- **Your garden shows which idea you chose**, and your offer page links straight back to it.
- **Choosing a different idea no longer overwrites the offer you had.** Both are kept. The one you are working on is the one you chose last.
- The install notes still said a panel would open beside the chat. There is no panel: your work opens as pages in your own browser, and the chat is where the questions and the work happen.

## 0.6.0
- **The panel is gone.** Uncapped is its pages now. The panel beside the chat is one line saying where you are and one button, **Open my pages**. Everything you build is read in your browser; the questions and the work happen in the chat.
- **Every phrase on a page is a button again.** Click one and the words are on your clipboard; paste them into the chat. No more typing them out.
- Nothing opens a panel at you any more. A new chat starts clean, and "Open Uncapped" opens your browser.

## 0.5.2
- **"Open my pages" works now.** It was failing with "command not found": Claude was being told to run something in a terminal that only exists as a typed command. It is a proper tool now, so it just works.
- Say "open my pages", "show me my garden", or "Open Uncapped". Typing /uncapped-pages works too.

## 0.5.1
- **"Open Uncapped" now opens your pages in your browser**, which is what it should have done in 0.5.0. Before this it opened the old panel instead, so the pages were hard to find.
- You can also say "open my pages", or "show me my garden".

## 0.5.0
- **Your work now has its own pages, in your own browser.** Say "Open my pages" and Uncapped grows a small website from everything you have built — your Discover answers, your Portfolio Garden, your offer, your ten people, your Substack — and opens it in your browser. It is yours, on your computer, and it works with no internet.
- **Everything is in one place and easy to read.** The colours mean what they always did: yellow is your next move, pink needs a decision, blue means Claude is working, green means done. Each page says what you can ask for, in the exact words to say.
- **You choose light or dark.** On the Help page, press Light or Dark and your pages remember it.
- **Updates and Help are now two pages**, and Feedback has moved into Help. When something is wrong, Help writes the report with you and gives you the address to send it to.
- **Fixed for Windows.** Opening an email draft, showing a file in File Explorer and copying to the clipboard only ever worked on a Mac. They work on Windows now.
- The panel is unchanged. It is still where you press things, and it still shows what is next.

## 0.4.2
- **The panel now comes in light or dark.** If you use Claude in dark mode, the panel used to show white words on its cream background, which made buttons and the steps down the left very hard to read. Uncapped now asks you once, on Home, which one you're in, and you can change it any time in **Updates & help**. It remembers your choice, in this chat and the next.

## 0.4.1
- **Uncapped now installs from Pivot School's GitHub repository.** Claude changed which addresses it accepts for plugins, so the install address is now `thegabrielaflax/uncapped`. Nothing changes for you if Uncapped is already installed.
- **Update checking fixed.** The panel reads the published version from the new home, so "Update to" appears again when there's something new.

## 0.4.0
- **A new look for the whole panel.** Calmer, clearer screens with one next move at the top of each, your numbers at a glance, and fewer things to open and close.
- **Home.** Once you've started, the panel opens on Home: your next move, how your outreach and posts stand, your offers and your path.
- **Discover.** Each answer you've given is a tile; open one to read it in full or change it in the chat.
- **Your offer.** Your Portfolio Garden in three views: your pick, all your ideas as cards you can filter by way of earning, and how the five ways to earn compare.
- **First 10 Customers.** Your list, each person's page with their message, and a toolkit with your call guide.
- **A new Substack strategy.** Before it's written, Claude asks a few questions in the chat about your stories and your views, and keeps what you say so you're never asked twice. Uncapped then researches your field, chooses ten posts with an editor's read, researches each post, and writes and checks a full card for every one: who it's for, what they're stuck on, where your offer comes in, the idea, how it unfolds, what research adds (with real links), what's from you, what you'll need to add, and how it ends, ready to copy. It takes about 12 minutes, and your whole strategy appears together when all ten cards are finished. If it stops, one button, Finish my strategy, carries on from where it was. "Plan this post" writes a line-by-line plan for when you sit down to write, "Change this idea" changes one post with you in the chat, and Strategy has a footer for every post. A strategy you built before keeps its own screens.
- **Your work is unchanged.** Everything you saved before opens exactly as it was.

## 0.3.3
- **Updates reach every copy.** The Update button now updates Uncapped everywhere Claude might use it, so your next new chat is always on the new version.

## 0.3.2
- **Updating in one press.** When a new version is ready, an "Update to" button appears above the message box. Press it, then start a new chat. The Updates button in the panel works too.

## 0.3.1
- **Opening Uncapped.** Sending "Open Uncapped" opens the panel and Claude replies with your next step, instead of a "blocked" note.

## 0.3.0 — first release
- **Discover.** A short interview in the chat about your work, what people ask you for and the week you have. Talk instead of typing if you like (Wispr Flow, Willow Voice or Claude's own dictation). The panel shows what's saved and how many questions are left.
- **Your Portfolio Garden.** Eight to twelve ideas you could get paid for, drawn from your own experience, shown as cards. Open any idea to see what you'd do, what the buyer gets, who'd buy it and when, a price and time to test, and how to test it first. Uncapped's pick shows where it would start.
- **Start with one offer.** Choose an idea and build its two plans from the top of your garden.
- **First 10 Customers.** Ten people or routes to them, your first move, and a first message for each, written with you in the chat in your own voice. Once two messages are saved, "See what to ask" gives you a guide for your calls. Each person has a record you can update as things move.
- **Your Substack strategy.** Who you're writing for, their week, series to come back to, and ten posts in order: an intro story first, then methodology posts and audience builders. Every post has a full brief: the idea, where to open, the story beat by beat, and where to land it. Notes are ready to copy.
- **After your first conversations,** tell the chat what happened. Uncapped saves it and helps you decide what to change.
- **More than one kind of buyer?** Offers for different buyers keep their own plans and Substack.
- **Your work stays yours.** Everything is saved in your Uncapped folder. Updates never change it.
- **Help.** Feedback or help in the panel prepares a note to Gabriela as a draft in your email app.
