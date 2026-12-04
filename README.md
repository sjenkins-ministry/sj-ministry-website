# Sara M. Jenkins Ministry Website

Current static website source exported from the existing ChatGPT Site on October 1, 2026.

## Files
- index.html: complete current content, responsive CSS, and scripts.
- assets/: all ten Site photo assets, web-optimized as WebP for GitHub hosting.

## Preview
Open index.html in a browser, or run `python3 -m http.server 8000` from this folder.

## GitHub replacement
Replace the temporary index.html and styles.css with the contents of this archive on the main branch of sjenkins-ministry/sj-ministry-website. Remove the old styles.css; styling is embedded in index.html.

## Hosting
This is a buildless static site. Publish this folder as the website root. Google Fonts are loaded remotely. Existing contact behavior is preserved. This export does not change the existing ChatGPT Site, DNS, or domain configuration.

Source commit: 51164255176ebd93d418a5676a04891aa5aa2ae6
## Guidance & Mentoring form (`mentoring/`)
- Emails each request to Sara through FormSubmit. It moves to `mentoring/thank-you/` only after FormSubmit confirms the email was accepted (waiting up to 20 seconds); otherwise the visitor stays on the form with their answers and a short "Could not send. Please try again." message. The speaker form (`speak/`) works the same way.
- Also logs to the "Guidance & Mentoring" tab of the "Sara Jenkins – Speaker Inquiries" Google Sheet, through the same Apps Script web app as the speaker form. The hidden `form=mentoring` field routes the row to that tab; speaker inquiries still go to the first tab.
