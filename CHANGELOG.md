# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.8.0] - 01 December 2026
- The SDK is now licensed under the Apache License 2.0 (previously MIT).
- `NeocortexSmartAgent.delayBetweenActions` pauses between the actions of one reply. 0 runs them back to back, as before.
- When the workspace runs out of credits, the editor and development builds tell the developer which plan fixes it and link to it: a console warning once per play, and an Upgrade dialog once per editor session. Release builds stay silent, so players never see it. Reads the `upgrade` field the API now sends with `insufficient_credits`; an older server still gets a link to the plans page.
- New `0 - Samples` scene in the samples: a launcher with a card for each sample, pickers for the character every sample uses and the question set the quiz plays (both loaded from your team), and the microphone. Each sample it opens gets a Back to Samples button (Escape), and the group sample gets your other characters as its cast. In the editor the samples open straight from the folder; for a build, right-click the Sample Launcher component and pick Add Samples To Build Settings.
- New `7 - Quiz Show Demo` sample: Cora hosts a quiz from your question set for one to four players at one screen. Pick who replies with the Reply As chips, type an answer or tap an option, and use Hint, Pass, Pass Everyone, Abort and Resync; the question card shows progress, the scene keyword and the final standings.
- Fixed lip sync with streamed speech: the mouth used to move only after a streamed line had finished playing. `NeocortexFaceAnimator` now starts with each line as it is heard, rests while the voice pauses or stops, and fits the words to the clip's real length when there is one.
- `NeocortexFaceAnimator` follows a `NeocortexQuizAgent` too (`quizAgent`, found above it when empty), so a quiz host's mouth moves with its lines. The quiz sample no longer drives the face by hand.
- Errors you can act on: `OnRequestError` on the Smart Agent, the Group Director, the Quiz Agent, `NeocortexUsageGate` and `ApiRequest` passes a `RequestError` with `status`, `code`, `message`, `timedOut` and `url`, and checks such as `IsRetryable()`, `IsOutOfCredits()`, `IsRateLimited()` and `IsUnauthorized()`. `WebRequest.LastRequestError` holds the last one. `OnRequestFailed` is unchanged.
- Lookups, history, transcription and speech are sent again once when they fail with a retryable error (503 `database_unavailable`, 504 `upstream_timeout`, a timeout), after 1.5 s (`RetryAttempts`, `RetryDelaySeconds`). Chat and quiz turns are never resent on their own.
- Added `NeocortexSmartAgent.OnUnhandledAction`, raised for an action with no handler registered.
- Added `NeocortexSmartAgent.StopSpeaking()`, which silences the character and drops queued input, and `Abort()`, which also cancels the turn in flight. A cancelled request no longer reports a failure.

## [0.7.3] - 07 October 2026
- Fixed recordings losing the start of short answers, which speech to text then misheard. `AudioClip.Trim()` no longer cuts the pauses out of the middle of a recording (it glued words together); it only trims silence at both ends and keeps a margin of it (`margin`, 0.25 s).
- `NeocortexAudioReceiver` on native platforms records into a short ring and keeps `leadIn` seconds (0.3 s) from before the voice crossed the threshold, so a soft first sound is not cut. It never reaches back before listening began.
- Added `NeocortexAudioReceiver.keepMicrophoneOpen`: the device keeps running between recordings, so the next one starts at once instead of waiting for the device to start.
- A recording no longer reads a 999 second clip when it ends; only the recorded part is copied.
- Added `NeocortexMicrophone.IsRecording`.

## [0.7.2] - 03 October 2026
- `Say(text, typed)` and `SayAs(id, text, typed)` tell the host an answer was typed, so a misspelling is judged as written rather than taken for a mishearing. `NeocortexQuizUI` sends its text box as typed.
- The quiz host's lines play as their voice arrives instead of after the whole clip (`streamHostSpeech`, on by default). The next line is fetched while the current one plays; an older server falls back to whole clips.
- Fixed a `MissingReferenceException` when the quiz host is destroyed mid-line.
- Added `ApiRequest.StreamedSpeechSupported`.
- `NeocortexQuizAgent.questionCount` and `questionOrder` set a run's length and order over the question set's defaults. `ApiRequest.BeginQuiz` takes them too.
- `NeocortexQuizAgent.participants` and `Begin(QuizParticipant[])` start a game with several players. `ChooseAs`, `Pass` and `PassAs` (a timeout) join `SayAs`.
- Held input is kept per player, so one player's answer no longer replaces another's.
- `PendingParticipants`, `AnsweredParticipants`, `Attempt`, `AttemptsLeft`, `HintGiven`, `LastIntent` and `OnPendingChanged` say where a round stands; `Resync()` restores them.
- A listener that throws no longer stops the quiz agent mid run, and a request cancelled on purpose or a quiz conflict the SDK handles is no longer logged as an error.

## [0.7.1] - 30 September 2026
- Quiz turns retry on `state_changed`.
- Added `NeocortexQuizAgent.LastErrorCode` and `OnCreditsExhausted`. Running out of credits keeps input closed until `Resync()`.
- `GenerateAudio` skips lines with nothing to speak instead of sending them.

## [0.7.0] - 21 September 2026
- Every request has a timeout and is disposed. `WebRequest.Abort()` no longer breaks later requests. `WebRequest.LastErrorCode` carries the API's error code.
- Cora ships as an FBX with its textures instead of a Draco glb. The glTFast and Draco dependencies are gone.

## [0.6.0] - 16 September 2026
- Characters start speaking as the voice arrives instead of waiting for the whole clip. First sound in well under a second, rather than two to four. Nothing to turn on; `Off` mode still returns a finished `AudioClip`, and an older server falls back automatically.
- Added `com.unity.cloud.gltfast` and `com.unity.cloud.draco` as dependencies. The sample scenes load Cora as a Draco-compressed glb, so without them the character is missing on import.
- Added `ApiRequest.GenerateAudioStream`, `ApiResponseType.Stream`, and a cancellation token on `WebRequest.Send`.

## [0.5.2] - 09 September 2026
- SpokenText field for STT backend.

## [0.5.1] - 20 August 2026
- Structured error handling with error codes and suppressed in-game chat error bubbles
- Unified `NeocortexAudioReceiver` into a single multiplatform component without duplicate backends
- Robust JSON enum deserialization with safe fallbacks for empty or unknown values

## [0.5.0] 29 July 2026
- API v3: unified base URL, per-speaker `lines` and stacked `actions` in every response
- Perception: each message carries the `NeocortexInteractable`s the character can sense, with stable ids and free-form name/value properties
- Targeted actions: every action is `{ name, targetId }`; register coroutine handlers with `agent.RegisterAction` and fire them on response, on speech start, or after the reply
- Group chat: `NeocortexGroupDirector` runs a cast of agents (`Send`, `SendTo`, `Continue`, `SendAudio`) and routes each reply to its own character
- `NeocortexChatUI` and `NeocortexGroupChatUI`: the whole conversation loop (input, bubbles, thinking indicator, mic handoff, history, errors) in one component
- `NeocortexAudioReceiver`: one microphone component for every platform, with permission handling and mic selection
- Auto voice input: an agent with a microphone listens, answers and re-arms by itself, so a lone Smart Agent is already a working conversation
- Chat lines: `chatLinesMode` (Off, Text, Single Audio, Per-Line Audio) delivers replies as ordered per-emotion messages paced by reading time, with `OnChatLineStarted`, `OnEmotionChanged`, `OnComposingNextLine` and `OnReplyFinished`
- Audio modes bring their own `AudioSource` and microphone, and degrade on their own when credits run low
- Account and usage endpoints, plus `NeocortexUsageGate` with credit/limit events and `CanUseSmartNPC`
- Chat history: `ChatHistoryEntry` carries speaker name, emotion and actions; `RequestChatHistory(limit, before)` pages backward; `loadHistoryOnStart` toggle
- Message avatars and per-sender colors in `NeocortexChatPanel`, and a custom message prefab can replace the built-in bubble
- Live microphone readout in the inspector: state, input level against the speech threshold, and the silence timeout draining to zero
- Character dropdown in the Smart Agent inspector, and a settings window that validates the API key
- One-click scaffolding: Hierarchy > Neocortex > Complete Text Chat / Complete Voice Chat
- Samples reorganized into one "Neocortex Samples" set: text, voice, actions, interactables, group chat and usage gating

## [0.4.9] 29 March 2026
- Json library reference bug fix

## [0.4.8] 2 March 2026
- Session Manager to cache multiple sessions IDs

## [0.4.7] 2 March 2026
- Conversation flow state in API response
- Player event logging

## [0.4.6] 28 January 2026
- Emotion in generated audio responses

## [0.4.5] - 7 January 2026
- Font overwrite support in Chat Panel and Chat Input
- Unity 6 support

## [0.4.4] - 25 October 2025
- Chat Panel CleanMessages method fix

## [0.4.3] - 28 September 2025
- Neocortex Interactable component for Spatial Awareness
- Metadata handling in ApiRequest

## [0.4.2] - 19 September 2025
- Push-to-Talk UI button fix
- Handle string errors coming from audio gen endpoint

## [0.4.1] - 16 August 2025
- Emotion Node support, ApiResponse and ChatResponse has emotion field for enum values
- Audio and Chat Samples are updated with emotion value debugging

## [0.4.0] - 30 July 2025
- Neocortex API V2 implementation in API Request class
- Neocortex Smart Agent, GetChatHistory, Clean Session ID and Get Session ID methods
- Text Chat History sample project
- Chat Panel, Clean Messages method

## [0.3.7] - 2 April 2025
- Audio trimming improved

## [0.3.6] - 28 March 2025
- Microphone Permission utility for mobile builds
- Mobile Audio Chat Test sample

## [0.3.5] - 26 March 2025
- Neocortex Audio Receiver microphone picker improvements

## [0.3.4] - 21 February 2025
- Webrequest progress property and cancellation support

## [0.3.3] - 18 February 2025
- Various UI Elements fixes
- Web Request class decoupling
- Writing Indicator for Chat Panel

## [0.3.2] - 12 February 2025
- Right-to-Left language support in Chat Panel

## [0.3.1] - 3 February 2025
- Microphone dropdown component
- Component and sample updates

## [0.3.0] - 21 January 2025
- WebGL audio support

## [0.2.0] - 6 December 2024
- API updates and request unification
- Audio receiver fixes
- Sample project updates

## [0.1.0] - 21 October 2024
- Initial Release
