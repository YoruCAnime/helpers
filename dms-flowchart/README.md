# How the DMs plugin works

Flowcharts of how a message is sent, stored, fetched, shown, edited and deleted in **AniList DMs 1.9.5**.
The names in `code` are the functions in [anilist-dms.user.js](https://github.com/YoruCAnime/Anilist/blob/main/dms/anilist-dms.user.js), so you can search for them in the file.

1. [The big picture](#1-the-big-picture)
2. [Sending](#2-sending)
3. [Storing](#3-storing)
4. [Fetching new messages](#4-fetching-new-messages)
5. [Displaying](#5-displaying)
6. [Editing and deleting](#6-editing-and-deleting)
7. [Live chat](#7-live-chat)
8. [Doing this on your own site](#8-doing-this-on-your-own-site)

## 1. The big picture

The plugin has no server of its own. One chat is one AniList message post, and every message is a reply under it.
Live chat (⚡) is a second, faster path through Firebase.

<img src="images/1-big-picture.png" width="1062" alt="The big picture: both browsers, AniList and Firebase">

## 2. Sending

Starts in `sendMsg`. The text box is only emptied after the server has accepted the message, so a failed send loses nothing.

<img src="images/2-sending.png" width="602" alt="Sending a message">

## 3. Storing

| Where | What | Kept for |
|---|---|---|
| **AniList** | The real messages (replies under the post) | Permanently |
| **Firebase** | Live messages, encrypted | Until copied to AniList |
| **localStorage** | A copy for instant opening, plus this browser's own state | On this browser only |

Main localStorage keys (`<id>` is the chat's AniList post number):

| Key | Holds |
|---|---|
| `adm:threads` | The chats in your list |
| `adm:info` | Per chat: the two people, last line, reply count |
| `adm:m:<id>` | The newest 40 AniList messages |
| `adm:lm:<id>` | The live messages (up to 200) |
| `adm:seen` / `adm:lseen` | The last message you have read (AniList / live) |
| `adm:heard` / `adm:lheard` | The last message that made a sound, so it never sounds twice |
| `adm:draft:<id>` | Text you have not sent yet |
| `adm:lk:<id>` | The chat's live key |

One message in memory looks like this (`slim`):

```js
{ id, t, uid, name, av, md, html, likes, liked, likers }
// t = time sent, uid = who wrote it, av = avatar, md = the text as typed, html = the text as shown
```

## 4. Fetching new messages

AniList cannot push messages to a page, so the plugin asks. To stay light it first asks only for the **number of replies**, and loads messages only when that number has changed.

<img src="images/3-fetching.png" width="679" alt="Fetching new messages">

Other open tabs notice the change through the browser's `storage` event and redraw.
In chats with live chat on, the 45 s check also reads the live messages (`liveFetch`); the open chat gets them pushed (section 7).

## 5. Displaying

Opening a chat shows the saved copy at once, then refreshes it.

<img src="images/4-displaying.png" width="521" alt="Displaying a chat">

The red number is simply: messages from them with an id above your last read one (`unreadOf`).

## 6. Editing and deleting

Only your own messages. Starts in `startEdit` and `askDelete`.

<img src="images/5-editing.png" width="1147" alt="Editing and deleting">

Known limit: an edit does not change the number of replies, so a friend with the chat already open does not see an edited AniList message until something else makes it reload.

## 7. Live chat

The secret key is made in the browser and sent once through AniList. Firebase only ever sees encrypted text (AES-GCM) in a room whose name is a hash of the key.

<img src="images/6-live-chat.png" width="976" alt="Live chat step by step">

Either side can make the copy; here it is you. In a public chat the key goes to the other person as one private message instead.

## 8. Doing this on your own site

With your own site and database it gets much simpler. Most of the plugin's tricks exist because AniList is someone else's server.

<img src="images/7-own-site.png" width="828" alt="The same on your own site">

Three tables are enough to start:

| Table | Columns |
|---|---|
| `chats` | id, created_at |
| `chat_members` | chat_id, user_id, last_read_id |
| `messages` | id, chat_id, sender_id, text, created_at, updated_at, deleted |

| You can keep | You can drop |
|---|---|
| The panel, bubbles, day lines, scrolling | Counting replies to find news: ask for what changed since the last check |
| Saved copy for instant opening | The copy from Firebase to AniList |
| Unread = messages from others above `last_read_id` | Hidden key messages |
| Emptying the box only after the server said yes | Working around AniList's wait between messages |

Things to get right:

- **Check on the server** that the user is in the chat for every request, and is the sender for edit and delete. Hiding a button is not enough.
- **Escape the text** before showing it, or a message could run code in someone's browser.
- **Use `updated_at`** when asking for news, and mark deleted messages instead of removing the row. Then edits and deletes reach the other person too.
- **Instant messages** need a connection that stays open (WebSocket or server-sent events). If your host does not allow that, checking every few seconds works, or use Firebase for the live part.
- **If you use Firebase, make your own project.** The one in the plugin belongs to the plugin and its rules fit only its messages.
