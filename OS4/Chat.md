Key points:

- Chat groups (as in OS3) are managed by the backend. User groups can gain permissions to read or write chats within a chat group.
- There is the permission `chat.can_manage` to create/update/delete/sort chat groups. The management of those has nothing to do with read/write groups.
- The chat system is enabled on a per-meeting basis with `meeting/enable_chat`. This works for chat groups. For User2User chats, it is soft-disabled in the UI - the server cannot catch this currently.
- New in OS4:
  * Sorting of chat groups (`weight` field, action `chat_group.sort`)
  * Chat messages are managed by a separate service
  * User2User chat
  * Serverside persistence of read-status.
- To receive messages from a chat group, the user needs either `chat.can_manage` or he must be in at least one read group of the chat group.
- To send a message to a chat group, the user needs either `chat.can_manage` or he must be in at least one write group of the chat group.
- Sending and receiving messages to/from chat groups is only possible, if `meeting/enable_chat` is true.
- There must be a read-confirmation approach:
  * The client needs to know the number of unread messages per chat group/per user
  * The client needs to highlight unread messages of some kind
  * When a client read messages, this needs to be propagated to other clients, so that the messages there are marked as read (and the number displaying the amount of unread messages can be updated)
- Other things the chat server needs to manage:
  * Deletion of a single chat message: This is allowed for a user with `chat.can_manage` or if the request user is the message user
  * Clearing a group chat. This is allowed for a user with `chat.can_manage`.
  * Clearing a user chat. This is allowed for both participants of the chat.
