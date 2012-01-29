The wahjam.git/master branch is monitored for changes and automatically rebuilt.  Any build failures are captured and available via the web interface.

## Buildbot web interface
http://buildbot.wahjam.org

## Failure notifications Atom/RSS feed
These [Atom](http://buildbot.wahjam.org/atom?failures_only=true) and [RSS](http://buildbot.wahjam.org/rss?failures_only=true) feeds provide failure notifications.

## Build testing your patches
It's normal that developers do not have access to all operating systems that Wahjam runs on.

If you are a regular contributor then please get in touch with Stefan Hajnoczi (stefanha@gmail.com) to set up buildbot access - this will let you build test patches before they are committed.

If you are not a regular contributor then rest assured that the buildbot will catch build failures that make it through patch review.  Please go ahead and submit patches even if you cannot test across all operating systems.