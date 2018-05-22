#manifest.json

We need to add a manifest.json file to our app and register it with the Angular CLI. Push Notifications use the service worker browser extension, which must be registered in this manifest.

Add the following to a new file named manifest.json to the /src directory.

NOTE: Keep in mind the gcm_sender_id is the same for ALL apps in the world, so do not change it.

** "gcm_sender_id": "103953800507"**