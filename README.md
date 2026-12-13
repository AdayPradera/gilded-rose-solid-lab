# Lab 04: Gilded Rose, the inn grows

This lab is part of the course **Software Engineering** at Universidad San Jorge, Zaragoza. It is built on the [Gilded Rose Refactoring Kata](https://github.com/emilybache/GildedRose-Refactoring-Kata) by Emily Bache, originally created by Terry Hughes. `Item.java` is hers, unchanged. `GildedRose.java` is a cleaned-up version of the kata's original code, with Conjured items already added. The tests, `EmailSender.java`, `InnNight.java` and this statement are ours. See [License](#license).

You work in pairs, one laptop per pair. Everything you need is in this README: if you did Lab 03 ([`gilded-rose-lab`](https://github.com/usj-software-engineering/gilded-rose-lab)), this is the same inn a month later, but you do not need that repository.

## Before class: setup in two minutes

1. **One of you** forks this repository with the **Fork** button, into your own account. Then add your partner as a collaborator: **Settings > Collaborators > Add people**.
2. Both of you clone the fork:

   ```
   git clone https://github.com/<your-username>/gilded-rose-solid-lab.git
   cd gilded-rose-solid-lab
   ```

3. Check that you have a JDK, version 17 or newer:

   ```
   java -version
   ```

   If the command is not found or the version is lower than 17, install **Temurin 21** from [adoptium.net](https://adoptium.net) and open a new terminal.

4. Run the tests:

   | System | Command |
   |---|---|
   | macOS, Linux, Git Bash | `./mvnw test` |
   | Windows (PowerShell or cmd) | `.\mvnw.cmd test` |

   You do not need to install Maven: `mvnw` downloads it the first time, together with JUnit (about 25 MB). After that it runs offline. You should see:

   ```
   Tests run: 40, Failures: 0, Errors: 0, Skipped: 4
   BUILD SUCCESS
   ```

5. Open the folder in **IntelliJ IDEA** (*File > Open*, pick the folder that contains `pom.xml`) or in **VS Code** with the *Extension Pack for Java*.

Switch off AI assistants (chat, agents, code completion that writes whole blocks) for this lab. The point is what **you** notice when the code has to grow, and an assistant would notice it for you. `.vscode/settings.json` turns off the AI features of VS Code for this project, `.noai` does the same for the AI Assistant in IntelliJ, and `AGENTS.md` asks coding agents to act as a tutor instead of writing the code. When the lab is over, you can delete those files.

## The inn

Allison runs the Gilded Rose, a small inn that also buys and sells goods. Every item has two values: `sellIn`, the days left to sell it, and `quality`, how valuable it is. Every night the system runs `updateQuality()` and lowers both, with these rules:

| Item | What happens every night |
|---|---|
| Normal items | `quality` drops by 1, and by 2 once the sell-by date has passed |
| **"Aged Brie"** | `quality` goes up by 1, and by 2 once the sell-by date has passed |
| **"Backstage passes"** | `quality` goes up by 1, by 2 with 10 days or less to the concert, by 3 with 5 days or less, and drops to 0 after the concert |
| **"Conjured"** items | `quality` drops twice as fast as normal items |
| **"Sulfuras"** | Legendary: it is never sold and never changes. Its `quality` is always 80 |

For every item except Sulfuras, `quality` is never negative and never above 50.

Do not alter the `Item` class or the `items` field: they belong to the goblin in the corner, who does not believe in shared code ownership.

## Two new requests

**Fresh Fish.** A fishmonger from the harbour supplies the inn:

- **"Fresh Fish"** loses `3` quality points a day
- Once its sell-by date has passed, nobody buys it: its `quality` drops to `0`
- Like every item, its `quality` is never negative

**Shelf alerts.** Allison is tired of finding worthless items on the shelves:

- When an item's `quality` drops to `0` during the night, the system emails Allison (`allison@gildedrose.inn`) with the name of the item, so she takes it off the shelf
- Only the night it drops to `0`, not every night after
- Allison's nephew already wrote the class that sends emails: `EmailSender`. Use it, and do not change it

## What is in the repository

| File | What it is |
|---|---|
| `src/main/java/com/gildedrose/GildedRose.java` | The inn's rules, already clean: names, constants and small methods. This is what you change |
| `src/main/java/com/gildedrose/Item.java` | The goblin's class. Do not touch it |
| `src/main/java/com/gildedrose/EmailSender.java` | The nephew's class. It only works on the inn's computer: on yours, every call throws an exception. Do not change it |
| `src/main/java/com/gildedrose/InnNight.java` | What the inn's computer runs every night after closing time |
| `src/test/java/com/gildedrose/GildedRoseTest.java` | 31 tests that describe the rules in the table above |
| `src/test/java/com/gildedrose/ConjuredItemTest.java` | 5 tests for Conjured items |
| `src/test/java/com/gildedrose/FreshFishTest.java` | 4 tests for Fresh Fish, switched off with `@Disabled` |

There are no tests for the shelf alerts. Writing them is part of the lab.

## How the session runs

| Phase | Time | You start from | What you do |
|---|---|---|---|
| 0. The inn grows | 10 min | | Setup and the two requests, together |
| 1. First try | 15 min | The clean code, on `master` | Fresh Fish, then the email. Save on the branch `first-try` |
| 2. One class per kind of item | 35 min | The clean code again, back on `master` | Restructure `GildedRose.java` without changing what it does. No fish, no email |
| 3. Second try | 20 min | Your code from phase 2, on `master` | Fresh Fish again, then the email |
| 4. Debrief | 15 min | | Together, with the professor |

### Phase 1: first try

Delete the `@Disabled` line in `FreshFishTest.java` and add Fresh Fish to `GildedRose.java` until all 40 tests pass. Then add the shelf alert with `EmailSender`, and run the tests again. No hints.

When the time is up, save what you have on a branch, finished or not, green or red, and go back to the clean code:

```
git switch -c first-try
git add .
git commit -m "Try to add Fresh Fish and shelf alerts"
git switch master
```

### Phase 2: one class per kind of item

You are back on `master`: your first try is safe on `first-try`. Forget the fish and the email for now. Restructure the code so that **each kind of item has its own class** with its own rules, without changing what the code does. The professor shows the first step on screen. A safe order:

1. An abstract class `ShelfItem` that holds an `Item` and has `endOfDay()`: update the quality, then lower `sellIn`. Move `increaseQuality`, `decreaseQuality` and `hasPassedSellByDate` into it
2. `AgedBrie extends ShelfItem` with the brie rule. In `GildedRose`, the brie branch now creates an `AgedBrie` and calls it. Tests, commit
3. The same for backstage passes, Conjured items and normal items, one at a time. Tests and a commit after each one
4. Sulfuras: a `LegendaryItem` whose `endOfDay()` does nothing
5. Move the chain of `if`s that picks the class to one place, a method `ShelfItems.of(item)`. The loop in `GildedRose` becomes one line

Rules:

1. Run the tests after every change, however small
2. All green: commit, with a message that says what you did
3. Red, and you do not see why within a minute: `git restore .` and take a smaller step
4. Do not touch `Item.java`, `EmailSender.java` or the tests

You do not have to finish. Three classes extracted with green commits are worth more than five that never compile.

### Phase 3: second try

Stay on `master`, on top of your phase 2 commits.

1. Delete the `@Disabled` line again and add Fresh Fish to your new structure, with a commit
2. The professor shows the shelf alert on screen. If you have time, add it yourselves: all the tests stay green, and at least one new test proves Allison is warned. You may change **how** the tests create the `GildedRose`, never what they check
3. Compare both tries: `git show --stat first-try` and `git show --stat` on your fish commit. Which files did you have to open each time?

When you are done, push both branches:

```
git push --all origin
```

## Deliverable

Each of you submits the URL of your pair's fork in the PDU, by the deadline the task gives there. Both of you submit the same URL.

The lab is graded pass or fail. It passes when the fork has at least one commit on `master` that moves a kind of item to its own class, and `./mvnw test` is green there. The design is not graded: the next theory session starts from what you did in the lab.

## License

The kata (the class `Item` and the requirements text) is copyright (c) 2015 Emily Bache, released under the MIT License: see [`LICENSE`](LICENSE). The rest of the code, the tests and this statement are by the Software Engineering teaching team at Universidad San Jorge, released under the same license. The Maven Wrapper (`mvnw`, `mvnw.cmd`) is from the Apache Software Foundation, under the Apache License 2.0.
