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

- SDK/API Errors
  - Often using the OpenGraph API via a http request delivers better error messages than using the SDK functions.