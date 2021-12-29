Currently, we use open source [Videojs](https://videojs.com/) for rendering our videos on solutions.acharyaprashant.org. We're also using a paid videoJs plugin ([Nuevo](https://www.nuevodevel.com/nuevo/)) for customizing the look and feel of the VideoJs. 

The trouble with Nuevo is that they're not very responsive with our queries and requests for new features. So we want to take full control of VideoJs. So that we can build our own custom features.

In this recording - [Grokking VideoJS](https://youtu.be/u7NqkFO6oZ4), I've captured some of the things that I had experimented with to customize Videojs. 

Github repo for code shown in the video above - https://github.com/anshulkhare7/grok-videojs

**Resources**

https://github.com/streamroot/videojs-hlsjs-plugin with this iOS (and safari) doesn’t work. Instead of this, using https://github.com/video-dev/hls.js/. Now video playback works in iOS.

https://github.com/chrisboustead/videojs-hls-quality-selector (quality selector not working in iOS)

https://github.com/prateekrastogi/videojs-landscape-fullscreen Rotate to landscape to enter Fullscreen - not helping with fullscreen control bar styling issue

* Overlay buttons - https://www.npmjs.com/package/videojs-overlay-buttons
* Overlay text - https://www.npmjs.com/package/videojs-overlay

**Tutorials**

* VideoJs basics VerkkoNet - https://www.youtube.com/watch?v=8eUStyE2rNY
* Adding a quality selector icon - https://www.youtube.com/watch?v=AW6sUa3MoCk

**Some resources worth exploring**

* https://howvideo.works/
* https://github.com/spodlecki/videojs-event-tracking
* https://github.com/brightcove/videojs-contextmenu-ui (Needs contexmenu event to be fired. Not sure how to do)
* Overlay titles - https://www.npmjs.com/package/videojs-titleoverlay
* Show logo on video - https://www.npmjs.com/package/videojs-logo
* Icon fonts - https://www.npmjs.com/package/videojs-font




 