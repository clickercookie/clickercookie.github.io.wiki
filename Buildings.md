# Buildings
## Breakdown
Buildings are created by creating an instance of the `Building` class and registering it under `Handlers.BUILDING`, requiring the following information in its `BuildingData` parameter:
| Parameter   | Usage       | Type | Required? |
| ----------- | ----------- | ---- | --------- |
| name | The name of the building. Should be capitalized. | `string` | Yes
| namePlural | *Plural* display name for your building. Should be capitalized. | `string` | Yes
| quote | What quote to be put below the name of the building | `string` | Yes     
| upgradeCost | How much it costs to upgrade the building. Multiplied by upgradeCostMultiplier whenever the building is purchased. | `number` | Yes |
| CPSGain | How many cookies per second is gained whenever the building is purchased. | `number` | Yes |
| img | What image file should be used for the building icon. Can be a URL or point to something in the `img/` directory. | `string` | No, default: "unknown.png" |
| upgradeCostMultiplier | How much upgradeCost is multiplied by when building is bought. | `number` | No, default: 1.15 |
| condition() | Should be a function that returns a boolean based on whether the building is unlocked or not. See `ClickerCookie` for example. | `boolean` | Yes |

Here is an example of a "Cat" building:
```js
const cat = new Building({
    name: "Cat",
    namePlural: "Cats",
    quote: "awww kitty kitty",
    upgradeCost: 8,
    CPSGain: 5,
    img: "https://upload.wikimedia.org/wikipedia/commons/6/68/Orange_tabby_cat_sitting_on_fallen_leaves-Hisashi-01A.jpg",
    condition() { return true; }
});
// in your Mod.init() function:
Handlers.BUILDING.register(new Identifier(this.NAMESPACE, "cat"), cat);
```

## CPSGiven vs CPSGain
One of the most confusing parts of creating a building is the difference between the two variables `CPSGiven` and `CPSGain`, below is an explanation for the two of them.
***
`CPSGiven`: How much CPS the building is actively giving you. If you have bought two grandpas, the `CPSGiven` variable for the grandpa will be equal to 2. If you bought 5 keyboards, the CPSGiven variable will be equal to 0.5. <br>
<br>
`CPSGain`: How much CPS a building gives you when you buy one. The `CPSGain` of a keyboard is `0.1`, since that is the amount that it gives you.
***
How these variables work together can further complicate their understanding. When an upgrade for a building is bought, the `CPSGain` is going to be modified by how much that upgrade says it should modify it by, but the `CPSGiven` will also be affected by that number. If the upgrade doubles the `CPSGain`, then the `CPSGiven` will also be doubled.