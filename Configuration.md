### The default configuration

    "radius": 10
    "emotes":
      "coin":
        - "$player$ flips a coin: heads"
        - "$player$ flips a coin: tails"
        - "$player$ flips a coin: it landed on its edge... HOW???"
      "d20":
        - "$player$ throws a 20-sided dice: $random|1|20$"
        - "$player$ throws a D-20: $random|1|20$"

**radius** defines the maximum radius where players can see the emote being performed.

The **emotes** section contains a list of emotes and all the phrases that are tied to each emote.

### Placeholders

$player$ will be replaced with the name of the player that executes the emote.

$random|a|b$ will be replaced by a randomly generated number between "a" and "b", "a" and "b" included.