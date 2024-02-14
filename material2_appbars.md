# AppBar

App bars are containers that provide the user access to key features and navigation items. There are
two types of app bars, top app bars and bottom app bars. Their respective appearance and purpose are
as follows:

| Type           | Appearance                       | Purpose                                                                                                                                     |
|----------------|----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Top app bar    | Across the top of the screen.    | Provides access to key tasks and information. Generally hosts a title, core action items, and certain navigation items.                     |
| Bottom app bar | Across the bottom of the screen. | Typically includes core navigation items. May also provide access to other key actions, such as through a contained floating action button. |

<!-- Figure 1 -->
<div align="center"><img src="https://github.com/iZakirSheikh/toolkit/assets/46754437/bf5ca544-207e-4ca9-aaa8-f3db6b1065fb" width= "50%"></div>
<div align="center">Figure 1. A top app bar (left) and a bottom app bar (right).</div>

<!-- Figure 1 -->
**TopAppBar**

The following table outlines the 2 types of top app bars:
<div align="center">

| Type                                                                      | Visual                                                                                                 |
|---------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| TopAppBar: For screens that don't require a lot of navigation or actions. | ![image](https://github.com/iZakirSheikh/toolkit/assets/46754437/d4c2fbda-386c-4900-baa8-e2347803d1fc) |
| LargeTopAppBar: For screens that require a lot of navigation and actions. | ![image](https://github.com/iZakirSheikh/toolkit/assets/46754437/019f4cf7-b3de-42e7-9682-f995920ba6a7) |

</div>

<!-- Usage and Example & Preview -->

# AppBar

App bars are containers that provide the user access to key features and navigation items. There are
two types of app bars, top app bars and bottom app bars. Their respective appearance and purpose are
as follows:

| Type           | Appearance                       | Purpose                                                                                                                                     |
|----------------|----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Top app bar    | Across the top of the screen.    | Provides access to key tasks and information. Generally hosts a title, core action items, and certain navigation items.                     |
| Bottom app bar | Across the bottom of the screen. | Typically includes core navigation items. May also provide access to other key actions, such as through a contained floating action button. |

<!-- Figure 1 -->
<div align="center"><img src="https://github.com/iZakirSheikh/toolkit/assets/46754437/bf5ca544-207e-4ca9-aaa8-f3db6b1065fb" width= "50%"></div>
<div align="center">Figure 1. A top app bar (left) and a bottom app bar (right).</div>

<!-- Figure 1 -->
**TopAppBar**

The following table outlines the 2 types of top app bars:
<div align="center">

| Type                                                                      | Visual                                                                                                 |
|---------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| TopAppBar: For screens that don't require a lot of navigation or actions. | ![image](https://github.com/iZakirSheikh/toolkit/assets/46754437/d4c2fbda-386c-4900-baa8-e2347803d1fc) |
| LargeTopAppBar: For screens that require a lot of navigation and actions. | ![image](https://github.com/iZakirSheikh/toolkit/assets/46754437/019f4cf7-b3de-42e7-9682-f995920ba6a7) |

</div>

<!-- Usage and Example & Preview -->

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

### Preview

| Collapsable ExitUnitCollapsed **LargeTopBar**                                                             | Collapsable ExitUnitCollapsed **TopAppBar**                                                               | Collapsable EnterAlways                                                                                  |
|-----------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| <img src="https://github.com/iZakirSheikh/toolkit/assets/46754437/79f547ea-57c6-4dfc-a8b9-7f7c35ed9489" > | <img src="https://github.com/iZakirSheikh/toolkit/assets/46754437/27d14c95-8450-41d7-9598-3b58c6cb4ad4" > | <img src="https://github.com/iZakirSheikh/toolkit/assets/46754437/607b1d3c-c7f5-4fed-a750-abc9e8bd37f8"> |

### Usage

### Usage

The largeTopBar is a composable function that allows you to easily create dynamic app bars in your
Android apps. By customizing its scrollBehaviours, you can achieve various collapsing behaviors
similar to the LargeTopAppBar in Material3. Additionally, setting different values for the maxHeight
property lets you create medium-sized app bars, giving you more flexibility in your UI design.

```
val topAppBarScrollBehavior = TopAppBarDefaults.exitUntilCollapsedScrollBehavior()
Scaffold(
    // Utilize nested scroll from topAppBarScrollBehavior.
    modifier = Modifier.nestedScroll(topAppBarScrollBehavior.nestedScrollConnection),
    topBar = {
        // Employ LargeAppBar for comprehensive app bar functionality.
        LargeAppBar(  
            isLarge = showLargeBar,
            windowInsets: WindowInsets = TopAppBarDefaults.windowInsets,
            style: TopAppBarStyle = TopAppBarDefaults.largeAppBarStyle(),
            label = "Title",
            onBack = onBack,
            navigationIcon = {
                // TODO - Implement Navigation Icon
            },
            actions = {
                // TODO - Implement Action Row
            },
            scrollBehavior = topAppBarScrollBehavior
        )
    }
) { inner ->
    // Implement content.
}
```


