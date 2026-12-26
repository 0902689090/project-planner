# Privacy Policy: Project Manager

_Last updated: December 26, 2026._

Publisher: Thanh Long. Contact: longtran225@gmail.com

## What the extension does with your data
- **Your projects stay on your device.** Projects, work packages, comments, time entries, meetings, wiki pages and small attachments are stored in this browser's IndexedDB. There is no server of ours, no account and no sync. Nothing you write is sent to the publisher or to analytics services. The only way project content can leave your device is the optional AI assistant described below, which is off until you turn it on. Removing the extension, or clearing the extension's site data, deletes it, so the app reminds you to save backup files (JSON). Backups and exports are files you save yourself.
- **The page you clicked from.** When you click the toolbar button or press the quick-add shortcut, Chrome lets the extension read the title and address of that one tab (the `activeTab` permission). They are kept only to offer "attach this page as a link" in quick-add, and are used only if you tick it. The extension has no permission to read pages in the background and injects no scripts.
- **Settings and trial.** Your preferences, the running timer, the reminders switch, your license key and the date your 14-day trial started are stored in Chrome's extension storage (`chrome.storage.local`); the trial start date is also kept in the local database so that clearing one copy does not restart the trial. Nothing about the trial is sent anywhere.
- **Reminders (optional, Pro).** If you turn them on, the extension checks your local data every 30 minutes and may show a browser notification for work due soon. Chrome asks for the notifications permission at that moment. Nothing is sent anywhere.

## The AI assistant (optional, Pro, off by default)
If you turn on the AI assistant in Settings, you choose which AI service it uses: OpenRouter, OpenAI, another server whose address you enter, or a program on your own computer such as LM Studio or Ollama.

- **What is sent.** When you send a message, the extension sends it from your browser directly to the service you chose, together with earlier messages of that chat and the project content needed to answer: for example names and descriptions of projects and work packages, dates, statuses, comments, meeting notes, wiki pages, logged hours, and the names, roles and skills of people in your projects. E-mail addresses, hourly rates and attached files are not sent.
- **When.** Only while you use the assistant, or when you press "Test connection" or load the list of models. Nothing is sent in the background.
- **To whom.** Only to the address you chose. The publisher receives nothing. Before the first use of a service outside your computer, the extension shows its address and what will be sent, and asks for your agreement. Services outside your computer are contacted over HTTPS only. With LM Studio or Ollama on your own computer, the content stays on it. The service you choose handles the content under its own terms and privacy policy: [OpenRouter](https://openrouter.ai/privacy), [OpenAI](https://openai.com/policies/privacy-policy/).
- **Your API key** for that service is stored encrypted in this browser profile and is sent only to the service it belongs to. Anyone who can use this browser profile can use the assistant with it. You can remove it in Settings at any time.
- **Chat and proposals** are kept in memory only: the chat until you close its tab, proposals until you close the browser. The assistant can only propose changes; nothing in your projects changes until you press "Apply changes".
- **Permission.** Chrome asks for access to the chosen service at the moment you turn the assistant on. You can withdraw it in Settings.

## Payments and license key
Pro is a one-time purchase. Checkout is handled by **Polar** (<https://polar.sh>), the merchant of record, and its payment processor Stripe. The extension never sees your card details. Polar collects what it needs to complete the sale (such as your email address and billing details) and emails you a license key.

When you activate or use a license key, the extension sends the key, and a random anonymous installation label if the key limits devices, to Polar's license API (`api.polar.sh`) to check that it is valid. Nothing else is sent. See their policies:
- Polar: <https://polar.sh/legal/privacy>
- Stripe: <https://stripe.com/privacy>

## What we do not do
No analytics, advertising, tracking or remote code. We do not sell your data, do not share it other than as described above at your request, and do not use it for any purpose unrelated to the extension's single purpose.

## Limited Use
The use of information received by this extension complies with the Chrome Web Store User Data Policy, including the Limited Use requirements. It is used only to provide the features described above, is never used or transferred for advertising, and is never read by the publisher.

## Contact
Thanh Long, longtran225@gmail.com. Questions about this policy or your data? Email the address above.
