# Tokio TikTok Connector

Connect to a TikTok LIVE from Node and get its events: chat, gifts, likes, follows, viewers, super fans, battles, polls, goals and every other LIVE message type. It reconnects on its own, decodes only the messages you listen to, and types its events and errors. It is written from scratch, MIT-licensed, and has one runtime dependency (`ws`). It is the connector behind [Tokio](https://tokio.ialfaro.com).

## Install

```sh
yarn add @tokioapp/connector
```

Node 24 or later, Electron's main process included. The package is ESM only and ships its TypeScript types.

## Quick start

```ts
import { TikTokLiveConnection, isStreakEnd } from "@tokioapp/connector";

const connection = new TikTokLiveConnection("username");

connection.on("chat", (chat) => {
  console.log(`${chat.user?.nickname}: ${chat.content}`);
});
connection.on("gift", (gift) => {
  // A streak sends one event per update: count the one that ends it.
  if (isStreakEnd(gift)) {
    console.log(
      `${gift.user?.nickname} sent ${gift.repeatCount}x ${gift.gift?.name}`,
    );
  }
});
connection.on("like", (like) => {
  console.log(
    `${like.user?.nickname} liked ${like.count}x (${like.total} in total)`,
  );
});
connection.on("disconnected", ({ reason, willReconnect }) => {
  if (!willReconnect) console.log("stopped:", reason);
});

const { roomId } = await connection.connect();
console.log("connected to room", roomId);

// Later:
await connection.disconnect();
```

The username can be `name`, `@name` or a profile or LIVE URL. Attach listeners before `connect()` to miss no event. `connect()` rejects when the first connect fails ([Errors](#errors)); once connected, the connection reconnects by itself ([Reconnecting](#reconnecting)).

`connection.state` is `idle`, `connecting`, `connected`, `reconnecting` or `disconnected`, and `connection.roomId` the room id once known.

## Events

71 LIVE events, from 66 message types. `WebcastEvent` holds their names and `WebcastEventMap` types their payloads. A message is decoded only when one of the events it leads to has a listener, so listen only to what you use.

The fields of `linkMicBattleNotice`, `linkMicOpponentGifts`, `battleGameplay` and `anchorToolModification` were worked out from observed traffic, so they hold only what the traffic proved ([`PROTOCOL.md`](PROTOCOL.md), "Derived from traffic").

### Connection

| Event          | Fires when                                                                                                   | Payload             | Fields you'll use                         |
| -------------- | ------------------------------------------------------------------------------------------------------------ | ------------------- | ----------------------------------------- |
| `connected`    | The connection entered the room: after `connect()` and after each reconnect                                  | `ConnectedEvent`    | `roomId`, `reconnected`, `attempt`        |
| `disconnected` | An established connection ended (a failed first `connect()` rejects instead)                                 | `DisconnectedEvent` | `reason`, `willReconnect`, `error`        |
| `reconnecting` | A reconnect attempt is about to run                                                                          | `ReconnectingEvent` | `attempt`, `delayMs`, `reason`            |
| `error`        | A failure no promise reports: an undecodable message, a failed reconnect attempt. Logged when nobody listens | `ConnectorError`    | `code`, `message`, `retryable`            |
| `streamEnd`    | The LIVE ended or was suspended. The connection then stops                                                   | `StreamEndEvent`    | `action`: `ended` or `suspended`          |
| `raw`          | Every message before decoding, history included ([Raw messages](#raw-messages))                              | `RawMessage`        | `method`, `payload`, `msgId`, `isHistory` |

### Chat, reactions and moderation

| Event                | Fires when                                    | Payload                     | Fields you'll use                                       |
| -------------------- | --------------------------------------------- | --------------------------- | ------------------------------------------------------- |
| `chat`               | A comment                                     | `ChatMessage`               | `user`, `content`, `emotes`, `mentionUsers`             |
| `emote`              | A comment made of emotes only                 | `EmoteChatMessage`          | `user`, `emoteList`, `userIdentity`                     |
| `like`               | Likes                                         | `LikeMessage`               | `user`, `count`, `total`                                |
| `social`             | A follow or share, whatever its text key      | `SocialMessage`             | `user`, `common.displayText`, `shareType`, `action`     |
| `follow`             | A viewer followed the host                    | `SocialMessage`             | `user`, `followCount`, `targetUserId`                   |
| `share`              | A viewer shared the LIVE                      | `SocialMessage`             | `user`, `shareCount`, `shareTarget`                     |
| `imDelete`           | A moderator deleted comments                  | `ImDeleteMessage`           | `deleteMsgIds`, `deleteUserIds`                         |
| `roomPin`            | A message was pinned to the chat, or unpinned | `RoomPinMessage`            | `action`, `chatMessage`, `operator`, `pinMsgId`         |
| `questionNew`        | A new question in the Q&A                     | `QuestionNewMessage`        | `details.user`, `details.content`                       |
| `captionMessage`     | A live caption of what the host says          | `CaptionMessage`            | `content`, `definite`, `timestampMs`, `durationMs`      |
| `roomMessage`        | A message from the room, such as a welcome    | `RoomMessage`               | `content`, `scene`, `isWelcome`                         |
| `notice`             | A notice from TikTok, such as a warning       | `NoticeMessage`             | `content`, `noticeType`, `noticeTitle`, `noticeContent` |
| `system`             | A system message                              | `SystemMessage`             | `message`                                               |
| `liveIntro`          | The LIVE's intro text                         | `LiveIntroMessage`          | `content`, `user`                                       |
| `unauthorizedMember` | A viewer joined without an account            | `UnauthorizedMemberMessage` | `nickName`                                              |
| `msgDetect`          | A detection probe TikTok sends to clients     | `MsgDetectMessage`          | `dType`, `triggerBy`                                    |
| `toast`              | A toast TikTok shows                          | `ToastMessage`              | `displayDurationMillisecond`                            |
| `bottomMessage`      | A message shown at the bottom of the LIVE     | `BottomMessage`             | `content`, `bizType`                                    |
| `roomVerify`         | A verification request from TikTok            | `RoomVerifyMessage`         | `content`, `closeRoom`                                  |

### Gifts, money and membership

| Event                    | Fires when                                                             | Payload                         | Fields you'll use                                                                                                        |
| ------------------------ | ---------------------------------------------------------------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `gift`                   | A gift, once per streak update ([Gift streaks](#gift-streaks))         | `GiftMessage`                   | `user`, `gift` (`name`, `diamondCount`), `repeatCount`, `repeatEnd`                                                      |
| `member`                 | A viewer joined, or another membership change                          | `MemberMessage`                 | `user`, `actionId` (`MemberAction`), `operator`, `memberCount`                                                           |
| `subNotify`              | A subscription, or a subscription notice                               | `SubNotifyMessage`              | `user`, `subMonth`, `isSend` (gifted), `messageType` (`SubNotifyMessageType`)                                            |
| `subPinEvent`            | A subscription card was pinned or unpinned                             | `SubPinEventMessage`            | `actionType` (`SubPinAction`), `card.title.content`, `card.type` (`PinCardType`), `card.goalPinCard`                     |
| `barrage`                | A banner, whatever its text key (before `superFan` and `superFanJoin`) | `BarrageMessage`                | `user`, `msgType` (`BarrageType`), `content.key`, `userGradeParam.currentGrade`                                          |
| `superFan`               | A super fan banner                                                     | `BarrageMessage`                | `user`, `content.key`                                                                                                    |
| `superFanJoin`           | A viewer became a super fan                                            | `BarrageMessage`                | `user`                                                                                                                   |
| `envelope`               | A treasure chest                                                       | `EnvelopeMessage`               | `envelopeInfo`: `businessType` (`EnvelopeBusinessType`), `diamondCount`, `peopleCount`, `sendUserName`                   |
| `superFanBox`            | A super fan box (then emitted as `envelope` too)                       | `EnvelopeMessage`               | `envelopeInfo`: `superFanCount`, `diamondCount`, `sendUserName`                                                          |
| `giftBroadcast`          | A gift broadcast across rooms                                          | `GiftBroadcastMessage`          | `fromUserId`, `notify` (`content`, `user`)                                                                               |
| `roomNotify`             | A notice shown in the room, such as a big gift elsewhere               | `RoomNotifyMessage`             | `content`, `user`, `notifyType`, `fromUserId`                                                                            |
| `goalUpdate`             | A LIVE goal was set or progressed                                      | `GoalUpdateMessage`             | `goal.description`, `goal.subGoals` (`progress`, `target`), `contributorDisplayId`, `updateSource` (`GoalMessageSource`) |
| `viewerPicksUpdate`      | A viewer picks round changed                                           | `ViewerPicksUpdateMessage`      | `info.giftPickList` (`giftPick`, `score`), `info.status`, `updateType`                                                   |
| `hourlyRank`             | The hourly rank's rewards                                              | `HourlyRankRewardMessage`       | `winners` (`userId`, `assetId`, `notify`)                                                                                |
| `giftPrompt`             | A prompt about gifting, such as a spending block                       | `GiftPromptMessage`             | `title`, `body`, `blockNumDays`                                                                                          |
| `giftPanelUpdate`        | The gift panel changed                                                 | `GiftPanelUpdateMessage`        | `roomId`, `timestamp`                                                                                                    |
| `giftDynamicRestriction` | A gift's restrictions changed                                          | `GiftDynamicRestrictionMessage` | `common` (nothing else is decoded)                                                                                       |
| `guide`                  | A guide TikTok shows, such as a gift suggestion                        | `GuideMessage`                  | `giftId`, `description`, `guideType`, `scene`                                                                            |
| `boostCard`              | Boost cards                                                            | `BoostCardMessage`              | `cards` (`cardId`, `taskSource`, `taskId`)                                                                               |

### Link-mic and battles

| Event                       | Fires when                                                      | Payload                     | Fields you'll use                                                                                                                                |
| --------------------------- | --------------------------------------------------------------- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `linkMicBattle`             | A battle between hosts started, changed or ended                | `LinkMicBattle`             | `battleId`, `action` (`BattleAction`), `anchorsInfo`, `battleResult`                                                                             |
| `linkMicArmies`             | The scores of a battle changed                                  | `LinkMicArmies`             | `battleId`, `armies` (per host: `hostScore`, `userArmies`), `triggerReason`                                                                      |
| `linkMicBattlePunishFinish` | A battle's punishment ended                                     | `LinkMicBattlePunishFinish` | `battleId`, `reason` (`PunishFinishReason`)                                                                                                      |
| `linkMicBattleTask`         | A battle task started, progressed or settled                    | `LinkMicBattleTask`         | `taskMessageType`, `taskUpdate`, `taskSettle`, `battleId`                                                                                        |
| `linkMicFanTicketMethod`    | The fan tickets of a link changed                               | `LinkMicFanTicketMethod`    | `fanTicketRoomNotice.userFanTicket`, `fanTicketRoomNotice.totalLinkmicFanTicket`                                                                 |
| `linkMicMethod`             | A link-mic signal of the older kind                             | `LinkMicMethod`             | `messageType`, `userId`, `linkedUsers`, `replyType`                                                                                              |
| `linkMessage`               | A multi-guest link changed: invitations, replies, joins, leaves | `LinkMessage`               | `messageType`, `inviteContent`, `enterContent`, `leaveContent`                                                                                   |
| `linkLayer`                 | A link changed, in the newer link layer                         | `LinkLayerMessage`          | `messageType` (`LinkLayerMessageType`), `channelId`, `inviteContent`, `listChangeContent`, `groupChangeContent` (`GroupStatus`, `GroupJoinType`) |
| `linkState`                 | The state of a link's users                                     | `LinkStateMessage`          | `stateType` (`LinkStateType`), `channelId`, `userStates`                                                                                         |
| `linkMicBattleItemCard`     | A battle card was used or awarded                               | `LinkMicBattleItemCard`     | `battleId`, `msgType` (`BattleCardMsgType`)                                                                                                      |
| `linkMicLayoutState`        | A link's layout changed                                         | `LinkMicLayoutStateMessage` | `channelId`, `scene`, `version`                                                                                                                  |
| `linkMicBattleNotice`       | A notice TikTok shows during a battle                           | `LinkMicBattleNotice`       | `noticeType` (`BattleNoticeType`), `commonGuide.displayText`                                                                                     |
| `linkMicOpponentGifts`      | A viewer sent a gift to another host of the battle              | `LinkMicOpponentGifts`      | `battleId`, `fromUserId`, `giftToUserId`, `giftId`, `giftPrice`, `repeatCount`                                                                   |
| `battleGameplay`            | A gameplay of a battle changed, such as an ice showdown         | `BattleGameplayMessage`     | `battleId`, `iceShowdownInfo` (`settingType`, `promptTimeMs`, `startTimeMs`)                                                                     |

### Room, ranks, polls, shopping and system

| Event                    | Fires when                                            | Payload                         | Fields you'll use                                                     |
| ------------------------ | ----------------------------------------------------- | ------------------------------- | --------------------------------------------------------------------- |
| `controlMessage`         | The LIVE's state changed: paused, resumed, ended      | `ControlMessage`                | `action`, `tips`, `extra`, `punishInfo`                               |
| `roomUser`               | Viewer counts and the top viewers                     | `RoomUserMessage`               | `total` (watching now), `totalUser` (so far), `ranks`                 |
| `perception`             | A violation notice to the host                        | `PerceptionMessage`             | `dialog`, `punishInfo`                                                |
| `rankUpdate`             | The host's ranks changed                              | `RankUpdateMessage`             | `updates`, `opType`                                                   |
| `rankText`               | A rank notice shown in the chat                       | `RankTextMessage`               | `content`, `scene`, `rankType`, `curUserId`                           |
| `gameRankNotify`         | A game rank notice                                    | `GameRankNotifyMessage`         | `msgType`, `notifyText`                                               |
| `pollMessage`            | A poll started, changed or ended                      | `PollMessage`                   | `pollId`, `startContent`, `updateVotesContent`, `endContent`          |
| `oecLiveShopping`        | A shopping event: a product pinned, the product count | `OecLiveShoppingMessage`        | `actionType`, `popProduct`, `productSnapShot`, `liveProductNumber`    |
| `capsule`                | A capsule (a small prompt) TikTok shows               | `CapsuleMessage`                | `desc`, `type`, `scene`, `subScene`                                   |
| `marqueeAnnouncement`    | A marquee announcement                                | `MarqueeAnnouncementMessage`    | `messageScene`                                                        |
| `speaker`                | A speaker message                                     | `SpeakerMessage`                | `common` only                                                         |
| `inRoomBanner`           | An in-room banner                                     | `InRoomBannerMessage`           | `common` only                                                         |
| `accessControl`          | An access control, such as a captcha                  | `AccessControlMessage`          | `captcha`                                                             |
| `accessRecall`           | Access was revoked or restored                        | `AccessRecallMessage`           | `status`, `duration`, `endTime`, `punishInfo`                         |
| `partnershipDropsUpdate` | A game partnership's drops changed                    | `PartnershipDropsUpdateMessage` | `changeMode`, `dropsId`, `taskId`, `eventId`                          |
| `partnershipGameOffline` | Partnership games went offline                        | `PartnershipGameOfflineMessage` | `offlineGameList`                                                     |
| `partnershipPunish`      | A partnership punishment                              | `PartnershipPunishMessage`      | `punishInfo`                                                          |
| `liveGameIntro`          | The LIVE's game intro                                 | `LiveGameIntroMessage`          | `content`, `hasRankInfo`                                              |
| `anchorToolModification` | A host changed a tool, such as a camera filter        | `AnchorToolModificationMessage` | `modification` (`userId`, `name`, `startTime`, `endTime`, `duration`) |

### Constants

Enum fields are plain numbers, since TikTok may send values nothing names yet. The known values have named constants, documented on each field:

- Users and emotes: `BadgeSceneType` (a badge's `sceneType`), `FansClubStatus` (`fansClub.data.status`), `PayStatus` (`subscribeInfo.status`), `PunishTypeId` (`punishInfo.punishTypeId`), `AuditStatus`, `EmoteType` and `EmoteScene` (an emote's `auditStatus`, `emoteType` and `emoteScene`).
- Chat: `CommentTag` (`chat.commentTag`), `PinAction` (`roomPin.action`), `BottomBizType` (`bottomMessage.bizType`).
- Gifts and membership: `MemberAction` (`UNKNOWN` 0, `JOINED` 1, `SUBSCRIBED` 3, for `member.actionId`), `EnvelopeBusinessType` (`envelopeInfo.businessType`, `SUPER_FAN_BOX` 19 among them), `BarrageType`, `SubscribeType`, `OldSubscribeStatus`, `SubscribingStatus`, `SubNotifyMessageType`, `SubGiftSource`, `ExhibitionType`, `SubPinAction`, `PinCardType`, `PinCardTextType`, `GoalMessageSource`.
- Link-mic and battles: `BattleAction`, `BattleStatus`, `BattleResult`, `BattleType`, `ArmiesTriggerReason`, `PunishFinishReason`, `BattleTaskMessageType`, `BattleTaskResult`, `BattleCardMsgType`, `BattleNoticeType`, `IceShowdownSetting`, `LinkLayerMessageType`, `GroupStatus`, `GroupJoinType`, `LinkScene`, `LinkerMode`, `LinkerUserType`, `KickoutReason`, `AgreeStatus`, `LinkListStatus`, `LinkRoleType`, `LinkType`, `MuteStatus`, `MediaState`, `LinkStateType`, `OnlineUserState`, `LinkmicReplyType`, `GuestMicCameraManageOp`.
- Room: `ControlAction` (`UNKNOWN` 0, `PAUSED` 1, `UNPAUSED` 2, `STREAM_ENDED` 3, `STREAM_SUSPENDED` 4, for `controlMessage.action`; 3 and 4 are also a `streamEnd`), `ProfitRankType`, `RankOpType`, `ClassType`, `RankTextScene`, `GameRankMsgType`, `PollKind`, `PollEndType`, `PerceptionIconType`, `PartnershipChangeMode`, `OfflineType`.

```ts
import { MemberAction, WebcastEvent } from "@tokioapp/connector";

connection.on(WebcastEvent.MEMBER, (member) => {
  if (member.actionId === MemberAction.JOINED) {
    console.log(`${member.user?.nickname} joined`);
  }
});
```

### Payloads

LIVE payloads are plain objects you can `JSON.stringify`:

- 64-bit ids (`userId`, `msgId`, `roomId`, `giftId`, `groupId`, `createTime`) are decimal strings, counters are numbers. No `bigint`.
- Fields TikTok leaves out hold their defaults (`""`, `0`, `"0"`, `false`, `[]`). Nested objects it leaves out (`user`, `gift`, `common`) are `undefined`, hence the `?.`.
- `user` is a `User`: `userId`, `nickname` (the display name), `displayId` (the handle, without `@`), `avatarThumb.urlList` and `badgeList` (each badge with its `sceneType`), plus `followInfo`, `payGrade`, `fansClub`, `userAttr`, `subscribeInfo` and `fansClubInfo` when TikTok sends them. `userIdentity` says whether they follow, subscribe to or moderate the host.
- `common`, on every LIVE payload, holds the message's `msgId`, `createTime` and `displayText`.

### Gift streaks

A gift of type 1 (`isStreakable(gift)`) can be sent in a streak. Each update is its own `gift` event with a growing `repeatCount`, and one more with `repeatEnd: true` ends it, even for a single gift. Other gifts arrive once. `isStreakEnd(gift)` is `true` for the event to count: its `repeatCount` is the final one.

## Options

`new TikTokLiveConnection(username, options)`. Every option is optional.

| Option                | Default             | What it does                                                                                                                                               |
| --------------------- | ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `signer`              | `new EulerSigner()` | Signs the WebSocket connection ([Signing](#signing))                                                                                                       |
| `session`             | none                | `{ sessionId, ttTargetIdc? }`: a logged-in TikTok web session, sent to TikTok as cookies, never to Euler Stream. Some LIVEs (age-restricted ones) need one |
| `roomId`              | looked up           | The room id, when you know it: skips the username lookup                                                                                                   |
| `processInitialData`  | `false`             | Also emit the backlog TikTok sends on connect (recent comments)                                                                                            |
| `reconnect`           | see below           | `Partial<ReconnectOptions>`, or `false` to never reconnect ([Reconnecting](#reconnecting))                                                                 |
| `heartbeatIntervalMs` | `10000`             | How often to send a heartbeat                                                                                                                              |
| `idleTimeoutMs`       | `30000`             | Reconnect when no frame arrives for this long. `0` turns it off                                                                                            |
| `connectTimeoutMs`    | `20000`             | How long the WebSocket may take to open and enter the room                                                                                                 |
| `requestTimeoutMs`    | `10000`             | How long each HTTP request to TikTok, and each signer call but the signed connect, may take                                                                |
| `signTimeoutMs`       | `requestTimeoutMs`  | How long a signed connect may take: the signer's `fetchConnect`, for the socket and for a reconnect's gap                                                  |
| `dedupeSize`          | `2048`              | How many recent message ids to remember, to drop duplicates. `0` keeps none                                                                                |
| `clientParams`        | none                | Query parameters to add or replace in every request to TikTok and the WebSocket URL                                                                        |
| `headers`             | none                | Headers to add or replace in every request to TikTok and the WebSocket                                                                                     |
| `fetch`               | global `fetch`      | The `fetch` for HTTP requests, to instrument or route them                                                                                                 |
| `signal`              | none                | An `AbortSignal` that stops the connection for good (`disconnected` with reason `aborted`)                                                                 |
| `logger`              | `consoleLogger`     | Where the library logs ([Logging](#logging))                                                                                                               |

The constructor throws a `RangeError` for a number out of range (times go up to 2147483647 ms, about 24.8 days, the longest a Node timer waits) and a `TypeError` for a `roomId` that isn't numeric. `DEFAULT_OPTIONS` holds the defaults.

When TikTok changes something before a release fixes it, `clientParams` and `headers` can override the defaults the library sends.

There is no proxy option yet: `fetch` can route the HTTP requests (through an undici `ProxyAgent`, say), but the WebSocket always connects directly.

### Logging

A logger is `(level, message, data?) => void`: `level` is `debug`, `info`, `warn` or `error`, and `data` holds details such as ids, counts and the `error`. Pass your own function, or `createConsoleLogger` to change what the default, `consoleLogger`, prints (warnings and errors, to the console):

```ts
import { Console } from "node:console";
import { createConsoleLogger, TikTokLiveConnection } from "@tokioapp/connector";

const connection = new TikTokLiveConnection("username", {
  logger: createConsoleLogger({
    level: "info", // connects, reconnects and stops too; "debug" adds every request and frame
    console: new Console(process.stderr), // optional: leaves stdout alone
  }),
});
```

## Reconnecting

Once connected, the connection reconnects by itself when the WebSocket closes or errors, when no frame arrives for `idleTimeoutMs`, or when a retryable signer failure interrupts a reconnect. A drop goes like this:

1. `disconnected`, with the reason and `willReconnect: true`.
2. `reconnecting`, with the attempt number and the wait.
3. `connected`, with `reconnected: true`, once back in the room.

- **Waits:** with `d = min(maxDelayMs, baseDelayMs * factor ** (n - 1))`, attempt `n` waits a random time from `d / 2` up to `d`, at least `minDelayMs`, and at least what a `RateLimitError` asks for. With the defaults, the first five attempts wait at least 1, 1, 2, 4 and 8 seconds. The count starts over after each successful reconnect.
- **Signer requests:** every attempt is one, and Euler Stream allows 5 a minute without an API key. Once back in the room, a second one, with the last cursor, gets the messages sent while the connection was away (the gap). `resume: false` skips it and delivers only the room's recent backlog: choose it when signs are scarce.
- **Duplicates** are dropped.

```ts
const connection = new TikTokLiveConnection("username", {
  reconnect: { maxAttempts: Infinity, maxDelayMs: 60_000 },
});

connection.on("reconnecting", ({ attempt, delayMs, reason }) => {
  console.log(`dropped (${reason}), attempt ${attempt} in ${delayMs} ms`);
});
```

| `reconnect`            | Default | What it does                                                                                                                  |
| ---------------------- | ------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `maxAttempts`          | `10`    | Attempts before giving up. `Infinity` never gives up, `0` never reconnects (like `reconnect: false`)                          |
| `baseDelayMs`          | `1000`  | The wait ceiling of the first attempt                                                                                         |
| `maxDelayMs`           | `30000` | The largest wait ceiling                                                                                                      |
| `minDelayMs`           | `1000`  | The shortest wait, whatever the jitter draws (at most `maxDelayMs`). Lower it only with a signer that has no tight rate limit |
| `factor`               | `2`     | How much the ceiling grows per attempt                                                                                        |
| `checkLiveBeforeRetry` | `true`  | Check that the room is still LIVE before each attempt. If it isn't, emit `streamEnd` and stop                                 |
| `resume`               | `true`  | Get the messages of the gap after a reconnect, at the cost of a second sign                                                   |

The connection stops for good, with `disconnected` and `willReconnect: false`, for these reasons:

| `reason`                     | When                                                                                                                                                        |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `user`                       | You called `disconnect()`                                                                                                                                   |
| `streamEnd`                  | The LIVE ended or was suspended, or a reconnect's live check found it offline. `streamEnd` comes first                                                      |
| `giveUp`                     | The attempts ran out. `error` is a `ReconnectGiveUpError` whose `cause` is the last attempt's error                                                         |
| `aborted`                    | The `signal` option aborted                                                                                                                                 |
| `signError`                  | A reconnect attempt failed before the socket opened, in a way retrying can't fix: the signer (a rejected API key, say), the room lookup or the signed batch |
| `wsClose`, `wsError`, `idle` | The connection dropped, with `reconnect: false` or `maxAttempts: 0`                                                                                         |

The first `connect()` is never retried: it rejects, and you decide.

## Errors

Everything the library throws, rejects with or emits is a `ConnectorError`:

- `code`: what went wrong, as a stable string (`ERROR_CODES` lists them). Branch on it, not on `message`, which is for people.
- `retryable`: whether trying again later can help.
- `cause`: the underlying error, when there is one.

| Class                                 | `code`              | When                                                                          | Retryable          | Also has                                              |
| ------------------------------------- | ------------------- | ----------------------------------------------------------------------------- | ------------------ | ----------------------------------------------------- |
| `InvalidUsernameError`                | `INVALID_USERNAME`  | The constructor got something that isn't a username                           | no                 |                                                       |
| `RoomNotFoundError`                   | `ROOM_NOT_FOUND`    | No lookup found the user's room: no such user, or TikTok blocked every lookup | no                 |                                                       |
| `OfflineError`                        | `OFFLINE`           | The user exists but isn't LIVE                                                | no                 | `roomId`                                              |
| `HttpError`                           | `HTTP`              | TikTok answered with an unexpected status or body                             | for 429 and 5xx    | `status`                                              |
| `SignError`                           | `SIGN_FAILED`       | The signer failed or couldn't be reached                                      | except 401 and 403 | `status`, `requestId`                                 |
| `RateLimitError` (a `SignError`)      | `RATE_LIMITED`      | The signer's rate limit                                                       | yes                | `retryAfterMs`                                        |
| `PremiumFeatureError` (a `SignError`) | `PREMIUM_REQUIRED`  | The signer needs a paid plan for this request                                 | no                 |                                                       |
| `TimeoutError`                        | `TIMEOUT`           | A request, the socket opening, or a silent stream took too long               | yes                | `phase`: `request`, `sign`, `connect`, `idle`         |
| `WebSocketError`                      | `WEBSOCKET`         | The socket failed to open, errored or closed                                  | yes                | `closeCode`, `status` (an HTTP answer to the upgrade) |
| `ProtocolError`                       | `PROTOCOL`          | TikTok or the signer sent data the library can't read                         | yes                |                                                       |
| `AbortError`                          | `ABORTED`           | The `signal` aborted, or `disconnect()` interrupted the call                  | no                 |                                                       |
| `ReconnectGiveUpError`                | `RECONNECT_GAVE_UP` | Every reconnect attempt failed                                                | no                 | `attempts`                                            |

Plain `ConnectorError`s carry the other codes: `INVALID_STATE` (`connect()` while connecting or connected), `NETWORK` (a request failed before any response), `GIFTS_UNAVAILABLE` (`fetchGifts()`) and `INTERNAL` (a bug: please report it).

Telling the usual first-connect failures apart:

```ts
import { RateLimitError, isConnectorError } from "@tokioapp/connector";

try {
  await connection.connect();
} catch (error) {
  if (!isConnectorError(error)) throw error;
  if (error.code === "OFFLINE") {
    console.log("Not LIVE right now");
  } else if (error.code === "ROOM_NOT_FOUND") {
    console.log("No such user, or TikTok blocked the lookup");
  } else if (error instanceof RateLimitError) {
    console.log(
      `Rate limited, retry in ${Math.ceil((error.retryAfterMs ?? 60_000) / 1000)} s`,
    );
  } else {
    console.log(
      `${error.code}: ${error.message}`,
      error.retryable ? "(try again later)" : "",
    );
  }
}
```

`isConnectorError()` also recognizes an error from another copy of the library, which `instanceof` misses. After the first connect, failures go to the `error` event (or the logger, when nobody listens) and to `disconnected`'s `error`.

## Signing

TikTok only accepts the WebSocket connection with a signed request, and signing takes a service. The default `Signer` is `EulerSigner`, for [Euler Stream](https://www.eulerstream.com). Its limits are low without an API key. With one:

```ts
import { EulerSigner, TikTokLiveConnection } from "@tokioapp/connector";

const connection = new TikTokLiveConnection("username", {
  signer: new EulerSigner({ apiKey: process.env.EULER_API_KEY }),
});
```

- The key only travels in the `x-api-key` header, never in a URL, so it stays out of access logs.
- The library reads no environment variable: pass the key yourself. Each signer has its own key.
- `host` picks another Euler Stream server, and `client` sets the `client` parameter Euler Stream uses for its metrics.

To sign with another service, implement `Signer`. Only `fetchConnect` is required:

```ts
import { RateLimitError, SignError, type Signer } from "@tokioapp/connector";

const signer: Signer = {
  async fetchConnect({ roomId, cursor }, { fetch, signal, userAgent }) {
    const url = new URL(`https://signer.example.com/rooms/${roomId}/connect`);
    url.searchParams.set("cursor", cursor);
    url.searchParams.set("user_agent", userAgent);
    // No try/catch needed: what fetch throws becomes the library's error.
    const response = await fetch(url, { signal });
    if (response.status === 429) {
      throw new RateLimitError("The signer is rate limited", {
        retryAfterMs: Number(response.headers.get("retry-after") ?? 60) * 1000,
      });
    }
    if (!response.ok) {
      throw new SignError(`The signer answered ${response.status}`, {
        status: response.status,
      });
    }
    return {
      body: new Uint8Array(await response.arrayBuffer()),
      cookies: response.headers.get("x-set-tt-cookie")?.split("; ") ?? [],
    };
  },
};

const connection = new TikTokLiveConnection("username", { signer });
```

- `body` is the signed connect: TikTok's protobuf `ProtoMessageFetchResult` (the first messages, the cursor, the push server and its parameters). `cookies` are the `name=value` pairs to send on the WebSocket. `roomId`, `requestId` and `agentId` are optional.
- Make requests with the context's `fetch` and `signal`, so that `disconnect()` cancels them. The connection runs every call within `timeoutMs`, after which it fails with a `TimeoutError` (phase `sign`). To also cancel the request then, pass `AbortSignal.any([signal, AbortSignal.timeout(timeoutMs)])`.
- The connection converts what a signer throws: `fetch`'s `AbortError` and `TimeoutError` become the library's, and anything else (a network failure, a bug) a retryable `SignError` with the original as `cause`.
- Throw the library's errors for the service's own answers: `RateLimitError` (with `retryAfterMs`, the connection waits at least that long), `PremiumFeatureError`, or `SignError` with the `status` (`retryable` is `false` for 401 and 403, and a 4xx makes the connection look the room id up again before its next attempt).
- `sessionCookies` holds the TikTok session when the connection has one. Whoever gets it can act as that account: only send it to a third party when your user asked for it.
- `resolveRoomId`, `fetchRoomInfo` and `fetchGifts` are optional fallbacks for when TikTok refuses the library's own requests. Return `null` when the service has no answer.

[`PROTOCOL.md`](PROTOCOL.md) describes every request in detail.

## Gifts

```ts
await connection.connect();

const { gifts, source } = await connection.fetchGifts();
console.log(`${gifts.length} gifts from the ${source} list`);
const rose = gifts.find((gift) => gift.name === "Rose"); // { id, name, diamondCount, image }
```

`fetchGifts()` tries three sources in order and says which one answered:

| `source` | The list                                                                                                             | Needs                                                |
| -------- | -------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| `room`   | The LIVE's own gift list, from TikTok                                                                                | A room id: after `connect()`, or the `roomId` option |
| `signer` | The signer's list for the room (`signer.fetchGifts`)                                                                 | A room id, and a signer that has one                 |
| `region` | TikTok's list for a region and language: `fetchGifts({ region: "MX", language: "es-MX" })`, default `US` and `en-US` | Nothing                                              |

A source that fails or returns no gift hands over to the next. It rejects with code `GIFTS_UNAVAILABLE` only when every source failed (each one's error is in its `cause`), and with an `AbortError` when the `signal` option aborts. `disconnect()` doesn't stop it.

## Raw messages

The `raw` event gets every message before decoding, including any type no other event covers (one TikTok added after this release, say):

```ts
connection.on("raw", ({ method, msgId, payload }) => {
  if (method === "WebcastSomeNewMessage") save(msgId, payload.slice());
});
```

- It fires for every message that isn't a duplicate, history included, before the other events.
- `payload` is the protobuf message, as a view into the received frame: copy it (`payload.slice()`) to keep it. Decode it with any protobuf library; [`PROTOCOL.md`](PROTOCOL.md) lists the field numbers the library reads.
- `raw` alone decodes nothing, except the control message that ends a LIVE, which is always decoded.

## Scripts

These run from a clone of the repository; they aren't in the package. The ones that connect need the network and a user who is LIVE now, and sign with `EULER_API_KEY` when it's set. All but `yarn example` list their flags with `--help`.

| Command                                            | What it does                                                                                                                          |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `yarn example <username> [seconds]`                | Watch a LIVE from the terminal, with [`examples/live.ts`](examples/live.ts)                                                           |
| `yarn smoke <username> --drop-after 10 --gifts`    | Check the library against a real LIVE: the events, a reconnect after a dropped socket, and the gift list                              |
| `yarn capture <username> --seconds 60 --anonymize` | Record a LIVE's raw messages into `captures/`                                                                                         |
| `yarn inspect <capture.json> [--method <name>]`    | Print a capture's fields straight from the protobuf wire format, offline: how to work out a message no reference describes            |
| `yarn replay <capture.json> [--samples]`           | Run a capture through the library, offline, and print its events, the methods no event covers and every message that failed to decode |

A capture holds no cookies, session or API key, but its payloads keep viewers' nicknames and comments: `--anonymize` only drops the username.

## Compared with tiktok-live-connector

Tokio used [tiktok-live-connector](https://github.com/zerodytrash/TikTok-Live-Connector) before this library. Compared with its 2.4.0 release, the last one under MIT:

|                      | `@tokioapp/connector`                                                                                | tiktok-live-connector 2.4.0                                                                       |
| -------------------- | ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| License              | MIT                                                                                                  | MIT (2.4.1 and later: AGPL-3.0-only)                                                              |
| Runtime dependencies | 1: `ws`                                                                                              | 6: `got`, `ws`, `@bufbuild/protobuf`, `tiktok-live-proto`, `typed-emitter` and Euler Stream's SDK |
| Node                 | 24 and later                                                                                         | 20 and later                                                                                      |
| Reconnecting         | Built in: backoff with jitter, resumes from the cursor, drops duplicates, reconnects a silent stream | Call `connect()` again yourself                                                                   |
| Decoding             | Lazy: only the messages you listen to                                                                | Every known message type, unless configured to skip it                                            |
| Events               | 71 LIVE events from 66 message types, plus `raw`                                                     | Over 60: polls, battles, questions, goals and more                                                |
| Signer API key       | Per signer, sent only in the `x-api-key` header                                                      | The `signApiKey` option, written to a global config, or `SIGN_API_KEY`                            |
| Only there           |                                                                                                      | Sending chat messages, the mobile connection, proxy settings for its HTTP and WebSocket clients   |

## License

MIT, see [`LICENSE`](LICENSE). The protocol was learned from the MIT releases of [TikTok-Live-Connector](https://github.com/zerodytrash/TikTok-Live-Connector) (2.4.0) and [TikTok-Webcast-Protobuf](https://github.com/isaackogan/TikTok-Webcast-Protobuf) (0.2.3); no code was copied. [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) has the credits and the online services the library talks to. This project isn't affiliated with TikTok or Euler Stream.
