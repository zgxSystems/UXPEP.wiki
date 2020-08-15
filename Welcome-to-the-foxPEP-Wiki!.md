<b>Release 2.1 <i>Humility</i></b>

Quoted descriptions from wiki.mozilla.org or kb.mozillazine.org


<b>Engine One – Content Rendering</b>


gl.msaa-level - 0

This preference controls if the browser graphics libraries will utilize multi-sample anti-aliasing.

gl.multithreaded - true

This preference controls whether to use multiple threads for the browser graphics libraries.

image.cache.timeweight - 0

This preference controls how long the browser will keep images cached before discarding.

image.mem.decode_bytes_at_a_time - 49152

This preference controls how many bytes of a queried image to decode at one given time.

image.mem.max_ms_before_yield - 0

This preference controls how many milliseconds to wait for before drawing a decoded image.

image.onload.decode.limit - 0

This preference controls how fast images are rendered as soon as they come into view.

layers.acceleration.enabled - true

This preference controls the state of GPU acceleration. Dependent on below for full effect.

layers.acceleration.force-enabled - true

This preference controls the state of GPU acceleration. Dependent on above for full effect.

layers.componentalpha.enabled - true

This preference controls the state of component alpha, or subpixel anti-aliasing.

nglayout.initialpaint.delay - 0

"Mozilla applications render web pages incrementally - they display what's been received of a page before the entire page has been downloaded. Since the start of a web page normally doesn't have much useful information to display, Mozilla applications will wait a short interval before first rendering a page. This preference controls that interval."


<b>Engine Two – Scrolling Fluidity</b>


general.smoothScroll - false

This preference controls the state of smooth scrolling.

gfx.canvas.azure.backends - cg,skia,cairo

This preference determines the backend to use when rendering the page canvas.

gfx.content.azure.backends - cg,skia,cairo

This preference determines the backend to use when rendering page content.

gfx.webrender.all - true

This preference controls the state of WebRender.

layers.offmainthreadcomposition.frame-rate - 60

This preference determines the targeted Off Main Thread Composition frame rate.

layout.frame_rate - 60

This preference determines the targeted browser frame rate.

layout.frame_rate.precise - true

This preference determines how accurately the browser enforces a targeted frame rate.

mousewheel.acceleration.start - 1

This preference determines how many times the mouse wheel must complete a
singular turn before the page can scroll.

mousewheel.min_line_scroll_amount - 20

This preference determines the minimum amount of lines to be panned when the
mouse wheel completes one singular turn.

toolkit.scrollbox.smoothScroll - false

"When more tabs are present on the tab strip than can be displayed at once, the tab strip becomes scrollable to handle the overflow. Switching to another tab that is not currently in view will cause the tab strip to scroll so that the tab is visible. This preference determines whether to scroll the new tab into view smoothly, or to have it snap into view."

toolkit.scrollbox.verticalScrollDistance - 5

This preference determines the panning distance to scroll each time an arrow key is pressed.

webgl.max-warnings-per-context - 0

This preference determines the maximum amount of warnings WebGL will issue per context.


<B>Engine Three – Resource Efficiency</b>


browser.cache.disk.enable - false

This preference determines if the browser will use the system hard disk for caching.

browser.cache.memory.max_entry_size - 640

This preference controls the maximum size of an entry stored in memory.

browser.cache.offline.enable - false

This preference determines if the browser will cache data when offline to use in the future.

browser.fullscreen.animate - false

This preference determines if newer browsers will animate a transition into full screen view.

browser.fullscreen.animateUp - 0

This preference determines if older browsers will animate a transition into full screen view.

browser.sessionhistory.max_entries - 9

This preference determines how many previous pages the browser can keep cached.

browser.sessionhistory.max_total_viewers - 0

“This preference limits the maximum number of pages stored in memory.”

browser.sessionstore.interval - 900000

This preference determines how often (in ms) the browser backs up the current session.

browser.tabs.animate - false

This preference determines if the browser will animate opening or closing a tab.

browser.urlbar.delay - 0

This preference determines how fast the autocomplete feature will display under the address bar as soon as text is entered into it.

media.webm.enabled - false

This preference controls the browser’s ability to play VP8 and VP9 video streams.

memory.free_dirty_pages - true

This preference manages intelligent memory allocation.


<b>Engine Four – Browser Hardening</b>


beacon.enabled - false

This preference controls websites' ability to track the browser after it has left the site.

browser.send_pings - false

"The Web Applications 1.0 specification (also known as HTML5) defines a new attribute for <a> elements: ping. This attribute contains one or more URIs to “ping” (send a POST request to) when the user clicks the link. The attribute would be useful for letting websites track visitors’ clicks."

datareporting.policy.dataSubmissionEnabled - false

This preference controls the state of Firefox Health Report on versions 41 and up.

device.sensors.enabled - false

This preference controls websites' ability to read embedded device environmental sensors.

dom.event.clipboardevents.enabled - false

This preference controls websites' ability to record instances of using the system clipboard.

experiments.enabled - false

This preference determines if the browser can conduct experimental studies.

geo.enabled - false

This preference controls websites' ability to autonomously acquire the user’s location.

media.navigator.enabled - false

This preference controls websites' ability to interface with the device camera and microphone.

media.peerconnection.enabled - false

This preference controls the state of WebRTC.

network.allow-experiments - false

This preference determines if the browser can conduct experimental studies.

network.cookie.cookieBehavior - 1

"This preference controls how the browser allows cookies."

network.http.referer.trimmingPolicy - 1

"Controls how much referrer to send regardless of origin."

network.http.referer.XOriginTrimmingPolicy - 1

"Controls how much referrer to send across origins."

network.http.speculative-parallel-limit - 0

This preference controls the amount of speculative parallel connections that can be automatically made every time the cursor hovers over a link.

network.IDN_show_punycode - true

"IDN support allows users to enter domain names containing extended characters that aren’t supported in “standard” URLs. This makes it possible for international websites to register domain names using characters native to local languages. In order to expand the number of characters allowable in domain names to include all Unicode characters, a type of encoding called "Punycode" was developed. This encoding uses legal characters in domain names—dashes, letters, and numbers—to represent Unicode characters. When IDN support is enabled, Mozilla recognizes domain names encoded this way and converts them into Unicode strings. Thus, a domain name that looks like http://xn--tdali-d8a8w.lv/ is converted into a domain name that looks like http://tūdaliņ.lv. Mozilla’s initial response to phishing attacks using IDNs (after disabling IDNs entirely) was to display the punycode form of IDN URLs. This preference determines whether all IDNs displayed in the browser are displayed as punycode or as Unicode."

network.predictor.enabled - false

This preference controls the state of the browser predictor.

privacy.firstparty.isolate - true

This preference controls the isolation of cookies to first party domains.

privacy.trackingprotection.enabled - true

This preference controls the state of built-in tracking protection.

privacy.trackingprotection.cryptomining.enabled - true

This preference controls the state of built-in cryptominer blocking.

privacy.trackingprotection.fingerprinting.enabled - true

This preference controls the state of built-in fingerprinting blocking.

social.remote-install.enabled - false

This preference controls the state of remote installs.

social.toast-notifications.enabled - false

This preference controls the state of toast notifications.


<b>Engine Five – Bloat Trimming</b>


network.dns.localDomains - (Refer To Engine Configuration)

This preference effectively specifies which domains the browser should block by redirecting their addresses to the OS instead of the DNS server. It is in essence, a built-in hosts file.


<b>Known Issues</b>


layers.acceleration.force-enabled - true

Causes certain images to render in colored hue on certain fringe browsers; may also cause various other issues on specific graphics hardware - i.e. glitching, crashing, etc.

media.webm.enabled - false

Causes certain YouTube videos to not play on (mostly) older operating systems lacking the required MP4 libraries; this is likely fixable by simply installing the required MP4 libraries.

privacy.trackingprotection.enabled - true

Causes certain functions on specific sites to rarely break.