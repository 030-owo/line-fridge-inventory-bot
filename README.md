# line-fridge-inventory-bot

LINE Bot + Google Sheet fridge inventory (Apps Script).

## Quick setup

1. Create a LINE Messaging API channel in LINE Developers.
2. In Apps Script, set Script Properties:
   - `LINE_CHANNEL_SECRET`: your LINE channel secret.
   - `LINE_CHANNEL_ACCESS_TOKEN`: your channel access token (long-lived token).
   - `ALLOWED_USER_IDS`: comma-separated LINE user IDs allowed to use the bot.
   - `SPREADSHEET_ID`: target Google Sheet ID.
3. Deploy Apps Script as a Web App and set the webhook URL in LINE Developers.
4. Enable webhook and test by sending messages to the bot account.

## Using your LINE user ID

If your LINE user ID is `U81f1ee835414436b72cbc65129cef261`, set:

- `ALLOWED_USER_IDS=U81f1ee835414436b72cbc65129cef261`

If multiple people should use the bot, separate IDs with commas.

## Security note

If a channel secret is ever exposed in screenshots or chat logs, issue a new secret in LINE Developers and update `LINE_CHANNEL_SECRET` immediately.
