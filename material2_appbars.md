**AppBar**

App bars are containers that provide the user access to key features and navigation items. There are
two types of app bars, top app bars and bottom app bars. Their respective appearance and purpose are
as follows:

| Type           | Appearance                       | Purpose                                                                                                                                     |
|----------------|----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Top app bar    | Across the top of the screen.    | Provides access to key tasks and information. Generally hosts a title, core action items, and certain navigation items.                     |
| Bottom app bar | Across the bottom of the screen. | Typically includes core navigation items. May also provide access to other key actions, such as through a contained floating action button. |

![image](https://github.com/iZakirSheikh/toolkit/assets/46754437/bf5ca544-207e-4ca9-aaa8-f3db6b1065fb)
<div align="center">_Figure 1. A top app bar (left) and a bottom app bar (right)._</div>

**TopAppBar**

The following table outlines the four types of top app bars:

| Type                                                                          | Example                         | Visual                                                                                                 |
|-------------------------------------------------------------------------------|---------------------------------|--------------------------------------------------------------------------------------------------------|
| Small: For screens that don't require a lot of navigation or actions.         | TopAppBar                       | ![image](https://github.com/iZakirSheikh/toolkit/assets/46754437/d4c2fbda-386c-4900-baa8-e2347803d1fc) |
| Center aligned: For screens that have a single, primary action.               | Center aligned top app bar(N/A) | ![image](https://github.com/iZakirSheikh/toolkit/assets/46754437/567b66ee-9ee5-4368-907b-0b95635a9c50) |
| Medium: For screens that require a moderate amount of navigation and actions. | Medium top app bar(N/A)         | ![image](https://github.com/iZakirSheikh/toolkit/assets/46754437/5b95c2c3-4e04-496f-9610-f3b6a414dc05) |
| Large: For screens that require a lot of navigation and actions.              | LargeTopAppBar                  | ![image](https://github.com/iZakirSheikh/toolkit/assets/46754437/019f4cf7-b3de-42e7-9682-f995920ba6a7) |

## API surface

The various composables that allow you to implement the four different top app bars are quite
similar. They share several key parameters:

* `title`: The text that appears across the app bar.
* `navigationIcon`: The primary icon for navigation. Appears on the left of the app bar.
* `actions`: Icons that provide the user access to key actions. They appear on the right of the app
  bar.
* `scrollBehavior`: Determines how the top app bar responds to scrolling of the scaffold's inner
  content.
* `style`: Determines how the app bar appears.

## Scroll behavior

You can control how the app bar responds when the user scrolls the given `scaffold's` inner content.
To do so, create an instance of `TopAppBarScrollBehavior` and pass it to your **top app bar** for
the
`scrollBehavior` parameter.

There are three types of `TopAppBarScrollBehavior`. They are as follows:

* `enterAlwaysScrollBehavior`: When the user pulls up the `scaffold's` inner content, the top app
  bar
  collapses. The app bar **expands** when the user then pulls down the inner content.
* `exitUntilCollapsedScrollBehavior`: Similar to `enterAlwaysScrollBehavior`, though the app bar
  additionally expands when the user reaches the end of the `scaffold's` inner content.
* `pinnedScrollBehavior`: The app bar remains in place and does not react to scrolling.

The following examples implement several of these options.

## Examples

The following sections provide implementations for the four different types of **top app bars**,
including varying examples of how you can control **scroll behavior**.

