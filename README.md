# Table Plus Game: Testing Card Recognition Errors in Live Casino Software
> A live card game can show the right card on screen while **recording the wrong rank**. That fault can lead to **a wrong result even when the deck and deal are fair**. A sound test checks **the whole path from the card reader to the final game record**.

<img width="1536" height="1024" alt="Neon Live Casino Card Recognition Test" src="https://github.com/user-attachments/assets/bc58e837-f92b-43c5-a304-c5c4b3c24a32" />
<br>
<br>

The **[Table Plus Game](https://tableplusgame.com/)** site covers live dealer games, but **its own card reading tools remain unverified**. For Filipino adults aged **21 and above**, this guide sets out a plan for lab tests. The tests use **mock rounds and test funds, with no need for access to live game systems**.

## A Known Deck Gives Each Test a Baseline

A test team starts with a set of cards whose **ranks and suits are known in advance**. Each card in the test deck needs a record that states its **true rank and suit**. This set of known facts, called **ground truth**, lets staff check what the reader sends back.

A full standard deck has **52 cards**, with **thirteen ranks in each of its four suits**. The test set should **cover all of those cards**, not just the ones with clear face marks. Staff should also use **each approved deck style** that the reader is meant to work with.

A test plan should state **which build of the software and which reader model are in use**. The team must **keep the same test deck and settings** when it needs to repeat a run. If staff change the deck and the software at once, **they may not know which caused errors**.

## Wrong Ranks and Suits Need Separate Test Records

A card read can have the **right suit but wrong rank**, or the reverse may occur. The test record should **track both fields** so staff can see which part of each read failed. **A match on just one field is not a pass when both fields must be right.**

A **missed read means that the reader fails to report a card** that was actually dealt. A **duplicate event means that the system logs the same deal event more than once** by mistake. Two cards of the same rank and suit can still be **valid in games with multiple decks**.

## Image Quality Tests Should Reflect Approved Studio Conditions

Some readers use a camera to **turn a card face into data** that the game can use. For these readers, the test team should check **the range of light levels the supplier allows**. The goal is to see if reads stay sound **within the bounds set for normal studio use**.

A card that is hard to read **should not become a firm result based on a guess**. Where the reader can flag doubt, staff should check that **the flag reaches the game control system**. The test should show that **the game holds settlement until staff resolve the unclear card read**.

Poor image quality can also affect a test, so staff should **keep notes on the source image**. Those notes help **separate a fault in the reader from a fault in the test lab setup**. Tests outside the stated use limits should **have their own labels and should not distort normal results**.

## Data Checks Extend Beyond the Card Reader Itself

A correct read can still **turn into a wrong result** as data moves through the game system. The team should **compare the reader log with the card value stored by the studio control server**. Each test event should have **a unique key and a link to the right game round**.

A test should check that **each card goes to the right hand in the correct deal order**. Staff can use mock events to test what happens when **messages reach the server late or twice**. A pass means that **the final round record stays true to the known set of test cards**.

**Illustrative Card Recognition Test Matrix**

| Test ID | Test Scenario | Expected System or Test Response | Acceptance Criteria |
|---|---|---|---|
| `CR-01` | Valid card read | Reader reports rank and suit | **Both fields match ground truth** |
| `CR-02` | Incorrect rank or suit | Test harness identifies the mismatch | **Mismatch logged as a recognition failure** |
| `CR-03` | Missed card read | System detects missing event and holds settlement | **Missing card identified; no unresolved settlement** |
| `CR-04` | Duplicate event | System prevents duplicate processing | **One valid event recorded** |
| `CR-05` | Delayed message | System preserves correct round and deal order | **Correct hand, round and card sequence** |
| `CR-06` | Unclear card image | Reader flags uncertainty; system holds the result | **No guessed result or premature settlement** |
| `CR-07` | Manual correction | System retains correction records and displays manual-mode notice | **Correction trace retained; required player notice displayed** |

*These are proposed acceptance criteria for controlled lab tests, not actual test results or universal regulatory thresholds. CR-02 measures recognition accuracy separately from the system's ability to detect or handle errors.*

## Manual Corrections Must Leave a Clear Audit Trail

**GLI-19 Version 4.0** from Gaming Laboratories International covers automated card reads in **Section 6.18.8**, dated **November 2026**. The standard calls for **sound read accuracy under stated use conditions and safeguards for hidden data**. It does not set **one fixed pass rate** that all card readers must meet in every test.

The section requires **a manual correction mode unless staff make such changes directly on the server**. **Players must be told when the device is in manual mode**, as stated in the same section. A lab test should check that **the notice appears when staff switch the device into that mode**.

The audit trail should show **the first read, the new value and the reason for the change**. It should also show **who made the change and when the change took place** in the test. Staff should verify that **a change does not erase the record of the first read or result**.

## Test Scores Should Show More Than One Error Rate

A test team can divide **the count of fully correct first reads by the expected card count**. It should **count each expected card once and track extra or duplicate events in a separate field**. This keeps **missed reads and false extra reads** from being lost in a single broad score.

A high match rate can **hide a flaw if the same type of card fails each time**. Staff should **group faults by rank, suit, deck style and the type of error** found in tests. The report should state **the test size and the pass limits agreed before the test runs began**.

## Repeat the Same Tests After Each Software Change

Once staff fix a fault, they should **run the test that first found it** in the lab. They should also **repeat past tests to see if the new build breaks a once sound feature**. This is called **regression testing**, and it helps staff spot faults that a new fix may cause.

Each test report should list **the build, test cases, raw logs and all faults that remain open**. **A pass in the lab does not prove that every future read will be free from faults.** Nor does a test of card reads prove that **the whole game meets all local licence rules**.

The **[Table Plus Game troubleshooting guide](https://tableplusgame.com/navigational/unleash-more-gaming-fun-with-tableplusgame-tonight/)** covers common screen faults but **does not test the card reader**. A frozen screen and a wrong card read **need distinct checks**, even if they seem linked. **Testing passes only when card records match the deck and all set acceptance criteria are met.**
