# Privacy overview

When you select **Inspect page**, the extension reads a bounded snapshot of the active page and analyzes it in your browser. It may inspect the URL, metadata, headings, links, image attributes, structured data, visible-content signals, and browser-exposed timing. It does not read cookies, collect browsing history, extract form values, or require an account. The extension has no analytics and does not automatically send audit data to ZakCodeX.

| Permission | Purpose |
| --- | --- |
| `activeTab` | Temporary access to the selected page when you invoke the extension |
| `scripting` | Run the packaged page inspector after you choose to inspect |
| `storage` | Save theme and table-size preferences locally and transfer an expanded report through temporary session storage |

The expanded report transfer has a two-minute read deadline. The report tab removes the temporary record when it consumes the transfer. An abandoned record may remain until a later cleanup or the end of the browser session. Settings lets you clear a pending transfer and reset preferences.

Files, clipboard copies, and printed reports may contain page information and remain outside the extension after you create them. Review any export before sharing it. External tools open when selected.

[Official privacy policy for Chrome and Edge](https://zakcodex.com/tools/seo-inspector/privacy-policy) · [Contact ZakCodeX](https://zakcodex.com/contact)
