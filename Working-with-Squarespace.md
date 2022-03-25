# Squarespace Development Tips
Squarespace, while very useful, also can feel a tad wooden - esp. when it comes to creating simple UIs for both the computer / mobile web experience. Here's a few tips we found that might help with working around some of Squarespace's UI to get what we want out of our website:

## Squarespace's column-based layout
Each row of items has 12 columns. As a result, it's easy to place 1,2,3,4, or 6 items within a row. You'll have to get a bit fancy to cleanly get items that span other numbers of columns to fit in the site (ie. for 2 items that each span 5 columns, you'll need an empty spacer on each side of the page so the 2 items can split the 10 remaining center columns evenly).

## Save spacers for vertical spacing
Never use spacers for horizontal spacing (unless trying to fit 5 equally sized items into the same row). Squarespace's 12-column layout only exists on screens wider than 640px. After screens get smaller than that (mobile views), they become single-column, and your spacers will do effectively nothing.

Spacers also do weird things, esp. as you change the screen size, etc. Better to not really play with them, and use definitive pixel / vw / em / rem spacings"
