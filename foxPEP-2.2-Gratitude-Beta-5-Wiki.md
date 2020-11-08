<b>Engine One – Content Rendering</b>
-

<b>gfx.color_management.mode - 0</b>

<i>This preference controls if the browser will use the built-in color management tool for content.</i>

<b>gfx.xrender.enabled - true</b>

<i>This preference controls if the browser will use the X server for page rendering (if applicable).</i>

<b>gl.msaa-level - 0</b>

<i>This preference controls if the browser graphics libraries will utilize multi-sample anti-aliasing.</i>

<b>gl.multithreaded - true</b>

<i>This preference controls whether to use multiple threads for the browser graphics libraries.</i>

<b>image.cache.timeweight - 0</b>

<i>This preference controls how long the browser will keep images cached before discarding.</i>

<b>image.mem.decode_bytes_at_a_time - 65536</b>

<i>This preference controls how many bytes of a queried image to decode at a given time.</i>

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

<b>layout.css.osx-font-smoothing.enabled - false</b>

<i>This preference determines the state of font smoothing on macOS.</i>

<b>network.dns.disablePrefetchFromHTTPS - false</b>

<i>This preference determines if the browser will prefetch content from HTTPS servers.</i>

<b>nglayout.initialpaint.delay - 0</b>

<i>This preference controls how long the browser will wait to repaint the page while loading.</i>


<b>Engine Two – Scrolling Fluidity</b>
-

<b>general.smoothScroll - false</b>

<i>This preference controls the state of smooth scrolling.</i>

<b>gfx.canvas.azure.backends - direct2d1.1,skia,cg,cairo</b>

<i>This preference determines the backend to use when rendering the page canvas. Windows systems will default to Direct2D, with Skia as a fallback. macOS systems will default to Skia, with Core Graphics as a fallback. UNIX systems will default to Skia, with Cairo as a fallback.</i>

<b>gfx.content.azure.backends - direct2d1.1,skia,cg,cairo</b>

<i>This preference determines the backend to use when rendering the page canvas. Windows systems will default to Direct2D, with Skia as a fallback. macOS systems will default to Skia, with Core Graphics as a fallback. UNIX systems will default to Skia, with Cairo as a fallback.</i>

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

<i>This preference determines the state of smooth scrolling for whenever panning between tabs.</i>

<b>toolkit.scrollbox.verticalScrollDistance - 5</b>

<i>This preference determines the panning distance to scroll each time an arrow key is pressed.</i>

<b>webgl.max-warnings-per-context - 0</b>

<i>This preference determines the maximum amount of warnings WebGL will issue per context.</i>


<B>Engine Three – Resource Efficiency</b>
-

<b>accessibility.force_disabled - 1</b>

<i>This preference determines the state of the browser’s built-in accessibility tools.</i>

<b>app.update.enabled - false</b>

<i>This preference determines if the browser will notify the user if new versions are available.</i>

<b>browser.cache.disk.enable - false</b>

<i>This preference determines if the browser will use the system hard disk for caching.</i>

<b>browser.cache.offline.enable - false</b>

<i>This preference determines if the browser will cache data when offline to use in the future.</i>

<b>browser.sessionhistory.max_entries - 9</b>

<i>This preference determines how many previous pages the browser can keep cached.</i>

<b>browser.sessionhistory.max_total_viewers - 0</b>

<i>This preference determines how many pages the browser will store in memory for later use.</i>

<b>browser.sessionstore.interval - 300000</b>

<i>This preference determines how often (in ms) the browser backs up the current session.</i>

<b>browser.urlbar.delay - 0</b>

<i>This preference determines how quickly website suggestions will display under the address bar as soon as text is entered.</i>

<b>dom.ipc.processHangMonitor - false</b>

<i>This preference determines the state of onboard process hang monitoring.</i>

<b>dom.ipc.processPriorityManager.enabled - true</b>

<i>This preference determines the state of onboard process priority management.</i>

<b>dom.ipc.reportProcessHangs - false</b>

<i>This preference determines if the process hang monitor will report detected hangs.</i>

<b>extensions.blocklist.enabled - false</b>

<i>This preference determines if the browser will consult its built-in extension blocklist before installing an extension.</i>

<b>media.webm.enabled - false</b>

<i>This preference controls the browser’s ability to play VP8 and VP9 video streams.</i>

<b>memory.free_dirty_pages - true</b>

<i>This preference manages intelligent memory allocation.</i>

<b>network.dns.disableIPv6 - true</b>

<i>This preference controls the state of IPv6 queries.</i>

<b>services.sync.enabled - false</b>

<i>This preference controls the state of Firefox Sync.</i>

<b>ui.prefersReducedMotion - 1</b>

<i>This preference determines if the browser will reduce UI motion on Firefox 63 and later.</i>


<b>Engine Four – Browser Hardening</b>
-

<b>app.normandy.enabled - false</b>

<i>This preference determines the state of remote browser management.</i>

<b>app.shield.optoutstudies.enabled - false</b>

<i>This preference determines the state of autonomous browser studies.</i>

<b>browser.safebrowsing.downloads.enabled - false</b>

<i>This preference determines if the browser will refer to the Google Safe Browsing database before downloading a file.</i>

<b>browser.safebrowsing.malware.enabled - false</b>

<i>This preference determines if the browser will refer to the Google Safe Browsing database before connecting to a server.</i>

<b>browser.safebrowsing.phishing.enabled - false</b>

<i>This preference determines if the browser will refer to the Google Safe Browsing database before visiting a website.</i>

<b>browser.send_pings - false</b>

<i>This preference controls websites’ ability to track all clicks made.</i>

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

<i>This preference controls how the browser manages cookies.</i>

<b>network.http.referer.trimmingPolicy - 1</b>

<i>This preference controls the amount of referrer to send regardless of origin.</i>

<b>network.http.referer.XOriginTrimmingPolicy - 1</b>

<i>This preference controls the amount of referrer to send between origins.</i>

<b>network.http.speculative-parallel-limit - 0</b>

<i>This preference controls the amount of speculative parallel connections that can be automatically made every time the cursor hovers over a link.</i>

<b>network.IDN_show_punycode - true</b>

<i>This preference controls if IDNs are displayed as punycode instead of Unicode.</i>

<b>network.predictor.enabled - false</b>

<i>This preference controls the state of link prediction functionality..</i>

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

<i>This preference effectively specifies which domains the browser should block by redirecting their addresses to the OS instead of the DNS server. It is, in essence, a built-in hosts file configured to block all ad, tracking, and fingerprinting domains within the top 100 most visited websites on the Internet (as of Summer 2020).</i>


<b>Known Issues</b>
-

<b>layers.acceleration.force-enabled - true</b>

<i>Causes certain images to render in colored hue on certain fringe browsers; may also cause various other issues on specific graphics hardware - i.e. glitching, crashing, etc.</i>

<b>media.webm.enabled - false</b>

<i>Causes certain YouTube videos to not play on (mostly) older operating systems lacking the required MP4 libraries; this is usually fixable by simply installing the required MP4 libraries.</i>

<b>privacy.trackingprotection.enabled - true</b>

<i>Causes certain functions on specific sites in specific environments to rarely break.</i>