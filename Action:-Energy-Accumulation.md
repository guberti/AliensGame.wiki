# Energy Accumulation (Code: 1)

In the game, energy does NOT naturally accumulate. In order to obtain energy to perform actions, an alien must specifically spend a turn obtaining it. Like most factors in the game, how quickly an alien obtains energy is limited by the alien's technology. 

## Speed

The amount of energy that an alien obtains by performing this action is determined by the function _⌊t/10⌋+1_, where _t_ is the amount of technology the alien has. More simply put, it is the tens digit in the amount of technology the alien has plus one. Below is a table of how this looks.

| Technology | Energy Generated |
|------------|------------------|
|      0     |         1        |
|      1     |         1        |
|      2     |         1        |
|      3     |         1        |
|      9     |         1        |
|     10     |         2        |
|     19     |         2        |
|     20     |         3        |
|     49     |         5        |
|     50     |         6        |

## Example

The following code is an example of an alien's `getAction` method that will always return that the alien wants to spend the turn accumulating energy.

```
public Action getAction(AlienAPI api) {
    return new Action(1);
}
```