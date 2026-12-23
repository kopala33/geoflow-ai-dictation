# Privacy Policy for GeoFlow - AI Dictation Studio

**Last Updated: December 23, 2026**

GeoFlow is a voice typing extension. It uses your own Google Gemini API key. GeoFlow has no server of its own, and the extension sends no data to the developer. It has no ads and no analytics.

## 1. Microphone and Audio
- The microphone records when you click the microphone button or press the shortcut (Ctrl+Shift+Space, or Command+Shift+Space on Mac). The shortcut works only while the widget is open.
- "Check Microphone Access" in Settings opens the microphone for a moment and records nothing.
- **Live dictation:** with default settings, audio is sent to Google **while you are speaking**.
- In other cases (for example translation, Command mode or another tone), audio is sent after you press stop. If live dictation fails, the recording is sent after you press stop.
- If you close the widget or leave the page while recording, the recording is dropped, but audio already sent has reached Google. After you press stop, closing the widget does not cancel the request.
- GeoFlow does not save audio.

## 2. Text
- **Command mode:** the text you selected and your spoken instruction are sent to Google.
- **Translate (dashboard):** the whole open document is sent to Google.
- **Documents:** documents in the dashboard editor are saved only in your browser.
- On Google Docs, the result is copied to your clipboard. The Copy button also uses your clipboard.

## 3. What Is Sent to Google Gemini
Your API key, your audio or text, and the settings needed for the request: language, target language, tone, custom instructions, and (in live dictation) dictionary words.

Google's handling depends on your API key:
- **Free tier:** Google may use what you send, and the replies, to improve its products, and human reviewers may read them. **Do not dictate or select sensitive, confidential or personal information.**
- **Paid (billing enabled):** Google does not use it to improve its products. Google logs it for a limited time to detect abuse.
- In the European Economic Area, Switzerland and the United Kingdom, Google applies the paid data rules to free use too. Google's terms allow only paid services for apps offered to users there.

Google requires Gemini API users to be 18 or older. See the [Gemini API Terms](https://ai.google.dev/gemini-api/terms) and [Google's Privacy Policy](https://policies.google.com/privacy).

## 4. Licence Checks (Gumroad)
When you activate a licence, and about every 7 days while you use GeoFlow, the licence key and our product ID are sent to Gumroad to check it. Purchases are made on Gumroad, under [Gumroad's Privacy Policy](https://gumroad.com/privacy).

## 5. What Is Stored in Your Browser
- **Synced storage:** your Gemini API key. If Chrome sync is on, Chrome copies it to your Google account.
- **Local storage:** settings, custom instructions, dictionary, documents, licence key and its check status, install date (for the 7-day trial), widget position, and technical data about which Gemini models work (with a hash of your key).
- **Browser console:** technical messages that stay on your device. They do not contain your audio, your text, your dictionary words or your API key. They can show the last four characters of your licence key.

## 6. Permissions
- **Microphone:** to hear your voice. Your browser asks you first.
- **storage:** to save the data listed above.
- **Access to all websites:** to show the widget, find the text field you use, read your selection in Command mode, and insert text. Page content is not sent anywhere, except text you select in Command mode.

## 7. Deleting Your Data
You can delete documents in the dashboard. To delete your API key, clear the field in Settings and save. Removing the extension deletes its local data.

## 8. Contact
For any privacy-related questions, please contact the developer through the Chrome Web Store dashboard.
