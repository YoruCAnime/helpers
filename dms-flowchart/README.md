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

```mermaid
flowchart LR
  subgraph YOU["Your browser"]
    UI["Chat panel"]
    LS[("localStorage<br/>saved messages, read marks")]
    UI <--> LS
  end
  subgraph FR["Friend's browser"]
    UI2["Chat panel"]
    LS2[("localStorage")]
    UI2 <--> LS2
  end
  AL[("AniList<br/>permanent messages")]
  FB[("Firebase<br/>live messages, encrypted")]
  UI <-->|"normal path:<br/>GraphQL, asks for news"| AL
  UI <-->|"live path:<br/>pushed at once"| FB
  AL <--> UI2
  FB <--> UI2
```

## 2. Sending

Starts in `sendMsg`. The text box is only emptied after the server has accepted the message, so a failed send loses nothing.

```mermaid
flowchart TD
  A["Press Send"] --> B{"Empty, or already<br/>sending?"}
  B -->|yes| X["Do nothing"]
  B -->|no| C{"Live chat on?<br/>liveOn"}
  C -->|no| D["AniList: SaveActivityReply<br/>(Q_SEND)"]
  C -->|yes| E["Encrypt the text<br/>liveSeal"]
  E --> F["Firebase: POST<br/>liveSend"]
  D --> G{"Accepted?"}
  F --> G
  G -->|no| H["Show 'Not sent'<br/>text stays in the box"]
  G -->|yes| I["Save it in localStorage<br/>remember / liveStore"]
  I --> J["Empty the box, draw the bubble,<br/>scroll down"]
```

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

```mermaid
flowchart TD
  A1["Every 45 s, all chats<br/>pollAll (one tab does it for all)"] --> B
  A2["Every 12 s, the open chat<br/>refreshOpen (only while visible)"] --> B
  B["Ask AniList: how many replies?"] --> C{"Number changed?"}
  C -->|no| D["Done, nothing to load"]
  C -->|yes| E["Load the last 2 pages (25 each)<br/>fetchLatest"]
  E --> F["Merge with what is saved<br/>remember"]
  F --> G{"Newer message<br/>from them?<br/>announce"}
  G -->|yes| H["Sound + notification"]
  G -->|no| I["Update the screen"]
  H --> I
```

Other open tabs notice the change through the browser's `storage` event and redraw.
In chats with live chat on, the 45 s check also reads the live messages (`liveFetch`); the open chat gets them pushed (section 7).

## 5. Displaying

Opening a chat shows the saved copy at once, then refreshes it.

```mermaid
flowchart TD
  A["Open a chat<br/>openThread"] --> B["Draw the saved messages<br/>from localStorage"]
  B --> C["Get the newest from the server<br/>refreshOpen + liveStream"]
  C --> D["Draw it<br/>render"]
  D --> E
  subgraph R[" "]
    E["Join AniList + live messages"]
    E --> F["Leave out hidden ones<br/>(live key, live copy)"]
    F --> G["Sort by time,<br/>add day lines"]
    G --> H["Reuse bubbles already there,<br/>add only new or changed ones"]
  end
  H --> I{"You are at<br/>the bottom?"}
  I -->|yes| J["Scroll to the newest,<br/>mark as read: markSeen"]
  I -->|no| K["Leave your place,<br/>show the ↓ button"]
```

The red number is simply: messages from them with an id above your last read one (`unreadOf`).

## 6. Editing and deleting

Only your own messages. Starts in `startEdit` and `askDelete`.

```mermaid
flowchart TD
  A["Edit or Delete<br/>on your message"] --> B{"Live message?"}
  B -->|no| C["AniList<br/>edit: SaveActivityReply with the id (Q_SAVE)<br/>delete: DeleteActivityReply (Q_DEL)"]
  B -->|yes| D{"Sent from<br/>this browser?<br/>liveMine"}
  D -->|no| E["Not possible"]
  D -->|yes| F["Firebase<br/>edit: PUT, keeps its time (liveEdit)<br/>delete: DELETE (liveDelete)"]
  C --> G["Update localStorage,<br/>redraw the bubble"]
  F --> G
  F --> H["Friend sees it at once"]
  C --> I["Friend sees it the next time<br/>their chat reloads"]
```

Known limit: an edit does not change the number of replies, so a friend with the chat already open does not see an edited AniList message until something else makes it reload.

## 7. Live chat

The secret key is made in the browser and sent once through AniList. Firebase only ever sees encrypted text (AES-GCM) in a room whose name is a hash of the key.

```mermaid
sequenceDiagram
  participant Y as You
  participant A as AniList
  participant F as Firebase
  participant R as Friend
  Note over Y,R: Turning it on (liveStart)
  Y->>Y: Make a random key
  Y->>A: Post the key in the private chat
  R->>A: Normal check finds the key
  Note over Y,R: Chatting (liveSend, liveStream)
  Y->>F: Encrypted message
  F-->>R: Pushed at once
  R->>R: Decrypt and show
  R->>F: Encrypted answer
  F-->>Y: Pushed at once
  Note over Y,R: After 5 quiet minutes (liveCopy)
  Y->>F: Claim the copy, so only one side does it
  Y->>A: Post all live messages as one reply
  Y->>F: Delete the copied messages
```

Either side can make the copy; here it is you. In a public chat the key goes to the other person as one private message instead.

## 8. Doing this on your own site

With your own site and database it gets much simpler. Most of the plugin's tricks exist because AniList is someone else's server.

```mermaid
flowchart LR
  A["Chat panel<br/>(browser)"] -->|"send, edit, delete"| B["Your server<br/>checks who is logged in"]
  B <--> C[("Your database")]
  A -->|"every few seconds:<br/>anything since my last check?"| B
  B -->|"new and changed messages"| A
```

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
