
# Pass The Aux

A party song request app where guests can submit their name and a song title. Requests enter a first-in, first-out queue and automatically advance to "Now Playing" every 10 seconds to simulate song playback without using real audio. Songs that finish go into a **Played** list, and any guest can pick one and hit **Play Again** to request it again. Guests can also **Remove** their own waiting song.

## How To Compile and Run

All project files are in the root directory of this repository (default package). The tests use the CS 2114 `student.TestCase` library (`student.jar`).

### The Program

**Eclipse:** import the folder as a Java project, then right-click `PassTheAuxApp.java` → **Run As** → **Java Application**.

**Terminal** (from the repository folder; the program itself does not need `student.jar`):

```
javac LinkedQueue.java QueueInterface.java Song.java RequestResult.java RequestValidator.java PartyQueue.java PartyWindow.java PartyController.java PassTheAuxApp.java
java PassTheAuxApp
```

Using it: type a name and song title and click **Add** (or press Enter). Every 10 seconds the front of **Up Next** moves to **Now Playing**, and the finished song moves to **Played**. To replay one, click it in the **Played** list, type your name, and click **Play Again**. To take back one of your own waiting songs, click it in **Up Next**, type your name, and click **Remove**.

### The Tests

In Eclipse, add `student.jar` to the build path (Build Path → Add External Archives), then right-click the project → **Run As** → **JUnit Test** to run every test class, or right-click a single `...Test.java` file to run just that one.

The model tests create no window and no controller, so they run without the view:

- `LinkedQueueTest`: every queue method, plus order after interleaved enqueues and dequeues
- `SongTest`: trimming, bad constructor input, equality ignoring case
- `RequestValidatorTest`: blank, too long, and symbols-only input
- `PartyQueueTest`: adding requests, duplicates, the 2-song limit, `tick()`, `playNext()`, the new `playAgain()`, `removeRequest()`, and the history cap
- `PartyControllerTest`: the message shown for every `RequestResult` and for null (calls the static `messageFor`, so no window or timer is created)

`PartyWindowTest` is the one view test (it opens a window, so it needs a display).

## Attribution

| File | Team member(s) | How they contributed |
|---|---|---|
| `QueueInterface.java` | Tuan | Created |
| `LinkedQueue.java` | Tuan | Implemented the interface and the methods required for Pass The Aux; revised by Mehad |
| `LinkedQueueTest.java` | Tuan, Mehad | Tuan created the testing class and ensured full coverage; Mehad added the interleaved-order and dequeue-after-emptying tests (GenAI-assisted) |
| `Song.java` | Tuan | Wrote and modified the appropriate methods |
| `SongTest.java` | Tuan | Tested the Song class |
| `RequestResult.java` | Toshi | Wrote and finalized |
| `PartyQueue.java` | Toshi, Mehad | Toshi created PartyQueue and finalized it; Mehad added `playAgain`, `removeRequest`, and the history cap (GenAI-assisted) |
| `PartyQueueTest.java` | Toshi, Tuan, Mehad | Toshi made the initial tests, Tuan made sure they ran correctly; Mehad added the Play Again, Remove, history-cap, and bad-title tests (GenAI-assisted) |
| `RequestValidator.java` | Mehad | GenAI-assisted; reviewed and tested |
| `RequestValidatorTest.java` | Mehad | GenAI-assisted; reviewed and ran without errors |
| `PartyController.java` | Mehad | GenAI-assisted; reviewed; added `handlePlayAgain`, `handleRemove`, and the Played list refresh |
| `PartyControllerTest.java` | Mehad | GenAI-assisted; reviewed and ran |
| `PassTheAuxApp.java` | Ehren | GenAI-assisted; reviewed |
| `PartyWindow.java` | Ehren, Mehad | Ehren: thin view (GenAI-assisted, reviewed), then added the Remove button and the selectable Up Next list; Mehad added the Played list and Play Again button and the keep-the-pick fix (GenAI-assisted) |
| `PartyWindowTest.java` | Ehren | Wrote and expanded to cover every view method (12 tests) |
| `README.md` | Mehad, Tuan | Mehad drafted (GenAI-assisted); Tuan revised |
| `Final Presentation` | Mehad, Toshi, Ehren, Tuan | Worked on and completed by everyone |

## GenAI Note

We used Claude for this deliverable. Mehad gave it the D5 rubric and our current presentation and asked what would meet every Exceeds box. We would implement/add in whatever is needed to reach Exceeds. The presentation was made without the use of AI, Ehren designed the slides and its graphics. Toshi and Tuan filled in their parts and Mehad double checked everything.
