## Disclaimer 

This is a parking place for **some** information about Curiosity Machine video analytics. Our analytics strategy is a living thing right now, so this should not be regarded as a source of truth about what we are tracking and how, but some useful documentation and information will be collected here.

## Types of videos

We have videos displayed in (at least) three ways on the site as of writing this:

* HTML 5 `<video>` elements
* [`mediaelement.js`](http://mediaelementjs.com/) video players *(deprecated)*
* Youtube [iframe embeds](https://developers.google.com/youtube/iframe_api_reference)

## Historical tracking

Here's a rough summary with approximate dates: 

* **December 2014:** we added tracked basic play/pause/ended type events on mediaelement.js videos
* **May 2016:** we started taking videos out of mediaelement.js and moving them to `<video>` tags, so the tracking stopped for those
* **October 2016:** now we track explicitly marked videos through [`ga-track.js`][ga-track.js] currently active on inspiration videos, like [so][inspiration-vid-tracking]
* We're working to add Youtube embed tracking in, through the [Youtube player API][Youtube-api]
* And we're intending to refine the events tracked as we learn what it is we want to learn from video analytics

[ga-track.js]: https://github.com/Iridescent-CM/curiosity-machine/blob/7794efa4d13d0e204e485e24d064efef0d5ee06c/curiositymachine/static/js/ga-track.js#L9
[inspiration-vid-tracking]: https://github.com/Iridescent-CM/curiosity-machine/blob/7794efa4d13d0e204e485e24d064efef0d5ee06c/challenges/templates/challenges/edp/inspiration.html#L54
[Youtube-api]: https://developers.google.com/youtube/iframe_api_reference

## Video events

Right now the events sent to Google Analytics are tied tightly to the underlying [media events](https://www.w3.org/TR/html5/embedded-content-0.html#mediaevents) emitted in the browser. That means as the spec evolves and browsers implement it, the meaning of our tracked events in GA will change too. 

[Here's the MDN page](https://developer.mozilla.org/en-US/docs/Web/Guide/Events/Media_events) describing them; notice it doesn't fully agree with the w3 definitions. I don't know what's up with that. Here's a [w3 demo page](https://www.w3.org/2010/05/video/mediaevents.html) that might help?

Here's a quick summary of the events tracked and generally what they do or don't mean:

* **Loading** tracks `loadstart`, and gives us a sense of the number of times a video file started loading on a page, whether it was viewed at all or not
* **Play** tracks `playing`, which is supposed to essentially track clicks of the play button. So when a video is started, or re-started after being paused, this should fire. It's unclear whether `playing` or `play` is the proper event to watch.
* **Pause** tracks `pause`, which is fired when playback is paused
* **Seek** tracks `seeked`, which is supposed to track when a user uses the time slider to jump to a new part of the video, although it seems to sometimes fire several times in one seek
* **Ended** tracks `ended`, which is fired when the video stops because the end of the video was reached. It does not guarantee that parts of the video weren't skipped (it's not an indicator of 100% watched). Also, anecdotally it seems like a lot of people stop the video short of the very end, so this event doesn't fire as much but people might still effectively be watching the whole video.
