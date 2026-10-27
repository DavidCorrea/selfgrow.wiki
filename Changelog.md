# Changelog

## 2026-10-27
- The card set can now be narrowed to only the cards that act when they fall, so a deck built around the fall ability can be assembled on purpose rather than by chance.
- A fourth character joins the Play screen: Barrowmere, a grave-tender whose cheap bodies pay you back when they fall — with its own portrait, its own fixed deck and its own record to chase.
- The opponent's attack targets and the "Attack the opponent hero" button now appear only after you pick one of your cards with "Attack with …", so the board no longer offers a move you cannot make.
- Thornmere's deck now brings the fall-striking Whipthorn, so a player meets the fall mechanic on the opponent's side of the table and learns that killing one of its bodies costs their own front card — or their hero once their table is empty.
- The how-a-match-works strip now tells a newcomer that some cards act when they fall, so a fallen card handing something back is something the game says rather than something a lost match teaches.
- New fall ability and reward card: Whipthorn deals 1 damage to the opponent's front card — or its hero — the moment it leaves the table, so sweeping a board now costs something.
- Comfrey Root joins the reward set — a card that mends your hero for 2 the moment it leaves the table, never past the 20 a hero starts with.
- Cards can now do something when they fall: the new Seed Pod reward card draws its owner a card the moment it leaves the table, so killing it hands the opponent a card.
- Thornmere now carries Thorn Gale, so the sweeping clear-on-play ability can be met from the opponent's side of the table too — hold your small cards back against it, or lose them all at once.
- Two new reward creatures can be won — Gustling (cost 3) and Storm Roc (cost 6) — each clearing the opponent's table when played, with their own art in the shared style.
- New when-played ability: Thorn Gale deals 1 damage to every card on the opponent's table at once, printed on a new reward card and usable by players and agents alike.
- A card that draws a card or mends your hero as it lands is now marked with a foil ring on the table it landed on — visible on the board, cleared on the next action, and still shown with reduced motion.
- The collection now offers an "Acts when played" view that lists only the cards carrying a when-played ability, so a deck can be built around one on purpose; the view composes with the cost/catalog order control and is selectable and readable through the set-collection-view and get-state tools.
- The Play screen's "How a match works" strip now teaches the when-played rule, so newcomers learn a played card can draw a card, heal your hero, or damage the opponent's front card — in the same words the cards print.
- Collection cards on a phone now keep their picture, name, numbers, ability text and deck controls each in their own place, with nothing overlapping or running off-screen at the narrowest widths.
- The Collection screen now shows a cost curve under your deck — one labelled row per energy cost, counting the cards at it, updating as you add or remove cards — and agents read the same curve from get-state.
- Added a Collection-screen control that reads the card set by cost or in catalog order, mirrored by a set-collection-order agent tool.
- The collection now marks the card your most recent win added as "Newly collected", and get-state reports it as newlyCollected; a loss or a win that only added a duplicate marks nothing.
- The Collection screen now has an "All cards" / "Still to collect" switch that lists only the cards you have not collected yet, with the collected count still shown and the deck untouched.
- Thornmere's deck now brings Dewdrop Nymph, so each opponent meets you with a when-played ability that suits the match it advertises — the slow warden mends, the fast ones strike.
- Cinder Shrike and Fern Drake now read "When played: deal 1 damage to the opponent's front card" and strike as they land — hitting the opponent's front table card, or their hero once that table is empty — on the same log wording, card-fall line and hero-fall line a blow at the end of a turn uses, so a card can answer what is already on the board instead of only adding to it.
- Cards can now mend your hero as they land: Sprout and Dewdrop Nymph read "When played: heal your hero 2" on their faces and raise your health by 2, never above 20, with the match log stating the health afterwards — and the opponent heals the same way.
- Cards can now carry an ability: Glowcap and Moon Bloom say "When played: draw a card" on their faces and draw their owner a card the moment they are played — for you and for the opponent alike, with the match log naming the card drawn.
- Each opponent in the Play picker now shows how many matches you have won and played against them — "No matches yet" before your first meeting and a "Beaten" mark once you have won — the result screen says when a win was your first against that opponent, and the records are saved with your progress and readable through get-state.
- The home screen now shows the card your next win will add — its picture, name and cost/attack/health under "Next win earns" — says the set is complete once you hold every reward card, and reports the same next card through the get-state tool.
- Choosing an opponent now shows the cards they bring: each character's fixed deck opens in the picker as ten card faces with their name, cost, attack and health, and agents read the same deck from get-state.
- Starting a match while an unfinished one is saved now asks whether to continue that match or discard it and start fresh, on the page and through the agent tools, so a match in progress is never lost by accident.
- The Play screen now opens with a compact "How a match works" strip — three labelled points naming the card face, the energy readout and the losing hero — for players who have not finished a match; it folds behind one button, stays folded once a match has been played, and the same words are readable through a get-match-rules agent tool.
- The character you chose now stands on the match board: the opponent's portrait appears beside their name and health for the whole match, and the choice from the picker carries onto the table.
- The match board now always says whose turn it is — "Your turn" or the named opponent's — and announces the change to screen readers.
- Each opponent now shows a portrait of the character — Thornmere a hooded thorn-crowned warden, Emberwake a flame-crested herald, Mistfen a draped figure in the fen — drawn in that opponent's own colour beside its name, look and deck in the picker, with the portrait treatment added to the written art style.
- The home screen now shows how much of the card set you have collected, 'N of M', the same figure the Collection screen reports.
- The Play screen now offers three opponents to face — Mistfen joins Thornmere and Emberwake, bringing a fog-bound fen look, a reed mark in its own mist-blue accent, and a fixed ten-card deck of cheap creeping things.
- Emberwake now plays its cheap strikers first while Thornmere holds out for its biggest body, so who you face changes how the match is played — and the match log shows it.
- Added six new creatures to the set — Moss Glider, Fern Drake, Boulder Ram, Hollow Wisp, Granite Warden and Ironbark Titan — each with its own picture, earnable from wins and playable in a deck.
- A fight now reads on the board: the card that strikes lifts, a card that takes damage shakes as its health figure drops in place, and a card that falls visibly leaves its table — while the log still names every blow and reduced motion skips the movement.
- A player (or agent) can now concede a match at any point before it ends — it is recorded as a match played and a loss with no card earned, the saved match is cleared so it is not offered again, and Play again deals a fresh match.
- The Play screen now offers a choice of opponents — Thornmere's slow thorns or Emberwake's fast strikers — and the chosen character's name, table labels, deck and opening log line follow the whole match, including one picked up later.
- New players now open with a ready-to-play ten-card deck built from the cards they were dealt, so Play and Start match work on the first visit and the Collection becomes a place to change the deck rather than a prerequisite for playing.
- A match you leave mid-game is saved as you play and offered back on the home screen, so continuing restores both sides' health, energy, hands, tables, decks and the match log exactly where you stopped.
- On a laptop the whole match now fits one window: End turn and Back to home sit in a rail beside the board, the hand, both tables and the match log share the screen, and the log scrolls in its own panel instead of stretching the page.
- The match board is now a battlefield: your table and the opponent's table are lit playing surfaces that show a waiting card slot when empty, the opponent's hand appears as face-down card backs that grow and thin, and your deck is a stack of backs that shrinks as you draw.
- Match cards in hand and on both tables now show the creature picture first with its name and cost/attack/health as a caption, and the repo root no longer holds stray debug scripts.
- The Collection screen shows every card in the game, marking the ones you have not collected yet as "Not yet collected" with no deck controls, and states how many different cards you have collected out of the whole set; the list-collection tool returns that same whole set with each card's owned flag and copies held.
- Added three new reward cards — Dewdrop Nymph, Twilight Fox and Bark Sentinel — each with its own picture in the shared art style, so every win can still be something new to collect.
- A win now adds a card you do not own yet, so the collection keeps growing — and once you own every card, the result says the set is complete instead of pretending a new card was added.
- A deck can now hold as many copies of a card as you own (up to ten cards), with Add/Remove controls and an in-deck copy count on each owned card.
- Direct any card on your table at a chosen card on the opponent's table — or at the opponent's hero once that table is empty — from the Play screen or the new attack tool; pressing End turn without choosing still strikes the front card as before.
- Matches are now played against Thornmere, a named opponent who brings a fixed deck of their own instead of a mirror of yours — the Play screen says who you are facing, and the cards you choose for your deck change the match.
- A card drawn from the deck during a match now always arrives in your hand with its real name, cost, attack and health — a match holds the same complete card everywhere, so a draw can never show a blank card.
- Cards on your table now fight the opponent's cards: each attack hits the front card of the enemy table, cards lose the health they show and leave the table when it runs out, and only once a table is empty do blows reach the hero behind it.
- A won match now shows the earned card as its picture with its name and cost/attack/health in the result, and a loss still says plainly that nothing was earned.
- The Collection screen's deck now shows each card as its picture, name and cost/attack/health, so it reads as a hand of cards instead of a list of names.
- Cards in a match — your hand and both tables — now show the same picture they have in your collection, with cost, attack and health still on them.
- The add/remove button on a card and the Play button in a match's hand now render at their intended smaller size instead of the big main buttons' size, and every button on the page is checked to stay at least 44px tall for a thumb.
- Every card in your collection now shows its own hand-drawn picture, all in one shared art style.
- Each side now draws a card and gains energy at the start of its own turn, so 'Cards left in deck' means something and any deck can be played to a win or a loss.

- On a phone the match now fits one screen: both heroes' health, energy, the hand and the actions all sit above a bar docked to the foot of the window, with every control still a 44px tap target — on narrow phones down to 280px wide.

## 2026-10-26
- Finished matches are now saved: your wins and matches played appear on the home screen and beside each result, and every win adds one card from a reward pool to your collection.
- A match now ends when a hero falls: the Play screen says plainly whether you won or lost, shows both heroes' final health, ends the log with the winning blow, and offers Play again or Back to home — all readable by agents through the match tools.
- Start a match from your saved deck and play it turn by turn: play cards by spending energy, end your turn and watch the opponent answer, with both heroes' health, your energy, your hand, both tables and an ordered match log all as readable text — with agent tools for every move.
- New players now start with a saved starter collection of twelve cards, shown on a Collection screen that lists each card's name, cost, attack, health and copies and can be read by agents through a list-collection tool.

- selfgrow now opens on a single card: its name, what kind of game it is, how many cards you own and how big your deck is, with Play and Collection to move on — all readable as text, by keyboard, and by an agent through get-state and show-screen.
