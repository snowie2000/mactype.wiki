## About Google Chrome and MacType
Note: MacType will work with Chrome in DirectWrite mode without using the below. However DirectWrite font rendering isn't as configurable as MacType GDI, which replaces GDI with the FreeType rendering engine from Linux. To use GDI rendering with Chrome (or a Chrome alternative), read on...

Unfortunately there is no known way to disable [[DirectWrite]] since Google Chrome version 51, or many other apps that use the Chromium engine (e.g. Electron apps like Slack, Spotify, Atom, etc.). Fortunately [CentBrowser](https://www.centbrowser.com/), a fork of Chrome, has kept GDI font rendering, so works perfectly with MacType. GDI support – and hence MacType – can still be enabled in Chromium, but many developers seem to be choosing to disable it.

For more information on what we think about this topic, read our article on [[DirectWrite vs GDI]].

## Let The Chrome team know you want them to support MacType
If you'd like to see the official Google Chrome support MacType, please let the Chrome team know at Google. To do this:
1. Upvote [this topic](https://productforums.google.com/forum/?visit_id=636757065806481766-886161001&rd=1#!topic/chrome/LldDTr-gvXI;context-place=topicsearchin/chrome/category$3Agive-feature-feedback-and-suggestions$20mactype) on the Google Forum, and
2. Follow [these instructions](https://support.google.com/chrome/answer/95315?hl=en&vid=0-27618813853-1540109803590) to give feedback through Google Chrome

According to Google, these seem to be the official ways to give product feedback. It looks noisy in there though, so please take time to give *your* feedback to help get the message through.

## Workaround: CentBrowser
CentBrowser is a fork of Chrome. You can use CentBrowser exactly as you would Chrome, including extensions, and Chrome sign-in.

To try it:
1. Download and install CentBrowser from https://www.centbrowser.com/
2. In CentBrowser navigate to **chrome://flags/**
3. Search for **DirectWrite**
4. Set it to **disabled**
![image](https://user-images.githubusercontent.com/3295286/46008845-0badd280-c0fd-11e8-9eee-42c7237d9ab8.png)
5. Click **Restart Now** for changes to take effect. Fonts should now be rendered with MacType