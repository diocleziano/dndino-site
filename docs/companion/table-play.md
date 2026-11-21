# Combat and Table Play

DnDino Hero is designed to support the player during the session.

The sheet can be used without DnDino, but some features are intended for local table play.

## During Combat

The **Combat** section collects the information you usually need most:

- hit points
- temporary HP
- armor class
- initiative
- speed
- Heroic Inspiration
- conditions
- saving throws
- attacks
- prepared spells
- spell slots
- consumable features and resources
- death saving throws, when the character is at 0 HP

## Attacks

![Attack view with character artwork and weapon cards](../images/hero/en-attacks.webp){ .img-shot loading=lazy }

Choose **Add Attack** to create a card or start from a weapon. Tap **+** to add a weapon in the picker, or expand its description to read the full text. Properties, mastery, effects, and linked spells are grouped into buttons that open their details.

Each attack card shows its attack roll, base damage, and any additional damage. Tap a property, active mastery, or named effect to read more. A magic weapon can have several separate effects, such as the bonus-action attack granted by a **Scimitar of Speed**. **Edit** is at the top of the card. On iPad, swipe horizontally through the cards below the illustration.

## Spells and Powers { #spells }

![Spells and Powers view with caster artwork and the level-three list](../images/hero/en-spells.webp){ .img-shot loading=lazy }

Tap a level on the caster illustration to open its spell list. Tap elsewhere in the scene to close the list. The numbered control changes the magical trail animation and remembers your choice.

- **Prepared** shows spells ready to cast. **All** includes the other spells associated with the character.
- The summary shows your prepared spell count and the class limit. Cantrips have a separate count and limit per class. Once you reach it, remove a cantrip before adding another.
- Open **At higher levels** when present to see changes to damage, targets, duration, or other effects. For cantrips, this text describes scaling with character level.
- Expand the **Magic implement** card to read focus details. If it has charges, you can see the effect, recovery rule, and counter.

## Spell Slots and Casting { #spell-slots }

Tap **Use** to spend a slot at the spell’s base level. The arrow beside it shows available higher-level slots, including for spells that gain no additional effect. **Undo** briefly replaces the button and allows you to recover the slot within five seconds.

The list shows **Available slots** and provides manual adjustments. Slot pools follow the character’s sources of magic. Set up **Additional Slots** separately. A long rest restores slots according to the rules for their source.

### Casting from an Item

The item menu shows the source, the available uses, and the cost. Casting updates the same counter you see in **Equipment**, including counters tied to a specific effect. If you have also prepared the spell yourself, you can choose a personal slot or the item. **Undo** also restores charges or uses spent through an item.

Examples from the SRD catalog:

- The **Candle of Invocation** and **Chime of Opening** have one and ten uses respectively, with no recharge.
- The **Helm of Brilliance** has four separate pools. Each spell consumes its corresponding gem.
- The **Wind Fan** tracks attempts since dawn and shows the risk of breaking on the next cast. Resolve the roll and any resulting breakage at the table.

## Conditions and Concentration { #conditions }

In **Conditions**, tap the name of the concentration spell to open its details. Tap **×** to end concentration. Casting another concentration spell replaces the previous one. Undoing the cast promptly can restore the previous concentration.

You can also manage the character’s conditions from the **Conditions** card. Their effects during play are resolved at the table.

## Local DnDino Connection

The apps connect over the local network. The player selects the Mac in Hero, and the GM approves from the **Hero** panel in DnDino’s bottom bar. Live, chat and sheet transfer are available on iOS/iPadOS 17 or later.

For pairing, sheet transfer, Live and chat, see the [player guide](dndino-sync.md) or the [GM guide](../sections/hero-sync.md).

Hero notifications try to describe what happened:

- damage taken
- healing received
- temporary HP updated
- Heroic Inspiration gained or removed
- conditions applied
- sheet updated

## Private Chat

Open **Chat** in **Settings → DnDino Connection** after pairing. When a message arrives with the chat closed, the GM sees an unread badge in DnDino’s bottom bar. Each pairing has its own conversation.
