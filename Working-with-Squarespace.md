# Squarespace Development Tips
Squarespace, while very useful, also can feel a tad wooden - esp. when it comes to creating simple UIs for both the computer / mobile web experience. Here's a few tips we found that might help with working around some of Squarespace's UI to get what we want out of our website:

## Squarespace's column-based layout
Each row of items has 12 columns. As a result, it's easy to place 1,2,3,4, or 6 items within a row. You'll have to get a bit fancy to cleanly get items that span other numbers of columns to fit in the site (ie. for 2 items that each span 5 columns, you'll need an empty spacer on each side of the page so the 2 items can split the 10 remaining center columns evenly).

## Save spacers for vertical spacing
Never use spacers for horizontal spacing (unless trying to fit 5 equally sized items into the same row). Squarespace's 12-column layout only exists on screens wider than 640px. After screens get smaller than that (mobile views), they become single-column, and your spacers will do effectively nothing.

Spacers also do weird things, esp. as you change the screen size, etc. Better to not really play with them, and use definitive pixel / vw / em / rem spacings"

## Background Images
Using Squarespace's "Media" functions to put backgrounds on pages in an index page (which is what we do at the top of almost all of our pages) is generally a bad idea, because the images don't always load equally well on web as well as mobile. In general, it's better to just use the CSS background-image property on the section (instead of on some class in the parallax container).

Good example:
```
<style>
    ...
    section#connect-banner { // The "section" part of this query isn't even necessary - since the section would have a unique ID
        background-image: url("SOME_URL");
    }
    ...
</style>
```
