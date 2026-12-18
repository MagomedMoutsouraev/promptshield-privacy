# PromptShield — Privacy Policy

_Last updated: December 18, 2026_

PromptShield is a browser extension that detects sensitive data in the prompt box of ChatGPT (chatgpt.com), Claude (claude.ai) and Gemini (gemini.google.com) and lets you replace it with placeholders before you send your message.

## Summary

PromptShield works 100% locally, inside your browser. It does not collect, store on any server, sell, or transmit any personal or technical data. The extension makes no network requests of its own and contains no analytics, no advertising and no third-party code.

## What PromptShield processes

To do its job, the extension reads the text you type in the prompt box of the three supported sites. This text is analyzed in memory, on your device, with pattern matching (emails, phone numbers, IBANs, API keys, payment card numbers, IP addresses and your own custom keywords). It is never sent anywhere by PromptShield.

## What PromptShield stores

| Data | Where | How long |
| --- | --- | --- |
| Your settings (on/off switch, enabled detection types, "block sending" option) | `chrome.storage.local`, on your device | Until you change them or uninstall the extension |
| Your custom keywords (for example company or project names) | `chrome.storage.local`, on your device | Until you delete them or uninstall the extension |
| A counter of how many values were anonymized (a single number) | `chrome.storage.local`, on your device | Until you reset it or uninstall the extension |
| The mapping between placeholders (for example `[EMAIL_1]`) and the real values | In the memory of the current tab only | Erased when the tab is reloaded or closed |

None of this data leaves your browser. PromptShield's developer has no access to it.

## What PromptShield does not do

- It does not collect personally identifiable information, health, financial, authentication, location or web-history data.
- It does not log your prompts, the AI replies, or the sensitive values it detects.
- It does not transmit any data to external servers, including the developer's.
- It does not use cookies, analytics, trackers or remote code.
- It does not sell or share data with third parties. There is no data to sell or share.

## Third-party services

PromptShield runs on pages operated by OpenAI, Anthropic and Google. Whatever you choose to send to these services is governed by their own privacy policies. PromptShield only helps you remove sensitive values before sending; it does not control what those services do with your messages.

## Permissions

- `storage`: saves your settings, custom keywords and the counter locally on your device.
- Access to `chatgpt.com`, `claude.ai` and `gemini.google.com`: required to read the prompt box on these sites and display the anonymization banner. The extension does not run on any other site.

## Changes to this policy

If this policy changes, the updated version will be published at the same address with a new "Last updated" date.

## Contact

Questions about this policy: **promptshieldext@gmail.com**
