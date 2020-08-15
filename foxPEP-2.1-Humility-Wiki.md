<b>Release 2.1 <i>Humility</i></b>

Quoted descriptions from wiki.mozilla.org or kb.mozillazine.org

-
<b>Engine One – Content Rendering</b>
-

<b>gl.msaa-level - 0</b>

This preference controls if the browser graphics libraries will utilize multi-sample anti-aliasing.

<b>gl.multithreaded - true</b>

This preference controls whether to use multiple threads for the browser graphics libraries.

<b>image.cache.timeweight - 0</b>

This preference controls how long the browser will keep images cached before discarding.

<b>image.mem.decode_bytes_at_a_time - 49152</b>

This preference controls how many bytes of a queried image to decode at one given time.

<b>image.mem.max_ms_before_yield - 0</b>

This preference controls how many milliseconds to wait for before drawing a decoded image.

<b>image.onload.decode.limit - 0</b>

This preference controls how fast images are rendered as soon as they come into view.

<b>layers.acceleration.enabled - true</b>

This preference controls the state of GPU acceleration. Dependent on below for full effect.

<b>layers.acceleration.force-enabled - true</b>

This preference controls the state of GPU acceleration. Dependent on above for full effect.

<b>layers.componentalpha.enabled - true</b>

This preference controls the state of component alpha, or subpixel anti-aliasing.

<b>nglayout.initialpaint.delay - 0</b>

"Mozilla applications render web pages incrementally - they display what's been received of a page before the entire page has been downloaded. Since the start of a web page normally doesn't have much useful information to display, Mozilla applications will wait a short interval before first rendering a page. This preference controls that interval."

-
<b>Engine Two – Scrolling Fluidity</b>
-

<b>general.smoothScroll - false</b>

This preference controls the state of smooth scrolling.

<b>gfx.canvas.azure.backends - cg,skia,cairo</b>

This preference determines the backend to use when rendering the page canvas.

<b>gfx.content.azure.backends - cg,skia,cairo</b>

This preference determines the backend to use when rendering page content.

<b>gfx.webrender.all - true</b>

This preference controls the state of WebRender.

<b>layers.offmainthreadcomposition.frame-rate - 60</b>

This preference determines the targeted Off Main Thread Composition frame rate.

<b>layout.frame_rate - 60</b>

This preference determines the targeted browser frame rate.

<b>layout.frame_rate.precise - true</b>

This preference determines how accurately the browser enforces a targeted frame rate.

<b>mousewheel.acceleration.start - 1</b>

This preference determines how many times the mouse wheel must complete a
singular turn before the page can scroll.

<b>mousewheel.min_line_scroll_amount - 20</b>

This preference determines the minimum amount of lines to be panned when the
mouse wheel completes one singular turn.

<b>toolkit.scrollbox.smoothScroll - false</b>

"When more tabs are present on the tab strip than can be displayed at once, the tab strip becomes scrollable to handle the overflow. Switching to another tab that is not currently in view will cause the tab strip to scroll so that the tab is visible. This preference determines whether to scroll the new tab into view smoothly, or to have it snap into view."

<b>toolkit.scrollbox.verticalScrollDistance - 5</b>

This preference determines the panning distance to scroll each time an arrow key is pressed.

<b>webgl.max-warnings-per-context - 0</b>

This preference determines the maximum amount of warnings WebGL will issue per context.

-
<B>Engine Three – Resource Efficiency</b>
-

<b>browser.cache.disk.enable - false</b>

This preference determines if the browser will use the system hard disk for caching.

<b>browser.cache.memory.max_entry_size - 640</b>

This preference controls the maximum size of an entry stored in memory.

<b>browser.cache.offline.enable - false</b>

This preference determines if the browser will cache data when offline to use in the future.

<b>browser.fullscreen.animate - false</b>

This preference determines if newer browsers will animate a transition into full screen view.

<b>browser.fullscreen.animateUp - 0</b>

This preference determines if older browsers will animate a transition into full screen view.

<b>browser.sessionhistory.max_entries - 9</b>

This preference determines how many previous pages the browser can keep cached.

<b>browser.sessionhistory.max_total_viewers - 0</b>

“This preference limits the maximum number of pages stored in memory.”

<b>browser.sessionstore.interval - 900000</b>

This preference determines how often (in ms) the browser backs up the current session.

<b>browser.tabs.animate - false</b>

This preference determines if the browser will animate opening or closing a tab.

<b>browser.urlbar.delay - 0</b>

This preference determines how fast the autocomplete feature will display under the address bar as soon as text is entered into it.

<b>media.webm.enabled - false</b>

This preference controls the browser’s ability to play VP8 and VP9 video streams.

<b>memory.free_dirty_pages - true</b>

This preference manages intelligent memory allocation.

-
<b>Engine Four – Browser Hardening</b>
-

<b>beacon.enabled - false</b>

This preference controls websites' ability to track the browser after it has left the site.

<b>browser.send_pings - false</b>

"The Web Applications 1.0 specification (also known as HTML5) defines a new attribute for <a> elements: ping. This attribute contains one or more URIs to “ping” (send a POST request to) when the user clicks the link. The attribute would be useful for letting websites track visitors’ clicks."

<b>datareporting.policy.dataSubmissionEnabled - false</b>

This preference controls the state of Firefox Health Report on versions 41 and up.

<b>device.sensors.enabled - false</b>

This preference controls websites' ability to read embedded device environmental sensors.

<b>dom.event.clipboardevents.enabled - false</b>

This preference controls websites' ability to record instances of using the system clipboard.

<b>experiments.enabled - false</b>

This preference determines if the browser can conduct experimental studies.

<b>geo.enabled - false</b>

This preference controls websites' ability to autonomously acquire the user’s location.

<b>media.navigator.enabled - false</b>

This preference controls websites' ability to interface with the device camera and microphone.

<b>media.peerconnection.enabled - false</b>

This preference controls the state of WebRTC.

<b>network.allow-experiments - false</b>

This preference determines if the browser can conduct experimental studies.

<b>network.cookie.cookieBehavior - 1</b>

"This preference controls how the browser allows cookies."

<b>network.http.referer.trimmingPolicy - 1</b>

"Controls how much referrer to send regardless of origin."

<b>network.http.referer.XOriginTrimmingPolicy - 1</b>

"Controls how much referrer to send across origins."

<b>network.http.speculative-parallel-limit - 0</b>

This preference controls the amount of speculative parallel connections that can be automatically made every time the cursor hovers over a link.

<b>network.IDN_show_punycode - true</b>

"IDN support allows users to enter domain names containing extended characters that aren’t supported in “standard” URLs. This makes it possible for international websites to register domain names using characters native to local languages. In order to expand the number of characters allowable in domain names to include all Unicode characters, a type of encoding called "Punycode" was developed. This encoding uses legal characters in domain names—dashes, letters, and numbers—to represent Unicode characters. When IDN support is enabled, Mozilla recognizes domain names encoded this way and converts them into Unicode strings. Thus, a domain name that looks like http://xn--tdali-d8a8w.lv/ is converted into a domain name that looks like http://tūdaliņ.lv. Mozilla’s initial response to phishing attacks using IDNs (after disabling IDNs entirely) was to display the punycode form of IDN URLs. This preference determines whether all IDNs displayed in the browser are displayed as punycode or as Unicode."

<b>network.predictor.enabled - false</b>

This preference controls the state of the browser predictor.

<b>privacy.firstparty.isolate - true</b>

This preference controls the isolation of cookies to first party domains.

<b>privacy.trackingprotection.enabled - true</b>

This preference controls the state of built-in tracking protection.

<b>privacy.trackingprotection.cryptomining.enabled - true</b>

This preference controls the state of built-in cryptominer blocking.

<b>privacy.trackingprotection.fingerprinting.enabled - true</b>

This preference controls the state of built-in fingerprinting blocking.

<b>social.remote-install.enabled - false</b>

This preference controls the state of remote installs.

<b>social.toast-notifications.enabled - false</b>

This preference controls the state of toast notifications.

-
<b>Engine Five – Bloat Trimming</b>
-

<b>network.dns.localDomains - (Refer To Engine Configuration)</b>

This preference effectively specifies which domains the browser should block by redirecting their addresses to the OS instead of the DNS server. It is in essence, a built-in hosts file.

-
<b>Known Issues</b>
-

<b>layers.acceleration.force-enabled - true</b>

Causes certain images to render in colored hue on certain fringe browsers; may also cause various other issues on specific graphics hardware - i.e. glitching, crashing, etc.

<b>media.webm.enabled - false</b>

Causes certain YouTube videos to not play on (mostly) older operating systems lacking the required MP4 libraries; this is likely fixable by simply installing the required MP4 libraries.

<b>privacy.trackingprotection.enabled - true</b>

Causes certain functions on specific sites to rarely break.