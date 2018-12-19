- The FBSDK tries to use the FB app on Android (if it's installed) to login, this needs "release key hashes" of the app to be added to the developer.facebook.com page. The FB app shows the missing hash when called from our app, so we can type it into the FB page.
- a 512x512 - 1024x1024 app icon, it needs to have transparent background.
- Facebook login buttons MUST be styled in Facebook CI. (Facebook Login, Share on Facebook etc.)
- Needs simulator build to review iOS apps that aren't already in the App-Store
- The Advertisment ID has to be added to the Facebook App inside _Facebook for Developers_ 
  - Settings -> Advanced -> Authorized Advertisment IDs

- `publish_actions`
  - App MUST NOT post without a users consent
  - App MUST NOT generate text for the shared content
  - Share a link to a website and use "Open Graph Tags" there to create app-specific content
  - Needs screencast video of the functionality
    - Include in-app footage of the functionality
    - Include footage of the facebook timeline that shows the shared content

- Friends
  - For tagging in posts the `taggable_friends` permission is needed
    - The Taggable Friends API needs to be aprroved by Facebook
    - Needs screencast video of the functionality
    - Only friends that also have the app installed and allow tagging are listed

- SDK/API Errors
  - Using the OpenGraph API via a http request can deliver better error messages than using the SDK functions.