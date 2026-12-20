# mornix-privacy

Public pages for the iOS app **简醒 Mornix** — the privacy policy, and later the support page.
Served by GitHub Pages. Linked from the app's Settings screen and from App Store Connect.

## Rule before enabling Pages

`index.html` carries `{{...}}` placeholders (effective date, developer name, contact email — in
both the Chinese and the English half). **Pages stays off until all of them are replaced**:
Apple's reviewers open this URL, and a page that says "to be filled in" is a rejection.

Check with:

    grep -c '{{' index.html     # must print 0

The source of the text is the draft `Mornix-隐私政策-草稿.md` in the Mornix workspace. If the
policy changes, edit the draft first, regenerate, then commit here.
