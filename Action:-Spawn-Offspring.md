# Spawn Offspring (Code: 3)

In the game, one way for your alien to prosper is for it to make copies of itself. The ability to make copies of yourself is not limited by your technology, only by your amount of energy. It costs three energy to create an offspring with zero power (an alien with zero power will die instantly).

## Offspring energy

The amount of energy that an offspring starts out with depends on the amount of power that you use to create your offspring. In addition to the three energy used to create the offspring, additional energy may be placed into it. If al alien spends five energy instead of three when creating its offspring, its offspring will start out with two instead of zero energy. There is no limit to how much energy you can give your offspring. Below is a table of this relationship.

| Energy used | Energy in offspring |
|------------|------------------|
|      3     |         0        |
|      4     |         1        |
|      5     |         2        |
|      6     |         3        |

## Offspring technology

Normally, alien offspring start out with only one tech. However, if a parent alien starts them out with enough energy, the offspring will obtain a fraction of the parent's technology. This does not cause the parent alien to lose any technology. Below is a _finite_ table that displayes where the tech bonuses are.

| Energy used | Tech in offspring |
|------------|------------------|
|3-4|1|
|5-9|25% of parent's tech|
|10-14|50% of parent's tech|
|15+|100% of parent's tech|

## Utilization notes

When creating a _Action_ object to represent an alien's desired behavior, the _code_ should always be three and **the _power_ should be the amount of energy that you want the offspring to start out with!**

## Example

The following code is an example of an alien's `getAction` method that will detect if the alien has enough energy to spawn offspring based on the amount of tech they should start out with. If the alien has enough energy, it will spawn offspring. Otherwise, it will accumulate more energy.

```
public Action getAction(AlienAPI api) {
    final int OFFSPRING_ENERGY = 1;

    // > instead of >= because the parent needs one energy left
    // over after spawning in order to survive
    if (api.energy() > 3 + OFFSPRING_ENERGY) { 
        return new Action(3, OFFSPRING_ENERGY);
    } else {
    return new Action(1);
    }
}
```