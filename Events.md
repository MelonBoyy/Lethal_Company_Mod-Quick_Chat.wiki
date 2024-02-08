# RadialMenuManager

## On Pre & Post Register

Runs _**before**_ the MainMenu is registered. <br>
`OnMainMenuPreRegister`

Runs _**after**_ the MainMenu is registered. <br>
`OnMainMenuPostRegister`

## On Pre & Post Exit

Runs _**before**_ the RadialMenus are destroyed. <br>
`OnPreExit`

Runs _**after**_ the RadialMenus are destroyed. <br>
`OnPostExit`

## On Ready

Runs once the registered RadialMenus are fully created. <br>
`OnReady`

# RadialMenuInput

## On Input Pre & Post Loaded

Runs _**before**_ the Input is loaded. <br>
`OnInputPreLoaded`

Runs _**after**_ the Input is loaded. <br>
`OnInputPostLoaded`

## On Input Pre & Post Unloaded

Runs _**before**_ the Input is unloaded. <br>
`OnInputPreUnloaded`

Runs _**after**_ the Input is unloaded. <br>
`OnInputPostUnloaded`

## On Input Go Back

Runs when the player tries to go back a menu. <br>
`OnInputGoBack`

## On Input Toggle

Runs when the player tries to open or close the menu. <br>
`OnInputToggle`

Parameters:
* activated - Whether the menu is now open or closed

# RadialMenuHUD

## On HUD Pre & Post Loaded

Runs _**before**_ the HUD is loaded. <br>
`OnHUDPreLoaded`

Runs _**after**_ the HUD is loaded. <br>
`OnHUDPostLoaded`

## On HUD Pre & Post Unloaded

Runs _**before**_ the HUD is unloaded. <br>
`OnHUDPreUnloaded`

Runs _**after**_ the HUD is unloaded. <br>
`OnHUDPostUnloaded`

## On HUD Chat Preview Updated

Runs when the Chat Preview is updated. <br>
`OnHUDChatPreviewUpdated`

Parameters:
* text - The text that the Chat Preview is updated with.

## On HUD Recent Text Updated

Runs when the Recent Text is updated. <br>
`OnHUDRecentTextUpdated`

Parameters:
* text - The text that the Chat Preview is updated with.

# RadialButton (Object)

## On RadialButton Pre & Post Clicked

Runs _**before**_ the RadialButton is clicked. <br>
`PreRadialButtonClicked`

Runs _**after**_ the RadialButton is clicked. <br>
`PostRadialButtonClicked`