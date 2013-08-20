#Google Analytics Support

Snow has support for Google Analytics. You simply need to get your unique tracking code from Google and then in your layout view call this helper just before the `</body>` tag:

`@RenderGoogleAnalytics("UT-1234")`

This will then render the relevant JavaScript in your page so that Google can track your visitors