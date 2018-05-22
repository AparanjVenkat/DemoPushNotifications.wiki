**Web Push Notifications are actually based on two separate browser standards:**
* Push API - this is an API that allows messages to be pushed from a server to a browser (even when the site isn't focused or the browser is closed)

* Notifications API: displays native system notifications to the user.

The Push API is what allows the message to be pushed from a server to the browser, and the Notifications API is what allows the message to be displayed, once it gets to the browser.

But notice that we can't push notifications from our server directly to the user's browser. Instead, only certain servers that browser development companies (like Google, Mozilla, etc.) specifically choose will be able to push notifications to a given browser.

These servers are known as a Browser Push Service. Note that for example, the Push Service used by Chrome is different than the one used by Firefox, and each Push Service is under control of the corresponding browser company.