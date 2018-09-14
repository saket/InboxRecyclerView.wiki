`ExpandablePageLayout` offers multiple ways of receiving callbacks for observing changes to the its movement.

#### State changes

There are four different states:

- `PageState.COLLAPSING`
- `PageState.COLLAPSED`
- `PageState.EXPANDING`
- `PageState.EXPANDED`

These can be accessed using `ExpandablePage.currentState` or by registering callbacks,

```kotlin
expandablePage.addStateChangeCallbacks(object:  SimplePageStateChangeCallbacks() {

  override fun onPageAboutToExpand(expandAnimDuration: Long) {}

  override fun onPageExpanded() {}

  override fun onPageAboutToCollapse(collapseAnimDuration: Long) {}

  override fun onPageCollapsed() {}
})

```

#### Overridable functions
`ExpandablePageLayout` also offers the same set of callbacks as open functions that can be overridden when subclassing it. This can also be useful for apps that use a View driven navigation stack instead of multiple Activities or Fragments.

```kotlin
class Screen(context: Context) : ExpandablePageLayout(context) {
  
  override fun onPageAboutToExpand(expandAnimDuration: Long) {
    // For rent.
  }

  override fun onPageExpanded() {
    // For rent.
  }

  override fun onPageAboutToCollapse(collapseAnimDuration: Long) {
    // For rent.
  }

  override fun onPageCollapsed() {
    // For rent.
  }
}
```

#### Pull-to-collapse gesture

```kotlin
expandablePage.addOnPullListener(object: SimpleOnPullListener() {

  override fun onPull(...) {}

  override fun onRelease(collapseEligible: Boolean) {}
})
```

