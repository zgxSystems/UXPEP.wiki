Quoted descriptions from wiki.mozilla.org or kb.mozillazine.org


<b>Engine One – Content Rendering</b>
-

<b>gl.msaa-level - 0</b>

<i>This preference controls if the browser graphics libraries will utilize multi-sample anti-aliasing.</i>

<b>gl.multithreaded - true</b>

<i>This preference controls whether to use multiple threads for the browser graphics libraries.</i>

<b>image.cache.timeweight - 0</b>

<i>This preference controls how long the browser will keep images cached before discarding.</i>

<b>image.mem.decode_bytes_at_a_time - 49152</b>

<i>This preference controls how many bytes of a queried image to decode at one given time.</i>

<b>image.mem.max_ms_before_yield - 0</b>

<i>This preference controls how many milliseconds to wait for before drawing a decoded image.</i>

<b>image.onload.decode.limit - 0</b>

<i>This preference controls how fast images are rendered as soon as they come into view.</i>

<b>layers.acceleration.enabled - true</b>

<i>This preference controls the state of GPU acceleration. Dependent on below for full effect.</i>

<b>layers.acceleration.force-enabled - true</b>

<i>This preference controls the state of GPU acceleration. Dependent on above for full effect.</i>

<b>layers.componentalpha.enabled - true</b>

<i>This preference controls the state of component alpha, or subpixel anti-aliasing.</i>

<b>nglayout.initialpaint.delay - 0</b>

<i>"Mozilla applications render web pages incrementally - they display what's been received of a page before the entire page has been downloaded. Since the start of a web page normally doesn't have much useful information to display, Mozilla applications will wait a short interval before first rendering a page. This preference controls that interval."</i>


<b>Engine Two – Scrolling Fluidity</b>
-

<b>general.smoothScroll - false</b>

<i>This preference controls the state of smooth scrolling.</i>

<b>gfx.canvas.azure.backends - cg,skia,cairo</b>

<i>This preference determines the backend to use when rendering the page canvas.</i>

<b>gfx.content.azure.backends - cg,skia,cairo</b>

<i>This preference determines the backend to use when rendering page content.</i>

<b>gfx.webrender.all - true</b>

<i>This preference controls the state of WebRender.</i>

<b>layers.offmainthreadcomposition.frame-rate - 60</b>

<i>This preference determines the targeted Off Main Thread Composition frame rate.</i>

<b>layout.frame_rate - 60</b>

<i>This preference determines the targeted browser frame rate.</i>

<b>layout.frame_rate.precise - true</b>

<i>This preference determines how accurately the browser enforces a targeted frame rate.</i>

<b>mousewheel.acceleration.start - 1</b>

<i>This preference determines how many times the mouse wheel must complete a singular turn before the page can scroll.</i>

<b>mousewheel.min_line_scroll_amount - 20</b>

<i>This preference determines the minimum amount of lines to be panned when the mouse wheel completes one singular turn.</i>

<b>toolkit.scrollbox.smoothScroll - false</b>

<i>"When more tabs are present on the tab strip than can be displayed at once, the tab strip becomes scrollable to handle the overflow. Switching to another tab that is not currently in view will cause the tab strip to scroll so that the tab is visible. This preference determines whether to scroll the new tab into view smoothly, or to have it snap into view."</i>

<b>toolkit.scrollbox.verticalScrollDistance - 5</b>

<i>This preference determines the panning distance to scroll each time an arrow key is pressed.</i>

<b>webgl.max-warnings-per-context - 0</b>

<i>This preference determines the maximum amount of warnings WebGL will issue per context.</i>


<B>Engine Three – Resource Efficiency</b>
-

<b>accessibility.force_disabled - 1</b>

<i>This preference determines the state of the browser’s built-in accessibility tools.</i>

<b>browser.cache.disk.enable - false</b>

<i>This preference determines if the browser will use the system hard disk for caching.</i>

<b>browser.cache.memory.max_entry_size - 640</b>

<i>This preference controls the maximum size of an entry stored in memory.</i>

<b>browser.cache.offline.enable - false</b>

<i>This preference determines if the browser will cache data when offline to use in the future.</i>

<b>browser.fullscreen.animate - false</b>

<i>This preference determines if newer browsers will animate a transition into full screen view.</i>

<b>browser.fullscreen.animateUp - 0</b>

<i>This preference determines if older browsers will animate a transition into full screen view.</i>

<b>browser.sessionhistory.max_entries - 9</b>

<i>This preference determines how many previous pages the browser can keep cached.</i>

<b>browser.sessionhistory.max_total_viewers - 0</b>

<i>“This preference limits the maximum number of pages stored in memory.”</i>

<b>browser.sessionstore.interval - 900000</b>

<i>This preference determines how often (in ms) the browser backs up the current session.</i>

<b>browser.tabs.animate - false</b>

<i>This preference determines if the browser will animate opening or closing a tab.</i>

<b>browser.urlbar.delay - 0</b>

<i>This preference determines how fast the autocomplete feature will display under the address bar as soon as text is entered into it.</i>

<b>media.webm.enabled - false</b>

<i>This preference controls the browser’s ability to play VP8 and VP9 video streams.</i>

<b>memory.free_dirty_pages - true</b>

<i>This preference manages intelligent memory allocation.</i>

<b>network.dns.disableIPv6 - true</b>

<i>This preference controls the state of IPv6 queries.</i>


<b>Engine Four – Browser Hardening</b>
-

<b>beacon.enabled - false</b>

<i>This preference controls websites' ability to track the browser after it has left the site.</i>

<b>browser.send_pings - false</b>

<i>"The Web Applications 1.0 specification (also known as HTML5) defines a new attribute for <a> elements: ping. This attribute contains one or more URIs to “ping” (send a POST request to) when the user clicks the link. The attribute would be useful for letting websites track visitors’ clicks."</i>

<b>datareporting.policy.dataSubmissionEnabled - false</b>

<i>This preference controls the state of Firefox Health Report on versions 41 and up.</i>

<b>device.sensors.enabled - false</b>

<i>This preference controls websites' ability to read embedded device environmental sensors.</i>

<b>dom.event.clipboardevents.enabled - false</b>

<i>This preference controls websites' ability to record instances of using the system clipboard.</i>

<b>experiments.enabled - false</b>

<i>This preference determines if the browser can conduct experimental studies.</i>

<b>geo.enabled - false</b>

<i>This preference controls websites' ability to autonomously acquire the user’s location.</i>

<b>media.navigator.enabled - false</b>

<i>This preference controls websites' ability to interface with the device camera and microphone.</i>

<b>media.peerconnection.enabled - false</b>

<i>This preference controls the state of WebRTC.</i>

<b>network.allow-experiments - false</b>

<i>This preference determines if the browser can conduct experimental studies.</i>

<b>network.cookie.cookieBehavior - 1</b>

<i>"This preference controls how the browser allows cookies."</i>

<b>network.http.referer.trimmingPolicy - 1</b>

<i>"Controls how much referrer to send regardless of origin."</i>

<b>network.http.referer.XOriginTrimmingPolicy - 1</b>

<i>"Controls how much referrer to send across origins."</i>

<b>network.http.speculative-parallel-limit - 0</b>

<i>This preference controls the amount of speculative parallel connections that can be automatically made every time the cursor hovers over a link.</i>

<b>network.IDN_show_punycode - true</b>

<i>"IDN support allows users to enter domain names containing extended characters that aren’t supported in “standard” URLs. This makes it possible for international websites to register domain names using characters native to local languages. In order to expand the number of characters allowable in domain names to include all Unicode characters, a type of encoding called "Punycode" was developed. This encoding uses legal characters in domain names—dashes, letters, and numbers—to represent Unicode characters. When IDN support is enabled, Mozilla recognizes domain names encoded this way and converts them into Unicode strings. Thus, a domain name that looks like http://xn--tdali-d8a8w.lv/ is converted into a domain name that looks like http://tūdaliņ.lv. Mozilla’s initial response to phishing attacks using IDNs (after disabling IDNs entirely) was to display the punycode form of IDN URLs. This preference determines whether all IDNs displayed in the browser are displayed as punycode or as Unicode."</i>

<b>network.predictor.enabled - false</b>

<i>This preference controls the state of the browser predictor.</i>

<b>privacy.firstparty.isolate - true</b>

<i>This preference controls the isolation of cookies to first party domains.</i>

<b>privacy.trackingprotection.enabled - true</b>

<i>This preference controls the state of built-in tracking protection.</i>

<b>privacy.trackingprotection.cryptomining.enabled - true</b>

<i>This preference controls the state of built-in cryptominer blocking.</i>

<b>privacy.trackingprotection.fingerprinting.enabled - true</b>

<i>This preference controls the state of built-in fingerprinting blocking.</i>

<b>social.remote-install.enabled - false</b>

<i>This preference controls the state of remote installs.</i>

<b>social.toast-notifications.enabled - false</b>

<i>This preference controls the state of toast notifications.</i>


<b>Engine Five – Bloat Trimming</b>
-

<b>network.dns.localDomains - (Refer To Engine Configuration)</b>

<i>This preference effectively specifies which domains the browser should block by redirecting their addresses to the OS instead of the DNS server. It is in essence, a built-in hosts file.</i>


<b>Known Issues</b>
-

<b>layers.acceleration.force-enabled - true</b>

<i>Causes certain images to render in colored hue on certain fringe browsers; may also cause various other issues on specific graphics hardware - i.e. glitching, crashing, etc.</i>

<b>media.webm.enabled - false</b>

<i>Causes certain YouTube videos to not play on (mostly) older operating systems lacking the required MP4 libraries; this is likely fixable by simply installing the required MP4 libraries.</i>

<b>privacy.trackingprotection.enabled - true</b>

<i>Causes certain functions on specific sites to rarely break.</i>