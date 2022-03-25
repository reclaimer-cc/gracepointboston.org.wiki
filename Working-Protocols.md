# Dealing with Squarespace
Squarespace has a tendency to overwrite new changes to the overall website structure with old settings if someone leaves a Squarespace tab between working sessions, and someone saves while he's away. As a general rule, make sure to always refresh whenever you're starting to work on the website again.

Squarespace also has a tendency to overwrite new changes to pages with the old structure if two people are working on the same section of a page at the same time. As a general rule, try to always let people know what page you're working on, and when you're done. This can be done verbally if at a team work-time. Otherwise, you can use the web team's slack channel to inform others that you're working on a particular page & section. Just be sure to also ping the team for when you're done!

# Saving Changes
As we're all working on the website at the same time without built-in site-wide version control, things can potentially get messy. The main rule for development on the site is:
*always come to this repo and run `make` at the end of each work session, and make sure that the resulting PR is approved by the team lead*.

If it's your first time running `make`, make sure everything is already set up on your machine by first running: `make init`

This will prevent us from accidentally making surprise updates to the production website that we weren't intending on making, and then accidentally leaving them there overnight.

And that's it - and so with that, let's code! :)
