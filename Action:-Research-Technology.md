# Research Technology (Code: 2)

In the game, technology must be researched in order to have access to it. All aliens start off with one tech.

## Cost

The amount of energy that an alien needs to advance to the next level of tech is determined by the level of technology they are currently at. For example, to progress from one to two tech, one energy is needed. To progress from two to three, you need two energy. Below is a table of this interaction.

| Current Tech | Energy required to advance tech |
|------------|------------------|
|      0     |         0        |
|      1     |         1        |
|      2     |         2        |
|      3     |         3        |
|      4     |         4        |
|      5     |         5        |

## Example

The following code is an example of an alien's `getAction` method that will always return that the alien wants to spend the turn researching technology, but only if it has enough energy to do so. Otherwise, the alien will gather energy.

`public Action getAction(AlienAPI api) {`
`    if (api.energy() > api.tech()) { // Alien must make sure that it has energy left after researching to stay alive`
`        return new Action(2); // Research tech'
`    } else {`
`        return new Action(1); // Accumulate energy`
`    }`
`}`