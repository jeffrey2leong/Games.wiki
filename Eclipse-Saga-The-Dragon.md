[Games](Home) / [Eclipse Saga](Eclipse-Saga) / The Dragon

# Eclipse Saga: The Dragon

One dragon for the whole saga. It is found and raised in Book One, and taught on the ship in Book Two. In Book Three its warm breath lifts the airship, and the lessons go on.

<table>
  <tr>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/jeffrey2leong/Eclipse-Saga-Book-One/main/docs/shot-dragon.jpg" alt="The young dragon breathing fire in battle" width="100%"><br><sub>Book One: the dragon, summoned, breathes its element on the enemy.</sub></td>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/jeffrey2leong/Eclipse-Saga-Book-Two/main/docs/screen-ship.jpg" alt="The ship screen: train the dragon and sail to another land" width="100%"><br><sub>Book Two: the dragon lives on the deck of the ship, and goes to school there.</sub></td>
  </tr>
</table>

## From egg to great dragon

It grows on what it is fed, and takes its element from its food.

<table>
  <tr>
    <td align="center" width="25%"><img src="https://raw.githubusercontent.com/jeffrey2leong/Eclipse-Saga-Book-One/main/docs/cast-egg.png" alt="The egg" width="150"><br><b>The egg</b><br><sub>Found in the second dungeon of Book One. It hatches after five more fights.</sub></td>
    <td align="center" width="25%"><img src="https://raw.githubusercontent.com/jeffrey2leong/Eclipse-Saga-Book-One/main/docs/cast-dragon1.png" alt="Hatchling" width="150"><br><b>Hatchling</b><br><sub>Feed it materials dropped by monsters.</sub></td>
    <td align="center" width="25%"><img src="https://raw.githubusercontent.com/jeffrey2leong/Eclipse-Saga-Book-One/main/docs/cast-dragon2.png" alt="Young dragon" width="150"><br><b>Young dragon</b><br><sub>What it eats most decides its element.</sub></td>
    <td align="center" width="25%"><img src="https://raw.githubusercontent.com/jeffrey2leong/Eclipse-Saga-Book-One/main/docs/cast-dragon3.png" alt="Great dragon" width="150"><br><b>Great dragon</b><br><sub>SUMMON it in battle to fight beside you for three turns.</sub></td>
  </tr>
</table>

## In Book One: find it and raise it

The egg lies under the roots of the Heartwood, the dungeon of chapter 2.

1. **Find the egg.** It is in the second room of the Heartwood.
2. **Hatch it.** Win five more fights and it hatches on the road.
3. **Feed it.** On the Party screen, the part called "The dragon" has a Feed button for each material you carry.
4. **Watch it grow.** It grows at 6 and at 18 points of food.
5. **Summon it.** In battle, SUMMON costs 2 KI, once per fight. It fights for three turns, then flies off.

| Its element | Food in Book One | Food in Book Two | Food in Book Three |
|---|---|---|---|
| Fire | Ember Shards | Red Sun Coal | Spring-stones |
| Water | Reef Shells | Rain Pearls | Cloud-silk, Fogsilver and Frostglass |
| Wood | Thornwood | Glowmoss | Sun Bark |
| Earth | Stone Cores | Desert Glass, Gold Sunstones and Echo Shards | Starsalt |
| Metal | Iron Plates and Storm Feathers | Brass Cogs and Tempered Springs | Skysteel, Lock-brass, Mirror Shards and Jar Glass |

## In Book Two: teach it on the ship

The dragon sails with the party and lives on the deck of the Gull's Promise. Here the player does more than feed it. The player teaches it.

- A dragon raised in Book One arrives as it is, with its size and its element.
- An egg that has not hatched yet waits in a basket on the deck.
- A party that arrives with no dragon is joined by a young one that followed the ship across the sea.

In any town choose **The ship**, then **Train the dragon**. A lesson takes a few minutes. Clicks only, no typing, no timer.

1. **Teach.** A tray of Captain Marlo's cards lies on the deck. You choose which cards the dragon may study.
2. **Test.** Six monsters it has never seen come. The dragon names an element and says how sure it is.
3. **What happened.** The score, the reason in plain words, and one sentence about real AI.

| Lesson | Opens at skill | Cards to show | What the child finds out |
|---|---|---|---|
| 1. Three kinds | 0 | 6 of 12 | The dragon learns only from the cards you show it |
| 2. All five | 15 | 6 of 14 | Every kind must be shown, or the dragon cannot name it |
| 3. The tricky glow | 35 | 8 of 16 | A clue can fool a learner. Show what truly goes with the answer |
| 4. Far from home | 55 | 10 of 18 | Some clues are right most of the time, not always |
| 5. Smudged cards | 75 | 10 of 18 | Wrong examples teach wrong lessons. Check before you teach |

## In Book Three: it lifts the airship

The Gull's Promise is an airship now, and the dragon's warm breath fills its balloon. The dragon lives on the deck.

<p align="center"><img src="https://raw.githubusercontent.com/jeffrey2leong/Eclipse-Saga-Book-Three/main/docs/place-flight.jpg" alt="The deck of the airship above the clouds" width="480"></p>

- A dragon from the earlier books arrives as it is, with its size, its element, its skill and its badges.
- A party that arrives with no dragon is joined by a young one before the story opens.
- In any town choose **The airship**, then **Train the dragon**. The five lessons and the six badges are the same as in Book Two.
- Beside it on the deck is **Plot a course**: the Sky Charts, where the child plots the airship's way. They are on [Book Three: Learning](Eclipse-Saga-Book-Three-Learning).

## Skill and badges

Teaching pays in battle too.

- **Skill** goes from 0 to 100. A bad lesson never lowers it.
- More skill makes the dragon's breath stronger. At skill 100 its breath is half as strong again.
- From skill 40 the dragon stays one turn longer: four turns, not three.
- A lesson also pays Sol for right answers, and an item for six out of six.
- **Six badges:** Honest Tester, Fair Teacher, Plenty to Learn From, Bias Spotter, Clue Finder and Sharp Eyes.
- The dragon keeps its skill and its badges when the party sails or flies between the books.

## What it teaches about how AI learns

The dragon is a real little learner, not a script. It only counts what it saw on the cards, and guesses from those counts.

| What the child does | What the dragon does | The idea behind it |
|---|---|---|
| Shows only monsters that are weak to Water | Says "Water" for everything | One-sided examples give a one-sided machine |
| Leaves one kind of monster out | Can never name that answer | A machine cannot know what it was never shown |
| Shows a card with a mistake on it | Learns the mistake | Wrong examples teach wrong lessons |
| Shows a fair mix of every kind | Does well on monsters it has never seen | Good, varied examples, tested on unseen cases |

The learner is a small piece of plain JavaScript that runs in the browser. No AI service is called while the child plays, and nothing the child does is sent anywhere.

## Good to know

Two small rules.

- In a hero chapter that follows one hero alone (Ren's, Vega's or Wick's), the dragon stays with Kai's party.
- The full guide for parents and teachers, with every badge, is on [Book Two: Learning](Eclipse-Saga-Book-Two-Learning).

---

**Shared pages of Eclipse Saga:** [The series](Eclipse-Saga) · [How to Play](Eclipse-Saga-How-to-Play) · **The Dragon** · [Travelling Between the Books](Eclipse-Saga-Travelling-Between-the-Books)
