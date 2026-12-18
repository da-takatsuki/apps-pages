---
layout: default
title: Linkpoche Privacy Policy
---

# Linkpoche Privacy Policy

**Available now: 1.3.0.** It saves items on iPhone without in-app sync. **Version 1.4.0 is in preparation.** It will be the first public version with optional iCloud Sync. The sync instructions below apply to 1.4.0.

Last updated: 2026-12-18

Linkpoche saves links on your device, and it does not collect any data about you: not for analytics, not for advertising, not in anonymized or aggregated form. It does connect to the internet, though. To show a title and a picture for each link, your iPhone fetches them directly from the sites you saved. This page explains exactly what that involves, item by item, because a sentence saying we care about your privacy doesn't tell you anything.

Linkpoche is published by Daiki Takatsuki. Contact: the feedback form at https://forms.gle/GqJSQ4cF1YpSt5vx5

## The short version

- Linkpoche 1.3.0 stores your library on your iPhone. Version 1.4.0 also supports iPad and offers optional iCloud Sync. It uses your Apple Account. There is no Linkpoche account or developer-operated sync server.
- To build a preview, your iPhone contacts the site behind each link you save, plus a few services listed below. Links you bring in from other apps are fetched the same way, without reading the article text. Those sites receive the request, including your IP address, as they would if you opened the link yourself. Nothing passes through us.
- The AI features use only Apple's on-device model. They do not use Private Cloud Compute.
- Screenshots you add are read on your iPhone and are not uploaded.
- Locked and hidden pouches use Face ID, Touch ID or your passcode through iOS. Linkpoche never receives your face data, fingerprint or passcode.
- Linkpoche Plus is sold by Apple. Linkpoche only learns whether you own it.
- Once a day at most, Linkpoche asks Apple's App Store whether a newer version is out. It sends only the app's ID and your App Store country.
- Linkpoche contains no analytics SDK, no crash-reporting SDK and no advertising, and it does no tracking.
- The app sends us nothing about you. There are two exceptions: a message you choose to send through the feedback form, and the reports Apple itself gives developers. See "If you contact us" and "What Apple tells us".

## Optional iCloud Sync in 1.4.0

On iOS or iPadOS 17 or later, you can turn on iCloud Sync in Settings on each device. Apple stores the following in your private iCloud database (CloudKit). We cannot read that database. Version 1.3.0 has no in-app sync.

- Regular links, including their full addresses and query strings, custom titles, notes, dates, placement, read and favorite status, and regular pouch names, hierarchy, order, colors and icon choices. Existing items, edits and deletions are included. The app uses record identifiers, device-generated identifiers and revision numbers to match changes.
- If you separately enable screenshot notes, the note and a matching identifier derived from the screenshot are stored even if the other device has no matching image yet. Images, text recognized in screenshots, camera photo notes and AI summaries are excluded from this sync.
- With Plus, locked and hidden pouches each have a separate switch, off by default. After you opt in and authenticate on a device, Linkpoche verifies Plus and the iCloud account before syncing that type of pouch and its links, including the fields described above, in its own private CloudKit zone. Hidden screenshot notes also require the screenshot notes switch. Locked screenshot notes are excluded.
- Permission is tied to this device, the iCloud account and the verified purchase. The app matches a local permission record to a device-only Keychain entry. Restoring a purchase or copying the library to another device does not grant permission. If verification is unavailable, protected sync pauses. Revocation, confirmed loss of Plus or a detected account change ends permission. Existing copies and local history may remain.
- After permission, even after relaunch and while a pouch is closed, the device can contact linked sites and preview services as described below. Opening locked contents or revealing hidden pouches still requires authentication. Locked pouch names can appear in the list.
- **For former internal testers only.** Old test versions stored hidden records alongside regular records. The updated app filters those records after CloudKit delivers zone changes and isolates old local sync entries. Old sync logs alone do not create items in your library. With fresh permission, the app reads earlier hidden records to check for changes and deletions. Verified items in your library can sync to a separate zone along with their earlier revision information. Items that cannot be verified stay on your device. Reinstalling and authorizing an older internal build could send hidden items to regular storage again.
- Protecting an already synced item requests withdrawal of its previous regular copy when sync runs. A record identifier and change information remain. Another device may still show the original until it syncs. A pouch lock adds no encryption to iCloud.
- If you previously used a test version with broader sync, existing copies may remain in iCloud or on devices. Older test versions can retain hidden records received from the same iCloud account. Even a device syncing only regular items in an older test version may have kept hidden URLs, titles and notes in its sync records. Updating, protecting a pouch or stopping and restarting sync does not guarantee removal of earlier copies. Update all devices before using sync.

Your device checks the iCloud account and uses Apple notifications to learn about changes. A receiving device can contact the linked sites and preview services listed below, including over cellular. The share extension can request a preview before you choose a pouch. Requests already sent cannot be recalled.

Turning sync off stops further syncing on that device. It does not erase saved copies. Deleting the app does not clear iCloud. After changing Apple Accounts, check your local library before confirming sync again. Regular items left on the device may be sent to the new account. Protected items that cannot be matched stay on the device. Importing a ZIP made before deletion can add hidden pouches and screenshot notes as new items. Once you allow both types, links and notes may reach other authorized devices. This is a manual restore.

## What the app stores on your device

The app stores the following on your device. References to iPhone also apply to iPad in 1.4.0 where supported.

- The links you save, exactly as they arrived.
- What the app fetched for each link: a title, a description (for an X post, the post text), the site name, the author, the publication date, an estimated reading time, one preview picture and the site's icon.
- What you create yourself: pouches (folders), names you give links, notes and pouch icons, including any photo you choose as an icon.
- Summaries written by the on-device AI.
- Screenshots you add: Linkpoche's own copy of the image, the text read from it, and what was found in it (web addresses, @ account names, places and phone numbers). It also keeps a short fingerprint of the original image, so the same screenshot isn't saved twice.
- Which pouches are locked or hidden.
- On iOS 17 or later, an index for searching by meaning (see "Searching by meaning").
- App settings, plus what For you needs to work: which links it showed today, the picks it has planned for the coming days, and the topics it read from your recent links and how close each link is to them, if "Picks from your habits" is on.
- Which links your last bring-in added, so you can take them back (Settings > Move in > Undo the last bring-in).
- The day Linkpoche last checked for a new version, and the version numbers it found and last showed you.

The text of an article is read to estimate the reading time and to write a summary. It is kept in memory only and is not saved with the link.

When you save from the share sheet, the start of the page (up to 256 KB) and its preview picture may be saved temporarily in storage that the app shares with its share extension. The app uses them the next time it opens and deletes them after use. Anything left over is deleted after 24 hours. When you share screenshots, the images are copied into that same shared storage. They stay there until Linkpoche next opens and saves its own copy, and are then deleted.

If you back up your iPhone with iCloud Backup or to a computer, iOS includes this app's data in the backup, as it does for most apps. That backup is between you and Apple, and we cannot see it.

## When the app connects to the internet, and to whom

### When

- After you save a link, whether from the share sheet, by pasting, or with the Shortcuts action.
- Right after you share a link, the share extension starts fetching the page and its preview picture. It may also ask iOS's background download service to fetch them, so the preview is ready when you open the app.
- If a fetch fails right after saving, the app tries once more a few seconds later.
- When a screenshot you add contains a web address, your iPhone fetches that page, as it does for any link you save.
- When you tap Fetch again.
- While the app is open, it goes back over links you have already saved, one at a time, to read the article text for reading time and summaries. When it writes a longer summary for a link whose text is no longer in memory, it reads that page again.
- After you bring in links from other apps (Settings > Move in). While Linkpoche is open, on Wi-Fi and not in Low Power Mode, your iPhone fetches the brought-in links one at a time, waiting at least 3 seconds between requests to the same site, and longer if the site asks it to slow down. These requests read only the beginning of each page, up to the end of its header (at most 64 KB), and the site's icon once per site. They don't read the article text or fetch the preview picture, and they stop when you leave the app.
- When Linkpoche shows a brought-in link (in a pouch, in its details, in For you, or among today's links in the widget while Linkpoche is open), your iPhone fetches it right away on any connection, the same way as a link you save, including its preview picture, but without reading the article text. Brought-in links to X, Instagram, Threads, TikTok and Facebook are fetched only this way, up to 50 a day for each of these sites.
- When you open Linkpoche, at most once a day, to check whether a newer version is on the App Store (see item 6 under "To whom").
- Never automatically: links to devices on your own network (such as a router's page, an IP address, a name ending in .local, or a name that leads to an address on your own network), whether you save them one at a time or bring them in; and brought-in links whose address looks like it does something when opened (such as unsubscribe, confirm or sign-in links) or marks the recipient of an email. These links are saved as plain addresses. Tapping Fetch again still fetches them.

Saving or syncing a link can start the fetch, except for the links described at the end of this list, which are never fetched automatically. There is no setting to save a link without fetching its preview.

### To whom

1. **The site of the link you saved, and any site it redirects to.** Your iPhone requests the page through Apple's LinkPresentation framework, the same system feature Safari and Messages use for link previews. The app also reads the page's HTML itself: the first 64 KB, or up to 1.5 MB for pages that may be articles. For links you bring in, the requests made while the app is open on Wi-Fi come from Linkpoche itself, not through LinkPresentation, and read only the beginning of the page (see "When").
2. **Wherever that page points for its preview picture and its icon.** These are often on a different company's server, such as a content delivery network. If the page does not name an icon, the app asks the site for `/favicon.ico`.
3. **Four services, for their own links.** For a YouTube video link, the app asks YouTube's official embed service (`www.youtube.com/oembed`) for the video title and channel. For an X post link, it asks X's official embed service (`publish.x.com/oembed`) for the post text, author and date. For an Instagram post, it reads the post's public embed page (`www.instagram.com/p/<code>/embed/captioned/`), and for a Threads post, the post's public embed page (`www.threads.com/@<user>/post/<code>/embed`), for the caption, account name and picture. None of these needs a sign-in or a key.

   The request to X includes X's do-not-track option (`dnt=true`). That option only asks X not to use the request for personalized suggestions and ads. The request itself, including your IP address and the link, still reaches X.
4. **For an X post that contains a link:** X's link shortener (`t.co`), to learn where the link leads, and then that destination site, as in 1 and 2.
5. **Apple, for language files (iOS 17 or later).** Searching by meaning uses language files that iOS downloads from Apple the first time they are needed. iOS makes that download, not Linkpoche, and none of your links, screenshots or searches are sent with it. Apple's privacy policy covers it.
6. **Apple, for the latest version number.** When you open Linkpoche, at most once a day, the app asks Apple's public App Store lookup service (`itunes.apple.com/lookup`) for the version number of Linkpoche on the App Store. The request contains only the app's ID, which is the same for everyone, and the two-letter country of your App Store account. None of your links, screenshots, searches or settings are sent, and nothing that identifies you or your iPhone. As with any request, Apple sees your IP address. If a newer version is out, Linkpoche shows a short notice and remembers which version it showed, on your iPhone only. Apple's privacy policy covers the request.

### What they receive

- The full address of the link, including any parameters in it. The embed services in item 3 receive the link as part of their own address.
- Your IP address, as with any internet connection.
- Standard request headers. The User-Agent describes the software making the request, and some requests name Linkpoche in it. Requests for pages also send Accept-Language, which lists the languages set on your iPhone so the site can answer in your language.

Linked sites do not receive an account, an identifier, your notes, your other links or anything else you saved, because the app does not send them. What a site does with a request it receives is up to that site and its own privacy policy. It is the same kind of request a browser makes when you open the link.

"No tracking" on this page means that we, the developer, do not track you. We cannot control what a site, X, Google (YouTube) or Meta (Instagram and Threads) keeps in its own server logs.

When you open a link, the app hands it to your browser or to the app that handles it. From there, that app makes the connection. If the link can't be handed over, a web link opens instead in a Safari view inside Linkpoche, provided by Apple (SFSafariViewController), and that view loads the page. By Apple's design, Linkpoche can't see what you do in that view, or its AutoFill data, browsing history or website data. Its website data, such as sign-ins, is kept separate from Safari.

## On-device AI

On iPhones where Apple Intelligence is available and turned on (iOS 26 or later), Linkpoche uses it to write short summaries, write longer summaries in the AI tab, suggest a pouch for a new link, pick links based on your recent interests, write a short title for a screenshot, suggest up to three related words when you search, and, when you bring in a file, tell which of its columns hold titles, folders, tags, dates or read status.

- It uses only the on-device model in Apple's Foundation Models framework. It does not use Private Cloud Compute, so the AI features never send your links anywhere.
- What the model reads: a link's title, description and the start of its article text; the text read from a screenshot; the words you type in search; your pouch names and the titles of a few links in each; the titles, site names and summaries of links you saved recently; and, for a file you bring in, up to 40 column names and up to three short samples from each column (60 characters at most), with simple counts such as how many values look like web links or dates. Before the model sees them, email addresses, phone numbers, long numbers and long random strings are masked, samples containing password-like words are left out, and column names containing such words are masked. Columns that look sensitive, and entries written next to a password, are not shown to the model at all. The model only names a column for each role. It never returns the values, and Linkpoche copies the values from the file itself.
- Measuring how close a link is to your interests uses Apple's NaturalLanguage framework, which also runs on your iPhone.
- The On-device AI section in Settings has three switches: Write summaries, Light up where it goes and Picks from your habits. All three are on by default. Turning off Write summaries stops new summaries and hides the ones already written. Turning off Picks from your habits deletes the topics and closeness scores from your iPhone.
- Turning off Write summaries also stops the on-device AI from writing titles for new screenshots. Related search words aren't covered by these three switches. They appear only while Apple Intelligence is available and turned on. Reading the columns of a file you bring in isn't covered by these three switches either. It runs only while Apple Intelligence is available and turned on, and bringing in links works without it.

## Screenshots

You can add screenshots by sharing them to Linkpoche (up to 10 at a time) or with Add screenshots, which opens iOS's photo picker. Linkpoche receives only the images you choose. It doesn't ask for access to your photo library.

Everything below happens on your iPhone:

- Linkpoche makes its own copy of the image, resized to 1,200 pixels on the long side and saved without the details stored in the image file, such as location and the time it was taken.
- It reads the text (Japanese and English), QR codes, web addresses, phone numbers and addresses with Apple's Vision and data detection, which run on your iPhone.
- On iPhones with Apple Intelligence, the on-device model may write a title from the text it read (see "On-device AI").

Screenshots are never uploaded. The copy, its text and what was found in it are stored with your other items, appear in search and are included in Export. If a web address is found, your iPhone fetches that page as it does for any link you save. Live Text in the full-screen view is iOS's own feature and runs on your iPhone.

The original stays in Photos, where it can show up in Photos search and widgets. Deleting a screenshot in Linkpoche doesn't delete it from Photos.

## Searching by meaning

On iOS 17 or later, search can also find links close in meaning, not only exact words. Linkpoche builds an index for this on your iPhone with Apple's NaturalLanguage framework. The index is kept in the app's cache folder, which iOS doesn't include in backups, and it isn't included in Export.

The first time, iOS downloads the language files it needs from Apple (see item 5 under "To whom"). Until they are ready, search finds exact words only.

## Locked and hidden pouches, Face ID and Touch ID

When you lock a pouch, open a locked pouch or a link in one, remove a lock, show hidden pouches, stop hiding a pouch, or delete or export locked and hidden pouches, Linkpoche asks iOS to confirm it's the device owner with Face ID, Touch ID or your passcode (Apple's LocalAuthentication).

- iOS does the check and tells Linkpoche only whether it succeeded. Linkpoche never receives your face data, fingerprint or passcode, and nothing about the check leaves your iPhone.
- Which pouches are locked or hidden is stored with your pouches on your iPhone.
- A lock is a check Linkpoche makes before it shows a pouch. The links inside are stored the same way as in any other pouch, and they are included in your iPhone backup and in Export. Anyone who can unlock your iPhone can open a locked pouch. The support page lists what locks and hiding don't do.

## Linkpoche Plus (in-app purchase)

Linkpoche Plus is an optional one-time purchase. Apple sells it and handles the payment with your Apple Account. Linkpoche asks the App Store on your iPhone whether you own Plus. It does not receive your payment details, name or email address. The sales reports Apple gives us are described under "What Apple tells us".

## Home Screen widget and Spotlight

- **Widget.** For the Today's rediscoveries widget, the app writes a copy of the upcoming picks into storage that the app shares with the widget. For each link, the copy holds the title, the site's host name, the pouch name, the date you saved it and a small picture. It does not include the link's address, your notes, the description or the AI summary. For a screenshot, the small picture is a reduced copy of the screenshot. Anyone who can see your Home Screen can see what the widget shows.
- **Spotlight.** Linkpoche adds your saved links to iOS's on-device search, excluding locked or hidden links and those in Recently Deleted. Each entry holds the title (or host name), pouch name, site name or host name, author, the short AI summary if one exists, and a small picture. It does not include the link's address or your notes. Apple says this index stays on your device, is not shared with Apple and is not synced to your other devices. When you delete a link, its entry is removed.

## Clipboard

To offer a paste shortcut, the app asks iOS only whether the clipboard appears to hold a web link. iOS answers this without showing the app what the clipboard contains. The app reads the clipboard only when you tap to paste, and iOS asks your permission at that moment. The Shortcuts action receives the link from your shortcut; the app itself does not touch the clipboard.

When you tap Paste copied links under Move in, Linkpoche reads the copied text. iOS may ask you to allow pasting first. Only the web links found in it are kept, and the rest of the text is not stored.

## Export and import

- Export puts your links, everything saved with them (including notes and summaries), your screenshots, your pouches and their pictures into a zip file and opens the share sheet. Locked and hidden pouches are included, and the zip file itself isn't locked. You choose where it goes. A copy stays in the app's temporary folder until your next export replaces it or iOS clears temporary files.
- Import reads a zip file you choose. The app deletes its own copy of the file after reading it.
- Bring in (Settings > Move in) reads files you choose, or text you copied, on your iPhone. Nothing from them is uploaded. Linkpoche keeps only the web links it finds, with the title, the date saved and whether it was read when the file has them, and deletes its own copy of the files after reading them. Files that look like passwords, browsing history, email, chats, contacts or follower lists are left out as a whole. To tell, Linkpoche looks, on your iPhone, at names such as column names, field names and labels, and at the shape of the values, such as card numbers, email headers, chat logs and one-time-password setup links (otpauth://). It looks only to decide on the spot what to leave out. For this, it does not keep, send or record the values, and does not give them to the on-device AI. Links with a sign-in name or password inside are not saved.

## Deleting

- A deleted link moves to Recently Deleted with its pictures. Recently Deleted holds up to 50 links. When a 51st arrives, the oldest is deleted permanently. "Delete all permanently" empties it straight away.
- Settings has "Delete all saved images", which removes every stored link picture and icon but keeps the links. Screenshots you added are not removed, because the screenshot is the item itself. Delete a screenshot like any link.
- Deleting the app removes its data from your iPhone. Backups you already made keep what they contain until they are replaced.

## No third parties in the app

Linkpoche contains no analytics, attribution, advertising, crash-reporting or A/B-testing SDK. It shows no ads, and no data is used for tracking as Apple defines it.

It is built with open-source Flutter packages, which is normal for an iOS app. They make the preview requests described above, parse web pages, store data on the device, open links and read the app version. None of them is an analytics or advertising component.

## If you contact us

The feedback form is the only way we receive anything from you, and we receive only what is in it.

- The form asks for three things and nothing else: a type of feedback, your message, and the app and iOS versions. It does not ask for your name or email address. If you open the form from inside the app, the version numbers are already filled in, and you can see them before you send.
- It is a Google Form, hosted by Google. What you submit is sent to Google's servers and stored in our Google account, where we read it. What Google does as the host of that page is covered by Google's privacy policy at https://policies.google.com/privacy
- The form does not ask you to sign in, and it is not set to collect the Google account of whoever fills it in.
- Because the form collects no contact details, we cannot reply to you individually. We read every message and use it only to fix problems and improve the app. We do not share what you send with anyone.
- We delete feedback once it is resolved and no longer needed to handle the same problem again.
- Please do not include links you want to keep private. We do not need them to answer most questions.

## What Apple tells us

- Apple gives every developer sales and download reports for their own app: counts by country and date. They do not identify anyone.
- If you have turned on sharing with app developers in iOS Settings (Privacy & Security > Analytics & Improvements), Apple includes your device in the usage figures it shows us in App Store Connect, and may share crash reports with us. We see totals, not people. This is Apple's reporting to developers, not data collected by the app. You can turn it off at any time in that setting.
- The app may ask iOS to show Apple's rating prompt. Whether it appears is up to iOS. Any rating or review you leave goes to Apple and appears on the App Store.

## Children

The app collects nothing from anyone, at any age.

## Your rights

You can view, edit, export or delete saved items in the app. If you use sync, changes are also sent to iCloud. We hold nothing from the app, so there is nothing for us to access, correct or delete. The one thing we may hold is a message you sent through the feedback form. If you ask us to delete it, we will. For what a website did with a request from your iPhone, contact that website.

## This website (linkpoche.pages.dev)

This section covers the Linkpoche website at https://linkpoche.pages.dev, not the app. The app does not use it.

- The website is hosted on Cloudflare Pages. As with any website, Cloudflare receives your request, including your IP address and browser details, to deliver the page. Cloudflare's privacy policy covers this: https://www.cloudflare.com/privacypolicy/
- The website uses Cloudflare Web Analytics to count visits. It loads a small script from Cloudflare that reports the page you viewed, the page that linked to it, your browser and device type, your country, and how fast the page loaded. Cloudflare says it uses no cookies or local storage for this and does not fingerprint visitors by IP address or User-Agent. We see only totals, such as visits per page and per country, never individual visitors.
- The website sets no cookies, has no ads, and has no sign-in or forms.
- Links to the App Store include a campaign label (for example `ct=lp-en-top-hero`) so App Store Connect can count downloads that came from the website. Apple reports these to us only as totals.

## Changes to this policy

If this policy changes, the new version will be posted here with a new date at the top, and the App Store listing will be updated in the same release. We will not start collecting data in a silent update.

## Contact

Feedback form: https://forms.gle/GqJSQ4cF1YpSt5vx5

---

## 日本語

**公開中の 1.3.0** は iPhone に保存します。アプリ内の同期機能はありません。**1.4.0 は準備中です。** 一般向けには初めて、希望する方が iCloud 同期を使えるようになります。以下の同期の説明は 1.4.0 が対象です。

最終更新日: 2026-12-18

Linkpoche はリンクを端末に保存します。お使いの方に関するデータは集めていません。分析のためにも、広告のためにも集めず、匿名化や集計をした形でも集めません。ただし、インターネットにはつながります。リンクごとに題と絵を出すため、保存したサイトから iPhone が直接取りにいきます。それが何を意味するのかを、以下に項目ごとに書きます。「プライバシーを大切にしています」という一文では、何も伝わらないからです。

公開者: Daiki Takatsuki。連絡先: ご意見フォーム https://forms.gle/GqJSQ4cF1YpSt5vx5

### 要約

- 1.3.0 は iPhone に保存します。1.4.0 は iPad にも対応し、希望する方はご自身の Apple Account で iCloud 同期を使えます。Linkpoche 独自のアカウントや開発者の同期サーバーはありません。
- プレビューを作るため、保存したリンクのサイトと、下に挙げるいくつかのサービスに iPhone が直接つなぎます。ほかのアプリから入れたリンクも同じように取りにいきます。そのときは記事の本文を読みません。相手のサイトには、ご自分でリンクを開いたときと同じように、IP アドレスを含むリクエストが届きます。私たちを経由するものはありません。
- AI の機能が使うのは、Apple の端末内のモデルだけです。Private Cloud Compute は使いません。
- 入れたスクショは iPhone の中で読み取り、アップロードしません。
- 鍵付き・隠しのポーチは、iOS を通して Face ID・Touch ID・パスコードを使います。顔や指紋のデータ、パスコードが Linkpoche に届くことはありません。
- Linkpoche Plus を販売しているのは Apple です。Linkpoche が知るのは、Plus を持っているかどうかだけです。
- 新しい版が出ているかを確かめるため、1 日 1 回まで Apple の App Store に問い合わせます。送るのはアプリの ID と App Store の国だけです。
- 分析の SDK、クラッシュ報告の SDK、広告は入っておらず、トラッキングもしません。
- アプリからあなたの情報が私たちに届くことはありません。例外は 2 つです。ご自分でフォームから送ったお便りと、Apple が開発者に渡す報告です（「お問い合わせについて」「Apple から届くもの」を参照）。

### 1.4.0 の iCloud 同期（任意）

iOS・iPadOS 17 以降では、端末ごとに「設定」の「iCloud 同期」をオンにできます。Apple が次の情報をご自身の iCloud の非公開領域（CloudKit）に保存します。開発者はその内容を見ることができません。1.3.0 にアプリ内の同期機能はありません。

- 通常のリンクのアドレス（パラメータを含む）、自分で付けた題、メモ、日時、保存先、既読、お気に入りと、通常のポーチの名前、親子関係、順番、色、印の設定。保存済みの項目や編集、削除も反映します。変更を照合するため、項目の識別子、端末で生成した識別子、変更番号も使います。
- 「スクショのメモ」もオンにすると、メモと画像から作った照合用の識別子を保存します。相手の端末に同じ画像がなくても保存されます。画像そのもの、読み取った文字、カメラ写真のメモ、AI の概要はこの同期の対象外です。
- Plus では鍵つきと隠しを別々に選べます。初めはどちらもオフです。端末ごとに本人確認をして許可すると、Plus と iCloud アカウントを確認したうえで、その種類のポーチとリンクについて、上記の項目を種類ごとに独立した CloudKit の非公開領域で同期します。隠しポーチのスクショのメモには「スクショのメモ」の許可も必要です。鍵つきポーチのスクショのメモは対象外です。
- 許可は端末、iCloud アカウント、確認した購入に結び付きます。端末内の許可記録と、その端末だけに残るキーチェーンの記録を照合します。購入の復元や別端末へのデータのコピーだけでは許可されません。確認できない間は保護対象の同期を休止します。許可の撤回、Plus の失効確定、アカウント変更の検知で許可は終了します。既存のコピーや端末内の履歴が残る場合があります。
- 許可した端末は、再起動後やポーチを閉じている間も、下記のリンク先やプレビュー用サービスに接続することがあります。鍵つきの中身を開くときや隠しポーチを表示するときは本人確認が必要です。鍵つきポーチの名前は一覧に表示されます。
- **旧内部テストに参加した方へ。** 旧試験版では隠しの記録を通常の記録と同じ場所に保存していました。更新後のアプリは CloudKit の変更通知に伴って取得した差分から旧記録を除外し、端末に残る以前の隠しの同期記録を隔離します。同期記録だけからポーチやリンクを作ることはありません。改めて許可した後に以前の記録を読み、変更や削除の有無を照合します。端末のポーチで確認できた項目は、以前の更新情報とともに専用の保存先に同期できます。照合できない項目は端末に残します。旧内部版に戻して許可し直すと、旧版が隠しの内容を通常の保存先に再送するおそれがあります。
- 同期済みの通常の項目を保護すると、同期時に以前のコピーの取り下げを求めます。項目の識別子と変更の記録は残ります。他の端末では同期するまで元の内容が見えることがあります。ポーチの鍵で iCloud に暗号化が追加されることはありません。
- 同期範囲の広いテスト版を使ったことがある場合、以前のコピーが iCloud や端末に残ることがあります。古いテスト版には同じ iCloud アカウントから受け取った隠しポーチの記録が残る場合があります。古いテスト版では、通常の項目だけを同期していた端末にも、隠しポーチの URL、題、メモが同期記録として残ることがあります。更新やポーチの保護、同期の停止・再開で以前のコピーがすべて消えるとは限りません。同期を使う前に各端末を更新してください。

端末は iCloud のアカウントを確認し、変更を知るために Apple の通知を使います。受け取った端末が、携帯回線を含め、下記のリンク先やプレビュー用のサービスに接続することがあります。共有画面では保存先を決める前にプレビューを取りにいくことがあります。送信済みのリクエストは取り消せません。

オフにするとその端末の同期は止まります。保存済みの内容は残り、アプリを削除しても iCloud の内容は消えません。Apple Account を切り替えて同期を再開すると、端末に残った通常の項目が新しいアカウントに送られる場合があります。確認画面で続ける前に保存内容を確かめてください。以前の記録と照合できない保護項目は端末に残ります。削除前の ZIP を手動で取り込むと、隠しポーチとスクショメモが新しい項目として追加されることがあります。両方の同期を許可すると、同じ種類を許可した別の端末にもリンクやメモが届く場合があります。

### 端末の中に置くもの

アプリは端末内の専用の置き場に次のものを保存します。以下の iPhone の説明は、1.4.0 では対応する機能について iPad にも当てはまります。

- 保存したリンク（届いたままの形）
- リンクごとに取得したもの: 題、説明文（X の投稿なら本文）、サイト名、著者、公開日、読む時間の目安、プレビューの絵 1 枚、サイトのアイコン
- ご自分で作ったもの: ポーチ（フォルダ）、リンクに付けた名前、メモ、ポーチの印（印に選んだ写真を含む）
- 端末内 AI が作った概要
- 入れたスクショ: Linkpoche が作った画像の写し、そこから読み取った文字、見つかったもの（Web のアドレス・@ で始まるアカウント名・場所・電話番号）。同じスクショを二重に保存しないよう、元の画像の短い指紋も持ちます
- どのポーチに鍵をかけているか、どのポーチを隠しているか
- iOS 17 以降では、意味で探すための索引（「意味で探す」を参照）
- アプリの設定と、For you の動作に必要な記録。今日出したリンク、この先の数日ぶんの予定、「傾向でおすすめ」がオンなら最近のリンクから読んだ話題と、各リンクがその話題にどれだけ近いかです
- 前回入れたのがどのリンクか（「設定」の「引っ越し」の「前回入れた分を取り消す」のため）
- 新しい版を最後に確かめた日と、見つけた版・最後に知らせた版の番号

記事の本文は、読む時間の目安と概要を作るために読みます。読んだ本文はメモリの中に置くだけで、リンクと一緒には保存しません。

共有シートから保存したときは、ページの先頭（256 KB まで）とプレビューの絵を、アプリと共有拡張が一緒に使う置き場に一時的に置くことがあります。次にアプリを開いたときに使い、使い終わったら消します。残ったものも 24 時間で消えます。スクショを共有したときは、画像を同じ置き場に写します。次に Linkpoche を開いて写しを作るまでそこに置き、作り終えたら消します。

iCloud バックアップやコンピュータで iPhone をバックアップしている場合、iOS はほとんどのアプリと同じように、このアプリのデータもバックアップに含めます。そのバックアップはお使いの方と Apple のあいだのもので、私たちからは見えません。

### いつ、どこへつなぐか

#### いつ

- リンクを保存したあと（共有シート、貼り付け、ショートカットのいずれでも）
- 共有した直後に、共有拡張がページとプレビューの絵を取りにいきます。アプリを開いたときにプレビューがそろっているよう、iOS のバックグラウンドのダウンロードに取得を頼むこともあります
- 保存した直後の取得に失敗したときは、数秒後に 1 回だけやり直します
- 入れたスクショに Web のアドレスが書いてあったとき。保存したほかのリンクと同じように、iPhone がそのページを取りにいきます
- 「取り直す」を押したとき
- アプリを開いているあいだ、保存済みのリンクを 1 件ずつ読み直して、読む時間と概要のための本文を取ります。本文がもうメモリにないリンクの長い概要を作るときも、そのページをもう一度読みます
- ほかのアプリからリンクを入れたあと（「設定」の「引っ越し」）。Linkpoche を開いていて、Wi-Fi につながっていて、低電力モードでないあいだ、iPhone が入れたリンクを 1 件ずつ取りにいきます。同じサイトへは 3 秒以上あけ、相手が控えるよう求めたときはさらにあけます。読むのは各ページの先頭から見出し部分の終わりまで（最大 64 KB）と、サイトごとに 1 回のアイコンだけです。記事の本文とプレビューの絵は取らず、アプリを離れると止まります
- 入れたリンクを Linkpoche が画面に出したとき（ポーチの中、詳細、おすすめ、Linkpoche を開いているあいだのウィジェットの今日の顔ぶれ）。回線を問わずすぐに、保存したリンクと同じ方法で、プレビューの絵も含めて取りにいきます。記事の本文は読みません。入れたリンクのうち X・Instagram・Threads・TikTok・Facebook のものは、この形でだけ、それぞれ 1 日 50 件まで取りにいきます
- Linkpoche を開いたとき（1 日 1 回まで）。App Store に新しい版が出ているかを確かめます（「どこへ」の 6）
- 自動では取りにいかないリンク: 家の中の機器へのリンク（ルーターの設定画面、IP アドレス、.local で終わる名前、引くと家の中のアドレスになる名前など。1 件ずつ保存しても、まとめて入れても同じ）と、入れたリンクのうち、開くと何かが起きそうなアドレス（配信停止・確認・サインインのリンクなど）や、メールの受け手を表す印が付いたもの。これらはアドレスのまま保存します。「取り直す」を押せば取りにいきます

リンクの保存や同期が取得のきっかけになります。ただし、この箇条の最後に書いたリンクは自動では取りにいきません。プレビューを取らずにリンクだけ保存する設定はありません。

#### どこへ

1. **保存したリンクのサイトと、そこから転送された先のサイト。** Apple の LinkPresentation を通してページを取りにいきます。Safari やメッセージがリンクのプレビューに使うのと同じ、iOS の標準機能です。アプリ自身もページの HTML を読みます。読むのは先頭 64 KB までで、記事かもしれないページだけ 1.5 MB まで読みます。入れたリンクを Wi-Fi のときに取りにいく要求は、LinkPresentation を通さず Linkpoche が自分で送り、ページの先頭だけを読みます（「いつ」を参照）。
2. **そのページが、プレビューの絵とアイコンの置き場として指している先。** コンテンツ配信網など、別の会社のサーバーであることがよくあります。アイコンを指定していないページには、そのサイトの `/favicon.ico` を取りにいきます。
3. **4 つのサービス（それぞれのリンクのときだけ）。** YouTube の動画リンクでは、YouTube 公式の埋め込みの窓口（`www.youtube.com/oembed`）に動画の題とチャンネルを尋ねます。X の投稿リンクでは、X 公式の埋め込みの窓口（`publish.x.com/oembed`）に投稿の本文・投稿者・日付を尋ねます。Instagram の投稿では投稿の公開の埋め込みページ（`www.instagram.com/p/<code>/embed/captioned/`）を、Threads の投稿では投稿の公開の埋め込みページ（`www.threads.com/@<user>/post/<code>/embed`）を読み、キャプション・アカウント名・写真を取ります。どれもサインインや鍵は要りません。

   X への問い合わせには、X の追跡拒否の指定（`dnt=true`）を付けています。この指定は、個人向けのおすすめや広告にその問い合わせを使わないよう X に求めるだけです。IP アドレスとリンクを含む問い合わせそのものは X に届きます。
4. **リンクを含む X の投稿のとき:** 行き先を知るために X の短縮 URL の窓口（`t.co`）につなぎ、そのあと行き先のサイトに 1・2 と同じようにつなぎます。
5. **Apple（言語のデータ。iOS 17 以降）。** 意味で探すには、iOS が最初に必要になったときに Apple からダウンロードする言語のデータを使います。ダウンロードするのは iOS で、Linkpoche ではありません。そのときにリンク・スクショ・検索した言葉を送ることはありません。扱いは Apple のプライバシーポリシーに従います。
6. **Apple（最新の版の番号）。** Linkpoche を開いたとき、1 日 1 回まで、Apple が公開している App Store の検索の窓口（`itunes.apple.com/lookup`）に、App Store にある Linkpoche の版の番号を問い合わせます。送るのは、アプリの ID（全員で同じ値）と、App Store のアカウントの国を表す 2 文字だけです。リンク・スクショ・検索した言葉・設定は送りません。あなたや iPhone を見分けるものも送りません。ほかの通信と同じく、IP アドレスは Apple に届きます。新しい版があれば短い知らせを出し、どの版を知らせたかを iPhone の中だけに覚えます。扱いは Apple のプライバシーポリシーに従います。

#### 相手に届くもの

- リンクのアドレス全体。含まれるパラメータもすべて届きます。3 の埋め込みの窓口には、リンクが問い合わせのアドレスの一部として届きます。
- IP アドレス。インターネットにつなぐときは、どの通信でも届くものです。
- 通信の標準のヘッダ。User-Agent にはリクエストを送るソフトウェアの名前が入り、リクエストによっては Linkpoche の名前も入ります。ページを取るリクエストには Accept-Language も付けます。iPhone に設定している言語の一覧で、相手がその言語で返せるようにするためのものです。

アカウント、識別子、メモ、ほかのリンクなど、保存したものはプレビューの取得先には届きません。アプリが送っていないからです。届いたリクエストを相手のサイトがどう扱うかは、そのサイトとそのサイトのプライバシーポリシーによります。ブラウザでリンクを開いたときと同じ種類のリクエストです。

このページの「トラッキングしません」は、開発者である私たちがあなたを追跡しないという意味です。相手のサイトや、X・Google（YouTube）・Meta（Instagram・Threads）が自分のサーバーの記録に何を残すかは、私たちには決められません。

リンクを開くと、アプリはそのリンクをブラウザか、そのリンクを扱うアプリに渡します。そこから先の通信はそのアプリが行います。渡せなかったときは、Web のリンクを Linkpoche の中の Safari 画面（Apple が用意している SFSafariViewController）で開き、ページはその画面が読み込みます。Apple の仕組みにより、その画面の中での操作、自動入力のデータ、閲覧履歴、サイトのデータは Linkpoche からは見えません。サイトのデータ（ログインなど）は Safari とは別に置かれます。

### 端末内 AI

Apple Intelligence が使えて、オンになっている iPhone（iOS 26 以降）では、Linkpoche はそれを使って短い概要と AI タブの長い概要を作り、新しいリンクの行き先のポーチを示し、最近の関心からおすすめを選び、スクショに短いタイトルを付け、検索のときに近い言葉を 3 つまで挙げ、ファイルからリンクを入れるときは、どの列が題・フォルダ・タグ・日付・既読かを見分けます。

- 使うのは Apple の Foundation Models の端末内のモデルだけで、Private Cloud Compute は使いません。AI の機能がリンクを外へ送ることはありません。
- モデルが読むもの: リンクの題・説明文・本文の先頭、スクショから読み取った文字、検索に打った言葉、ポーチの名前と各ポーチのリンクの題を数件、最近保存したリンクの題・サイト名・概要、入れるファイルの列名（40 列まで）と各列の短い見本 3 件まで（各 60 字まで）、値のうち Web のリンクや日付らしいものの割合などの数です。モデルに見せる前に、メールアドレス・電話番号・長い数字・長い乱数の文字列を伏せ字にし、パスワードの類の語を含む見本は外し、そうした語を含む列名は伏せます。機微と見た列と、パスワードの隣に書かれた項目は、モデルにまったく見せません。モデルが返すのは役ごとの列の名札だけで、値は返さず、値は Linkpoche がファイルから写します。
- リンクが関心にどれだけ近いかは、Apple の NaturalLanguage で測ります。これも iPhone の中で動きます。
- 設定の「端末内 AI」にスイッチが 3 つあります（「概要を作る」「行き先を照らす」「傾向でおすすめ」）。どれも最初はオンです。「概要を作る」を切ると、新しい概要を作らず、作った概要も表示しなくなります。「傾向でおすすめ」を切ると、話題と近さの記録を iPhone から消します。
- 「概要を作る」を切ると、新しく入れたスクショのタイトルも端末内 AI では作りません。検索の近い言葉は、この 3 つの切り替えの対象ではありません。Apple Intelligence が使えて、オンになっているときだけ出ます。入れるファイルの列を見分けるのも、この 3 つの切り替えの対象ではありません。Apple Intelligence が使えて、オンになっているときだけ動き、使えなくてもリンクは入れられます。

### スクショ

スクショは、Linkpoche に共有する（一度に 10 枚まで）か、「スクショを入れる」で iOS の写真の選択画面から入れます。Linkpoche が受け取るのは、選んだ画像だけです。写真ライブラリへのアクセスは求めません。

次のことは、すべて iPhone の中で行います。

- Linkpoche 用の写しを作ります。長辺 1,200 ピクセルに縮め、位置情報や撮った日時など、画像ファイルに入っている情報を外して保存します。
- 文字（日本語と英語）・QR コード・Web のアドレス・電話番号・住所を、iPhone の中で動く Apple の Vision とデータ検出で読み取ります。
- Apple Intelligence に対応した iPhone では、読み取った文字から端末内のモデルがタイトルを付けることがあります（「端末内 AI」を参照）。

スクショをアップロードすることはありません。写しと読み取った文字・見つかったものは、ほかの項目と一緒に保存され、検索に出て、書き出しにも入ります。Web のアドレスが見つかったときは、保存したほかのリンクと同じように、iPhone がそのページを取りにいきます。全面の画面の Live Text は iOS の機能で、iPhone の中で動きます。

元のスクショは写真アプリに残り、写真の検索やウィジェットに出ることがあります。Linkpoche でスクショを消しても、写真アプリからは消えません。

### 意味で探す

iOS 17 以降では、言葉がぴったり合わなくても、意味の近いリンクも探せます。そのための索引は、Apple の NaturalLanguage を使って iPhone の中で作ります。索引はアプリのキャッシュの置き場に置き、iOS はここをバックアップに含めません。書き出しにも入れません。

初回は、iOS が必要な言語のデータを Apple からダウンロードします（「どこへ」の 5）。準備ができるまでは、言葉が合うものだけを探します。

### 鍵付き・隠しのポーチと Face ID・Touch ID

ポーチに鍵をかける、鍵付きのポーチやその中のリンクを開く、鍵を外す、隠しポーチを表示する、隠すのをやめる、鍵付きや隠しのポーチを消す・書き出す、ときに、Linkpoche は Face ID・Touch ID・パスコードで端末の持ち主かどうかを確かめるよう iOS に頼みます（Apple の LocalAuthentication）。

- 確認は iOS が行い、Linkpoche に伝わるのは通ったかどうかだけです。顔や指紋のデータ、パスコードが Linkpoche に届くことはなく、確認について iPhone の外へ出るものもありません。
- どのポーチに鍵をかけているか・隠しているかは、ポーチと一緒に iPhone の中に保存します。
- 鍵は、Linkpoche がポーチを見せる前に行う確認です。中のリンクはほかのポーチと同じ形で保存され、iPhone のバックアップと書き出しにも入ります。iPhone のロックを解除できる人は、鍵付きのポーチも開けます。鍵と隠しにできないことは、サポートページにまとめています。

### Linkpoche Plus（App 内課金）

Linkpoche Plus は、必要な人だけが買う 1 回きりの購入です。販売しているのは Apple で、支払いは Apple アカウントで Apple が扱います。Linkpoche は、Plus を持っているかを iPhone の App Store の仕組みに尋ねるだけで、支払いの情報・名前・メールアドレスは受け取りません。Apple から届く販売の報告は「Apple から届くもの」に書いています。

### ホーム画面のウィジェットと Spotlight

- **ウィジェット。** 「今日の再会」ウィジェットのために、アプリはこの先のおすすめの写しを、ウィジェットと一緒に使う置き場に書きます。写しに入るのは、リンクごとの題、サイトのホスト名、ポーチ名、保存した日付、小さな絵です。リンクのアドレス、メモ、説明文、AI の概要は入れません。スクショの場合、小さな絵はスクショを縮めた写しです。ウィジェットの中身は、ホーム画面が見える人なら誰でも見られます。
- **Spotlight。** Linkpoche は保存したリンクを iOS の端末内検索に載せます。鍵つき・隠しポーチや「最近削除した項目」のリンクは載せません。1 件に入るのは、題（なければホスト名）、ポーチ名、サイト名またはホスト名、著者、短い AI の概要（あれば）、小さな絵です。リンクのアドレスとメモは入れません。Apple によると、この検索用のデータは端末の中にとどまり、Apple には共有されず、ほかの端末とも同期されません。リンクを削除すると、Spotlight からも外れます。

### クリップボード

貼り付けの近道を出すため、アプリはクリップボードに「Web のリンクらしきものがあるか」だけを iOS に尋ねます。iOS は、クリップボードの中身をアプリに見せずにこれに答えます。中身を読むのは貼り付けを押したときだけで、そのとき iOS が許可を求めます。ショートカットのアクションはショートカットからリンクを受け取るので、アプリ自身はクリップボードに触れません。

「引っ越し」の「コピーしたリンクを貼る」を押したときは、コピーした文を読みます。その前に iOS が貼り付けの許可を求めることがあります。残すのは見つかった Web のリンクだけで、ほかの文は保存しません。

### 書き出しと取り込み

- 書き出しは、リンクと一緒に保存しているものすべて（メモと概要を含む）、スクショ、ポーチ、絵を zip にまとめ、共有シートを開きます。鍵付き・隠しのポーチも入り、zip そのものには鍵がかかりません。行き先はご自分で選びます。控えは、次に書き出して置き換わるか、iOS が一時ファイルを片付けるまで、アプリの一時フォルダに残ります。
- 取り込みは、ご自分で選んだ zip を読みます。読み終えたら、アプリが持っている複製を消します。
- 「設定」の「引っ越し」からリンクを入れるときは、選んだファイルやコピーした文を iPhone の中で読みます。アップロードはしません。残すのは見つかった Web のリンクと、ファイルにあればその題・保存した日・既読かどうかだけで、読み終えたらアプリが持っている複製を消します。パスワード・閲覧履歴・メール・チャット・連絡先・フォロワーの一覧らしいファイルは、丸ごと入れません。見分けるために、列名・項目名・ラベルなどの名前と、値の形（カード番号、メールの見出し、トークの記録、ワンタイムパスワードの設定用リンク（otpauth://）など）を iPhone の中で見ます。見るのは、入れないものをその場で決めるためだけです。そのために値を残したり、送ったり、記録したり、端末内の AI に渡したりはしません。ログインの名前やパスワードを含むリンクは保存しません。

### 削除

- 削除したリンクは、絵を持ったまま「最近削除した項目」に移ります。「最近削除した項目」には 50 件まで入り、51 件目が入ると、いちばん古いものを完全に削除します。「すべて完全に削除」を押すと、その場で空になります。
- 設定の「保存した画像をすべて消す」を押すと、リンクは残したまま、保存したリンクの絵とアイコンをすべて消します。入れたスクショは消しません（スクショはその項目そのものだからです）。スクショはリンクと同じように削除してください。
- アプリを削除すると、アプリのデータは iPhone から消えます。すでに作ったバックアップの中身は、そのバックアップが置き換わるまで残ります。

### アプリに第三者は入っていない

分析、広告の効果計測、広告、クラッシュ報告、A/B テストの SDK は入っていません。広告は出さず、Apple の定義するトラッキングにデータを使うこともありません。

iOS アプリとして一般的な、オープンソースの Flutter パッケージで作っています。上に書いたプレビューの取得、Web ページの解析、端末内の保存、リンクを開くこと、アプリの版の読み取りに使っています。分析や広告の部品はありません。

### お問い合わせについて

私たちに何かが届く経路は、ご意見フォームだけです。届くのは、フォームに入っているものだけです。

- フォームの項目は、ご意見の種類、内容、アプリと iOS の版の 3 つだけです。お名前やメールアドレスはお聞きしません。アプリから開くと、版は最初から入っていて、送る前に確かめられます。
- フォームは Google が提供する Google フォームです。送った内容は Google のサーバーに送られ、私たちの Google アカウントに保存され、私たちはそこで読みます。ページの提供者としての Google の扱いは、Google のプライバシーポリシー https://policies.google.com/privacy に従います。
- フォームはサインインを求めず、記入した人の Google アカウントを集める設定にもしていません。
- 連絡先をお聞きしないため、個別にお返事することはできません。いただいた内容はすべて読み、不具合の修正とアプリの改善のためだけに使います。送られた内容をほかの誰かに渡すことはありません。
- お便りは、解決して同じ問題の対応にもう要らなくなった時点で削除します。
- 人に見せたくないリンクは書かないでください。ほとんどのご質問は、リンクがなくてもお答えできます。

### Apple から届くもの

- Apple は、どの開発者にも自分のアプリの販売とダウンロードの報告を渡します。国別・日付別の件数で、個人は特定されません。
- iOS の設定（プライバシーとセキュリティ > 解析および改善）で App デベロッパとの共有をオンにしている場合、Apple は App Store Connect で私たちに見せる利用状況の数字にその端末を含め、クラッシュの報告を共有することもあります。私たちに見えるのは合計で、個人ではありません。これは Apple から開発者への報告で、アプリが集めたデータではありません。この共有は、その設定でいつでも切れます。
- アプリは iOS に Apple の評価の画面を出すよう頼むことがあります。実際に出るかどうかは iOS が決めます。付けた評価やレビューは Apple に届き、App Store に表示されます。

### お子さまについて

年齢にかかわらず、アプリは誰からも何も集めません。

### あなたの権利

保存した項目はアプリの中で見る・直す・書き出す・消すことができます。同期を使う場合、変更は iCloud にも送られます。アプリから私たちが預かっているものはないので、開示・訂正・削除の対象もありません。例外は、フォームから送られたお便りです。削除をご希望の場合は削除します。iPhone から届いたリクエストをサイトがどう扱ったかについては、そのサイトにお問い合わせください。

### この Web サイト（linkpoche.pages.dev）

この節は、アプリではなく Linkpoche の Web サイト https://linkpoche.pages.dev についてです。アプリはこのサイトを使いません。

- サイトは Cloudflare Pages に置いています。ほかの Web サイトと同じく、ページを届けるために、Cloudflare はあなたの IP アドレスやブラウザの情報を含む要求を受け取ります。その扱いは Cloudflare のプライバシーポリシーに従います: https://www.cloudflare.com/privacypolicy/
- 訪問数を数えるため、Cloudflare Web Analytics を使っています。Cloudflare の小さなスクリプトを読み込み、見たページ、そのページへのリンク元、ブラウザと端末の種類、国、ページの表示にかかった時間を送ります。Cloudflare によれば、このためにクッキーや端末内の保存領域は使わず、IP アドレスや User-Agent で訪問者を識別することもしません。私たちが見るのはページごと・国ごとの訪問数などの合計だけで、一人ひとりの訪問者は見えません。
- サイトはクッキーを置かず、広告もなく、ログインや入力フォームもありません。
- App Store へのリンクには、サイトから来たダウンロードを App Store Connect で数えるための印（例 `ct=lp-ja-top-hero`）を付けています。Apple から届くのは合計の数だけです。

### このポリシーの変更

変更したときは、新しい日付を付けてこのページに載せ、同じリリースで App Store の掲載情報も更新します。黙ってアップデートし、データを集め始めることはしません。

### 連絡先

ご意見フォーム: https://forms.gle/GqJSQ4cF1YpSt5vx5
