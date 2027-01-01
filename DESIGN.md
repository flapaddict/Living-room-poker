# Living room poker: design summary

Updated December 29, 2026, to match the current game. The game is one file, `index.html`, from the public repository [flapaddict/living-room-poker](https://github.com/flapaddict/living-room-poker). The copy that was passed around by hand is named `living-room-poker-chat.html` and is the same file.

## The game and the screen

A personal, just-for-fun No-Limit Texas Hold’em game for a Pixel 8: you against five virtual adults in a living room.

- Three on a couch and two in armchairs, around a low coffee table.
- A fixed box shows the cards. A scrolling chat shows the talk, plus pictures when you tap for one.
- Built as a web app that runs in Chrome on the phone.
- Each seat shows cash, the last move and dealer and blind tags. Clothing held as chips is listed only on the person's card.
- Each person has a color, used for their name and everything they say. Tap a name for a card with their looks, clothes, public story and what has come out about them, never their hidden traits or secret.
- Each new game with new characters deals relationships at random, between you and them and among them: lover, secret lover, mistress, spouse, dom and sub, ex-lover, one-night fling, crush, childhood or recent friend, lawyer, colleague, boss and employee, servant, landlord and tenant, roommate, classmate, tutor. None are family. Your card lists yours; theirs show only what you would know.
- Conversation can change a relationship. "Same characters" keeps them. You can also rewrite what someone is to you on their card. Settings choose whether your romantic ties are with women, men, anyone or nobody.

## Characters and conversation

Appearances and backstories are drawn separately, and hidden traits are dealt at random for you to discover. Characters and backstories are read from `characters.json`; each new game seats three women and two men. Each draws a backstory, six of which link two people (an office rivalry, an affair, a known infidelity, a suspected government agent).

| Hidden trait | What it changes |
| --- | --- |
| Poker skill | Beginner: misjudges close hands. Intermediate: follows own odds, mostly ignores others. Advanced: also reads others’ betting |
| Risk appetite | Cautious, careful, balanced, bold or reckless, one of each at every table. Sets how freely a character bets, bluffs and sells clothing |
| Poker face | Naive, stoic, good actor, bad actor or pro |
| Alcohol tolerance | How fast drinks show. Faces grow more honest as a character gets drunk |
| Chattiness | How often they speak |

Code decides bets; the chosen LLM does the talking, by default `cognitivecomputations/dolphin-mistral-24b-venice-edition` through OpenRouter. Each character’s request holds only their own cards and secrets. You can type to the table at any time.

What the player has asked for in the talk:

- **Always answer.** Anyone you name responds, including by nickname or with a typo. If they would rather not speak, a short narrated reaction appears, such as "Marisol glares at you." If you name nobody, your message usually goes to the person you were last talking with.
- **Frequent but short comments on hands.** They should sound like a friend at the table, not a narrator.
- **Conversations that aren't about poker.** Characters ask each other and you questions, talk about their own lives and shared past, and hint at their secrets. A confession comes only after at least two hints and some drinks.
- **Lasting reveals.** The text model notes big facts that come out, such as a breakup or a new job. They are listed on the person's card, can be removed there, and carry into later games.
- **People who are out stay in the room.** They keep chatting and drinking, a little embarrassed about what they had to sell.

You write your own character's name, description and clothes in Settings.

## Poker rules

Everyone starts with $1,000 and blinds of $2/$5.

- After each full trip of the dealer button, the big blind rises $5 and the small blind is half of it, rounded down: $5/$10, $7/$15, $10/$20 and so on.
- Standard No-Limit Hold’em, including side pots. Chips nobody called go back to the bettor.
- Characters estimate their chances by simulating hands against the players likely to stay in. Risk appetite and skill then shape the decision.

## Characters
- Each new game builds three women and two men from the lists in `generator.json`: name, heritage, height, build, skin, eyes, hair, party clothes and underwear. Odds for all of these are in that file.
- Backstories come from `characters.json` and are dealt to them. "Same characters" keeps them.

## Missions
- Each game starts with a secret mission, shown first in the chat and on your card: end up with one particular piece of one particular character, chosen from your relationships. Winning it in a pot or buying it both count.
- Success opens a screen with a picture of the target alone across the table. If you run out of chips and clothing first, the screen says you failed and the target gloats. Both offer Continue or New or saved game.

## Pacing
- Characters say at most one line per game action.
- Once someone is all in, the game stops after every action and every card. Each gets a line, and you press Continue to go on.

## Clothing and limits

A player out of chips can sell clothing to another player who offers to buy it.

- **What can be sold:** Only pieces that show skin when removed, including tights and leggings. Shoes, socks, stockings, leg-warmers, jewellery, watches, headbands, hats, glasses, belts and scarves stay on. Of layered tops only the innermost is for sale, and anything over it comes off with it.
- **Every sale is a conversation:** A person's first sale of the night is a long scene with terms the model invents, reluctance, goading and giving in. Later sales are shorter but never silent. Lines come one at a time, with a Continue button.
- **What a sale means:** Clothing becomes a chip and is never bought to be worn. The point is the win and the loser's embarrassment, and the talk during and after a sale is written that way.

- **Price:** The usual price is $300. Sellers may ask more for major items; buyers may offer less for minor ones.
- **The chip:** The sale price becomes a fixed, unsplittable chip, held separately from cash. Its holder can choose to bet it when the bet covers it, and it goes in on an all-in.
- **"Sale price" rule:** If a player's cash is gone and they owe less than a piece is worth, the piece goes in and its price drops to the amount owed for good. This happens when calling a shorter all-in, or paying a blind. If a piece was bet against someone all in for less, it is marked down only if its bettor loses. Two characters joke about the rule each time.
- **Selling mid-hand:** Anyone may sell on their own turn, while someone still in the hand could bet more than they have left. Folded and out players get to buy first; someone still in the hand buys only if nobody else can. Characters do this only when they like their cards.
- **Who sells between hands:** Only players who are out of chips. Someone who sat out can be tempted with a better price.
- **Getting it back:** To get an item back, win it or negotiate with the holder, who may refuse or set a non-explicit condition. Conditions are small tasks, such as telling an embarrassing story. When the owner wins or buys the piece back, it is clothing again and its chip leaves the game.
- **Passing it on:** A holder short of cash can cash a piece in with another player at its price.
- Anyone may sit out instead of selling, and rejoin later by selling something.

Deals are made in the chat, not with buttons, and always come with flirtatious talk, including between two characters. The current prompt for deals asks for "suggestive rather than explicit".

Limits:

- All characters are fictional adults; computer characters are 21 to 39.
- Computer characters never go below underwear. Pictures show no nudity or sex acts. Chat is not restricted this way: adult characters may flirt, talk about sex and describe touching.
- Only you can lose everything. It is noted in text only, you never appear in pictures, and you can keep watching and chatting.

## Pictures, saving and open points

Pictures are photorealistic, made with the camera button using `qwen/qwen-image-2.1-turbo` (changeable in Settings). You are the camera, so you never appear.

- When a game starts, each new character gets a full-length arrival photo, shown on their card and kept on the phone.
- Each table picture uses those five photos and one picture of the empty room as references. The previous picture is not sent, because the model copied it.
- Pictures are candid. During a hand, players still in sit with their cards and folded players stand, talk, drink or eat.
- Each garment has a fixed color. Underwear is always drawn plain and full-coverage.
- The prompt is built by code: looks, exact clothing, seat, expression and mood. Expressions follow each hand's strength, bluffing, poker face and drinks.
- The text model reads recent talk and picks moods from a fixed list (`MOODS`). The image model never sees the chat, cards or anything you typed.
- Pictures are kept on the phone (IndexedDB `lrp-pics`, last 30). They are not in save files.

- You can save and continue a game.
- A new game can import old characters, including your past ones, with their history, traits and reference image.
- Fresh chips and clothes each new game, except souvenirs others still hold, which you can win back.
- Imported characters of yours follow the computer-character limits.

How saving works now:

- The game saves itself in the browser after every move. "Save / new" also saves to a JSON file and opens one.
- An opened file can continue that game, or start a new one with the same five characters, their traits and what has come out about them. Souvenirs count on top of the $1,000.
- Not built: picking single characters from several files, and playing against one of your own past characters.
- The save file holds everyone's cards and secrets, but never the API key. Keep it out of a public repository.

Open points, with proposed answers:

- A character in underwear with chips left keeps playing, and stops when the chips run out.
- Your API key is entered once on the phone, not written into shared files.
- The image model may refuse underwear scenes; the game then carries on in text.

## How the chat works

Code decides who talks, when and about what. The model only writes the words.

**Who and when.** After each move, `remark()` picks the most notable event and rolls against `odds()`, scaled by the talk level (quiet, normal or lively). In calm moments, `startTopic()` or `carryOn()` runs a conversation about something else. `youSay()` routes your messages, and answers to you go ahead of idle chatter. One request runs at a time, from `queue`, in `pump()`.

**What a request holds.** `persona()` is the system message: that character's looks, clothes, story, secret, manner, poker face, how drunk they are, what they know about everyone else, and the house rules. `scene()` is the user message: the hand so far, chips, their own cards, recent results, up to 16 recent chat lines, and what to respond to. Conversations about other things leave out the poker details.

**Keeping remarks short.** Early versions fell into a loop: long, flowery lines stayed in the recent talk, so the model copied and exaggerated them. These parts prevent that:

- Comments on hands are asked for at 3 to 15 words, in plain speech, with no narrating or analyzing.
- A comment over 24 words is requested once more, then cut at a sentence or dropped. Other talk is cut at 60 words, and answers to you at 80.
- Long lines are left out of what characters see when they comment on a hand.
- `echoes()` rejects a line that repeats five words in a row from recent talk.

**Clothing deals.** Code owns every deal, so nothing changes hands without a line in the log.

1. `quickRead()` handles short, clear replies such as "deal", "no" or "fine, 300".
2. Anything else that looks like a deal goes to the text model, which answers with one fixed-format line (`readPrompt()`, `parseRead()`).
3. `carryOut()` and `haggle()` decide the price and outcome in code.
4. `voice()` has the character say it, told exactly what was or wasn't agreed.

A strip above the bets shows the current offer. Undo works until play moves on. Buttons appear if there is no API key or the connection fails.

**Reveals.** After every eight new chat lines, `takeNotes()` asks the model for big, lasting facts only, and keeps up to 12 for each person. It never sees secrets or cards.

**Errors.** A failed request is tried twice more. After that, idle chatter pauses for a minute, and a message to a character still gets through.

## Working on the code

- Everything is plain HTML, CSS and JavaScript in `index.html`, with no libraries or build step needed. The file can be edited directly.
- The script runs in this order: poker engine (with clothing chips), opponents' decisions, screen and controls, characters and clothing sales, deals in chat, prompts, requests to OpenRouter, conversation, reveals, settings, and save files.
- Characters are in the `CAST` and `STORIES` lists. Betting style is in `STYLE`, `stays()`, `equity()` and `decide()`. Comment frequency is in `TALK` and `odds()`, and line lengths are in `LIMIT` and `BRIEF`.
- `g` is the whole game state. `g.wear` lists every piece of clothing: `of` is the owner's seat, `at` the holder's seat, `value` its price as a chip (0 while its owner has it), and `pot` whether it is in the pot. You are seat 0.
- A held piece is counted inside its holder's `stack`. `cashOf()` gives the cash alone. All chips together should equal $6,000 plus the value of the pieces that others hold. The one exception is a split pot where nobody's share covers a piece, which lowers that piece's value.
- Browser storage uses `lrp-test-1` for the game and `lrp-settings` for the key and settings. Keep these names and the same web address, or the phone loses its saved game and key.
- The page's security policy allows connections only to `openrouter.ai` and Google Fonts. Any new service has to be added to that line at the top of the file.
- The save file has a `format` number, now 1. Raise it if the layout changes, and keep reading older files.
- The site is served by GitHub Pages. No API key or real personal details belong in the repository.

What has been checked: thousands of simulated hands kept every chip accounted for, and the chat, deals and saving were tested with stand-in replies. How well the real model haggles, and how the shorter remarks sound, still needs real play.

## Hand hint
Beside the flop, turn and river the player (only) sees what they hold, whether it is all on the table, and which single cards would make something better. It is kept out of the log text, so it never reaches a character's model.

## Closing a deal
Talk never closes a clothing deal that involves the player. When an offer is identified (the game's own, the player's words, or a character naming a price), buttons appear: buy or sell the item for the stated price, or "No deal". Chat can haggle the price on the button. Deals between two characters are unchanged.

## When a tie changes
Only a serious personal event changes a tie (kiss, romance, breakup, confession, falling out, made up). The code also throws out any change that talks about the game, clothing or a passing mood, and drops such entries from saved games.

## Underwear
Each character's set has a colour, material and cut, sometimes a print or trim. Once lost clothing puts it on show, the full description appears in their card (and in what the characters are told). No plus-size or heavyset builds are generated.

## Truth-or-dare cards (switch on when starting a new game)
- Everyone starts with $800 and two $100 cards. Cards are chips: bet them from the Item menu. They can't be sold or cashed.
- Win the pot after betting a card and it grows: everyone still in when it went in pays 10% of their cash into it.
- Lose it and the new holder asks "truth or dare?", right after the hand and before any selling.
- Chicken out: 50% of your cash goes into the card.
- Broke? Sell something first, to the highest bid. Nothing left? Accept the round and one of your pieces comes back to sell.
- Dares come from `dares.json`, plus game dares (sell, take off, sell back) that the game carries out.
- Pictures of a dare include you, unless that would show nudity; then it's through your eyes.

## The first time the chips run out
Before any price is named, the table talks over the idea of selling clothes, one line per Continue, and you can join in. Then "Hear the offer" starts the bargaining. (Forced sales in a truth-or-dare round skip this.)
