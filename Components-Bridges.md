[فارسی](Components-Bridges-fa) · [Components](Components) · [Home](Home)

# Bridges

A bridge puts your chats from another network into Matrix rooms: you read
and answer your Telegram or WhatsApp chats from Element, and the people on
the other side see your messages coming from your account there.

How to add any of these: [Components](Components#adding-a-component). The
**Bridge hub** preset on the Homeserver step ticks Telegram, WhatsApp, Signal
and Discord with encryption and Double Puppet.

![The Bridges tab](images/comp-bridges.png)

![Their settings](images/set-bridges.png)

## How every bridge works

None of these needs a DNS record. After the deploy:

1. In Element, **start a chat** with the bridge's bot, written below for each
   one, e.g. `@telegrambot:example.org`. Your base domain, not `matrix.`.
2. Send `login` and do what the bot says. Each network logs in its own way:
   a QR code to scan with the phone app, a code sent by SMS, or cookies
   copied from the browser.
3. Your chats appear as rooms, with an invite for each. New chats show up as
   messages come in.

Send `help` to any bot for its commands. Logged out? Send `login` again.

A bridge can read everything it bridges, and its logins are stored on your
server. Bridge only the accounts of people who agree to it.

## Settings for all bridges

**Appservice Double Puppet** ([Authentication](Components-Authentication#appservice-double-puppet)):
tick it with any bridge. Without it, what you write in the Telegram app
shows in Matrix as written by someone else.

### Bridge encryption (all bridges)

Lets the mautrix bridges join encrypted rooms, and makes the rooms they create
encrypted. Messages are decrypted by the bridge on your server before they go
to the other network (that's unavoidable), but stay encrypted between your
apps and the server. Recommended.
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-bridges.md#enable-encryption-optional)

### Bridge relay mode (all bridges)

Lets people who haven't logged in to a bridge still talk in a bridged group:
a logged-in member's account posts their messages, with their name in front.
In the room, that member sends `!tg set-relay` (with the bridge's prefix:
`!wa`, `!signal`, `!discord`…); `!tg unset-relay` stops it.
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-bridges.md#enable-relay-mode-optional)

---

## Telegram (mautrix)

**Bot:** `@telegrambot:example.org`

**Settings:** **Telegram API ID** and **API hash**. Get them once: sign in at
[my.telegram.org](https://my.telegram.org) with your phone number, open **API
development tools**, fill in any app name, and copy `api_id` and `api_hash`.

**Log in:** send `login`, then your phone number with the country code, then
the code Telegram sends you (and your 2-step password, if you have one). Your
groups and chats become rooms.
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-telegram.md) ·
[Login guide](https://docs.mau.fi/bridges/go/telegram/authentication.html)

## WhatsApp (mautrix)

**Bot:** `@whatsappbot:example.org` · **Settings:** none.

**Log in:** send `login qr` and scan the code with WhatsApp on your phone:
**Settings › Linked devices › Link a device**. Recent chats appear in about a
minute.

Your phone has to come online now and then: WhatsApp unlinks the bridge if
the phone stays off for 14 days. The bot warns you after 12.
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-whatsapp.md) ·
[Login guide](https://docs.mau.fi/bridges/go/whatsapp/authentication.html)

## Signal (mautrix)

**Bot:** `@signalbot:example.org` · **Settings:** none.

**Log in:** send `login`, and scan the QR code with Signal on your phone:
**Settings › Linked devices › Link new device**. Chats appear as messages
arrive; Signal never hands over old messages, so there's no history.
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-signal.md) ·
[Login guide](https://docs.mau.fi/bridges/go/signal/authentication.html)

## Discord (mautrix)

The one to use for your own Discord account.

**Bot:** `@discordbot:example.org` · **Settings:** none.

**Log in:** send `login qr` and scan the code with the Discord phone app
(**Settings › Scan QR Code**). Direct messages appear first. For servers
("guilds"), send `guilds status` to list them and `guilds bridge ID` for
each one you want; add `--entire` to create all its rooms at once.
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-discord.md) ·
[Login guide](https://docs.mau.fi/bridges/go/discord/authentication.html)

## Slack (mautrix)

**Bot:** `@slackbot:example.org` · **Settings:** none.

**Log in:** send `login` and follow the bot: you sign in to your Slack
workspace in a browser and hand the bot the token or cookie it names. Recent
conversations are bridged.
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-slack.md) ·
[Login guide](https://docs.mau.fi/bridges/go/slack/authentication.html)

## Messenger (mautrix-meta)

**Bot:** `@messengerbot:example.org` (not `facebookbot`) · **Settings:** none.

**Log in:** send `login`. You sign in at **messenger.com** (not facebook.com)
in a browser and paste the cookies or request the bot asks for; the login
guide shows how, step by step.
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-meta-messenger.md) ·
[Login guide](https://docs.mau.fi/bridges/go/meta/authentication.html)

## Instagram (mautrix-meta)

**Bot:** `@instagrambot:example.org` · **Settings:** none.

**Log in:** the same as Messenger, signed in at **instagram.com**. Your
direct messages are bridged.
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-meta-instagram.md) ·
[Login guide](https://docs.mau.fi/bridges/go/meta/authentication.html)

## Bluesky (mautrix)

**Bot:** `@blueskybot:example.org` · **Settings:** none.

**Log in:** send `login` with your handle and an **app password** (Bluesky ›
Settings › Privacy and security › App passwords), not your real password.
Bridges direct messages.
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-bluesky.md) ·
[Login guide](https://docs.mau.fi/bridges/go/bluesky/authentication.html)

## Twitter/X (mautrix)

**Bot:** `@twitterbot:example.org` · **Settings:** none.

**Log in:** send `login` and paste the cookies from a browser signed in to
x.com, as the bot explains. Bridges direct messages.
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-twitter.md) ·
[Login guide](https://docs.mau.fi/bridges/go/twitter/authentication.html)

## LinkedIn (mautrix)

**Bot:** `@linkedinbot:example.org` · **Settings:** none.

**Log in:** send `login`. Then, in **Chrome or another Chrome-based browser**
(not Firefox: LinkedIn rejects the session), open a private window, sign in
to linkedin.com, open the developer tools (F12) › **Network**, filter for
`graphql`, right-click one of the requests › **Copy › Copy as cURL**, and
paste that to the bot.
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-linkedin.md) ·
[Login guide](https://docs.mau.fi/bridges/go/linkedin/authentication.html)

## Google Chat (mautrix)

**Bot:** `@googlechatbot:example.org` · **Settings:** none.

**Log in:** send `login` and follow the bot; it uses cookies from a browser
signed in to Google Chat.
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-googlechat.md) ·
[Login guide](https://docs.mau.fi/bridges/python/googlechat/authentication.html)

## Google Messages (mautrix)

Your phone's SMS and RCS, through the Google Messages app.

**Bot:** `@gmessagesbot:example.org` · **Settings:** none.

**Log in:** send `login` and scan the QR code in Google Messages on your
phone: **profile picture › Device pairing › QR code scanner**. The phone has
to stay on and online; messages go through it.
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-gmessages.md) ·
[Login guide](https://docs.mau.fi/bridges/go/gmessages/authentication.html)

## Google Voice (mautrix)

**Bot:** `@gvoicebot:example.org` · **Settings:** none.

**Log in:** send `login` and give the bot the cookies from a browser signed
in to [voice.google.com](https://voice.google.com) (the login guide lists
which ones). Google expires them now and then; log in again when the bridge
goes quiet. New chats and calls still need the Google Voice app.
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-gvoice.md) ·
[Login guide](https://docs.mau.fi/bridges/go/gvoice/authentication.html)

## iMessage (RustPush)

**Bot:** `@rustpushbot:example.org` · **Settings:** none.

**Before you start:** each user needs a **hardware key** taken from a real
Mac (one key serves about 20 people); see the
[bridge's README](https://github.com/jasonlaguidice/imessage/blob/main/README.md).
An Apple Silicon Mac must keep running; an Intel one needn't.

**Log in:** send `login` and give the bot your Apple ID and the hardware key
when it asks.
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-rustpush.md)

## IRC (matrix-appservice-irc)

Bridges whole IRC networks: every channel becomes a room anyone on your
server can join.

**Bot:** `@irc_bot:example.org`

**Settings:** **IRC servers**: one block per network. Change
`irc.example.com` to the network's address and `name` to its name; the rest
of the example works as it is. `aliasTemplate` makes `#irc_linux:example.org`
the room for `#linux`.

**Use:** join `#irc_CHANNEL:example.org` to join a channel. Send `!help` to
the bot for commands, e.g. `!nick` to pick your nickname.
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-appservice-irc.md)

## Heisenbridge (IRC bouncer)

IRC for one person (or a few): each user connects to the networks they want
with their own nickname, like a bouncer.

**Bot:** `@heisenbridge:example.org` · **Settings:** none.

**Use:** the first person on your server to message the bot becomes its
owner. Send `help`; `addnetwork`, `addserver` and `open` get you connected.
A [demo video](https://www.youtube.com/watch?v=nQk1Bp4tk4I) shows the basics.
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-heisenbridge.md)

## Discord (matrix-appservice-discord)

A bot that connects Discord channels and Matrix rooms for a whole community,
rather than your own account (for that, use Discord (mautrix)).

**Settings:** create an application at the
[Discord Developer Portal](https://discord.com/developers/applications), add
a bot to it, and copy the **Client ID** (General Information) and the **Bot
token** (Bot › Reset Token).

**Use:** join `#_discord_GUILDID_CHANNELID:example.org` (the IDs from Discord
with Developer Mode on: right-click › Copy ID). Rooms made this way are
public.

**Good to know:** with Synapse 1.90 and later, this bridge only works with
Synapse's old, less safe appservice login turned on. Add these lines under
**Advanced** on Settings:

```yaml
matrix_synapse_configuration_extension_yaml: |
  use_appservice_legacy_authorization: true
```
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-appservice-discord.md)

## matrix-hookshot

Posts into rooms from webhooks, GitHub, GitLab, JIRA and RSS feeds.

**Bot:** `@hookshot:example.org` · **Settings:** none.

**Use:** make a room, invite the bot, give it the **Moderator** power level,
and send `!hookshot help`. For example `!hookshot feed https://…/rss` follows
a feed, `!hookshot webhook name` gives you a URL to post to.
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-hookshot.md) ·
[Hookshot docs](https://matrix-org.github.io/matrix-hookshot/latest/usage.html)

## LINE (Beeper)

**Bot:** `@linebot:example.org` · **Settings:** none.

**Log in:** send `login`, give your LINE email and password, then type the
PIN the bot shows into the LINE app on your phone.
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-beeper-line.md)

## LinkedIn (Beeper)

Archived upstream; use **LinkedIn (mautrix)** instead. The two can't run
together: both use `@linkedinbot`.
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-beeper-linkedin.md)

## GroupMe (mx-puppet)

**Bot:** `@_groupmepuppet_bot:example.org` · **Settings:** none.

**Log in:** sign in at [dev.groupme.com](https://dev.groupme.com), click
**Access Token** at the top, and send the bot `link YOUR_TOKEN`. Then
`listrooms` lists your chats; click one to get an invite.
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mx-puppet-groupme.md)

## Steam

**Bot:** `@steambot:example.org` · **Settings:** none.

**Log in:** send `login qr` and scan it with the Steam app, or
`login password` and give your username, password and Steam Guard code.
`search NAME` finds a friend, `start-chat NAME` opens a chat with them.
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-steam.md)

## Steam (mx-puppet)

Deprecated; use **Steam** above.
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mx-puppet-steam.md)

## Postmoogle (email)

Turns a room into a mailbox: email sent to an address arrives in the room,
and you can answer from Matrix.

**Bot:** `@postmoogle:example.org`

**Settings:** **Bot password**: made up for you.

**DNS:** to receive mail, an **MX** record for `matrix.example.org` pointing
at `matrix.example.org`; to send it without landing in spam, the **SPF**,
**DMARC** and **DKIM** TXT records the doc lists (the bot gives you the DKIM
one with `!pm dkim`). Ports `25` and `587` must be open.

**Use:** invite the bot to a room and send `!pm mailbox NAME`: mail to
`NAME@matrix.example.org` now lands there. `!pm help` lists the rest.
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-postmoogle.md)

## SMS (matrix-sms-bridge)

Sends and receives SMS through an Android phone running the
[android-sms-gateway-server](https://github.com/RebekkaMa/android-sms-gateway-server) app.

**Settings:** your **default region** (e.g. `IR`) and **timezone** (e.g.
`Asia/Tehran`), the phone app's **gateway URL**, **username** and
**password**. Only if the gateway's certificate is self-signed: the path of
its `.p12` **truststore** file on your computer, and its password.

**Use:** see the [user guide](https://github.com/benkuly/matrix-sms-bridge/blob/master/README.md#user-guide).
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-matrix-bridge-sms.md)

## Meshtastic relay

Connects Matrix rooms with [Meshtastic](https://meshtastic.org) LoRa radios,
which talk to each other over kilometres without internet or mobile network.
Handy when both are down.

**Settings:**
- **Bot password:** made up for you.
- **Connection type:** `tcp` for a radio on your network (Wi-Fi), `serial`
  for one plugged into the server, `ble` for Bluetooth.
- **Meshtastic node host:** the radio's address, for `tcp`.
- **Rooms:** which room goes with which radio channel; the example joins
  `#meshtastic:example.org` with channel `0`.

**Use:** create the rooms, invite the bot to them, and messages flow both
ways. More in the [project's wiki](https://github.com/jeremiah-k/meshtastic-matrix-relay/wiki).
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-meshtastic-relay.md)

## WeChat

Doesn't work with current Synapse versions; don't install it unless the
playbook doc says it's been fixed.
[Doc](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-wechat.md)
