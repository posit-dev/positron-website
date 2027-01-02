# Action Bars

Discover how Positron’s Action Bars put essential functionality at your fingertips with context-aware buttons, menus, and controls throughout the interface.

Positron uses Action Bars throughout the application to put essential functionality at your fingertips.

[![Positron IDE showing action bars in various panes including the Editor, Console, Variables pane, and Plots pane.](images/action-bars.png)](images/action-bars.png "Action Bars")

Action Bars

## Anatomy of an Action Bar

### Regions

An Action Bar is divided into three regions: left, center, and right. Every Action Bar includes the left and right regions, while the center region appears only when needed. The most important actions are typically placed on the left.

[![An action bar divided into three labeled sections: left, center, and right.](images/action-bar-regions.png)](images/action-bar-regions.png "Action Bar Regions")

Action Bar Regions

### Elements

Action Bars are made up of Action Bar Elements.

| Element | Description |
|----|----|
| ![Action Bar Button](images/action-bar-button.png) ![Action Bar Button With Text](images/action-bar-button-with-text.png) | **Button**: Executes an action. |
| ![Action Bar Menu Button](images/action-bar-menu-button.png) | **Menu button**: Displays a drop-down menu of actions. |
| ![Action Bar Split Menu Button Right](images/action-bar-split-menu-button-right.png) ![Action Bar Split Menu Button Left](images/action-bar-split-menu-button-left.png) | **Split menu button**: Displays a drop-down menu of actions with a default action button on the left. |
| ![Action Bar Toggle](images/action-bar-toggle.png) | **Toggle**: Toggles between options. |
| ![Action Bar Checkbox](images/action-bar-checkbox.png) | **Checkbox**: Enables or disables an option. |
| ![Action Bar Information](images/action-bar-information.png) | **Information**: Displays contextual information. |
| ![Action Bar Separator](images/action-bar-separator.png) | **Separator**: Separates elements. |
| ![Action Bar Overflow Button](images/action-bar-overflow-button.png) | **Overflow Button**: Displays a drop-down menu of overflow actions. |

### Tooltips

Hold the pointer over an Action Bar Element to reveal its tooltip and quickly understand what it does.

[![Action bar showing a tooltip that reads 'Restart Python' when hovering over the restart button.](images/action-bar-tooltip.png)](images/action-bar-tooltip.png "Action Bar Tooltip")

Action Bar Tooltip

## Top Action Bar

The Top Action Bar helps you manage your work. On the left, you will find actions to create or open files and folders. In the center, you can navigate backward and forward through recent cursor positions and use the command center to quickly access Positron commands or locate files in your project. On the right, the [interpreter selector](managing-interpreters.llms.md) lets you start new interpreters or switch between running ones, while the folder selector allows you to open recently used folders, either in the current window or a new one.

[![Annotated top action bar showing New File/Folder, Open File/Folder, Backward/Forward navigation, Command Center search, Interpreter Selector, and Folder Selector.](images/top-action-bar.png)](images/top-action-bar.png "Top Action Bar")

Top Action Bar

## Wrapping up

Action Bars surface the most important and frequently used actions in each area of the product, so you do not have to rely on the Command Palette to find everything. Because they are contextual, Action Bars present the tools you need right where you need them, helping you stay focused and work more efficiently in Positron.
