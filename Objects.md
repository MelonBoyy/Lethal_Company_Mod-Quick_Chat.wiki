# RadialMenu

## Properties

### `GameObject gameObject` <br>
**Description:** The Main GameObject of the RadialMenu. <br>
**Default:** `NULL` <br>
**Encapsulation:** `READ-ONLY`

### `Transform transform` <br>
**Description:** The Transform of the RadialMenu. <br>
**Default:** `NULL` <br>
**Encapsulation:** `READ-ONLY`

### `List<RadialButton> radialButtons` <br>
**Description:** The list of RadialButtons for the RadialMenu to use and organize. <br>
**Default:** `new List<RadialButton>()` <br>
**Encapsulation:** `READ & WRITE`

### `string name` <br>
**Description:** The Name of the RadialMenu. <br>
**Default:** `"Menu"` <br>
**Encapsulation:** `READ & WRITE`

### `bool saveToHistory` <br>
**Description:** If the RadialMenu should be saved to the RadialMenuHistory. <br>
**Default:** `true` <br>
**Encapsulation:** `READ & WRITE`

### `float radialOffset` <br>
**Description:** The offset that the RadialMenu takes when organizing the buttons in a unit circle pattern. <br>
**Default:** `UnitCircleOffset.BOTTOM` <br>
**Encapsulation:** `READ & WRITE`

### `float outwards` <br>
**Description:** The distance from the center to a RadialButton. <br>
**Default:** `175f` <br>
**Encapsulation:** `READ & WRITE`

### `bool created` <br>
**Description:** If the RadialMenu has been created or not. <br>
**Default:** `false` <br>
**Encapsulation:** `READ-ONLY`

## Methods

### `void AddRadialButton(RadialButton button)` <br>
**Description:** Adds a RadialButton at the end of the `radialButtons` list. <br>
**Parameters:**
* `RadialButton button` - The RadialButton to add.

### `void InsertRadialButton(RadialButton button, int i)` <br>
**Description:** Inserts a RadialButton at the specified index of the `radialButtons` list. <br>
**Parameters:**
* `RadialButton button` - The RadialButton to insert.
* `int i` - The index to insert the RadialButton at.
