# Christmas Fancy Dress Hurling Registration

A responsive event page as a presentation layer above a google form.

Submissions post to Google Forms in a hidden frame so the page can show its own
confirmation without navigating away. The message appears when the response
frame loads; Google does not expose its detailed confirmation contents to this
site, so the page cannot verify the result text.

The on-page confirmation also links to payment pages for
the entry fee. The HTTPS links open in the current tab so mobile
devices can hand off to the apps when supported, with the web pages as fallback.

The form field names in `index.html` map to the Google Form's current entry IDs.
If the questions are changed or recreated in Google Forms, update those IDs and
verify the submission mapping again.

## Run locally

Open `index.html` in a browser.

## Publish with GitHub Pages

In the repository's GitHub settings, enable GitHub Pages and deploy from the
branch containing `index.html` (repository root).
