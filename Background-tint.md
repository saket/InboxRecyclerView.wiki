`InboxRecyclerView` applies a soft tint on the list when its covered. When the content page is pulled, the tint is faded away to give a visual indication when the page can be released to collapse.

![](https://github.com/saket/InboxRecyclerView/blob/master/images/background_tint.gif)

It’s also encouraged that apps find other creative ways of communicating this to the user. [Dank](https://saket.me/dank), for example, uses the status bar color to indicate when the content is eligible for collapse.

![](https://github.com/saket/InboxRecyclerView/blob/master/images/status_bar_tint.gif)

By default, a black tint with a maximum opacity of 15% is applied on the list items. This can be customized by using,

```kotlin
recyclerView.tintPainter = TintPainter.uncoveredArea(color = Color.WHITE, opacity = 0.65F)
```
