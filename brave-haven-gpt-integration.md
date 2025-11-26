# 🏗️ ARCHITECTURE DIAGRAMS

## **SYSTEM ARCHITECTURE OVERVIEW**

```
┌─────────────────────────────────────────────────────────────────┐
│                         FLUTTER APP                              │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │                    PRESENTATION LAYER                       │ │
│  │                                                             │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐    │ │
│  │  │ Chat Screen  │  │ Message      │  │ Voice Recorder  │    │ │
│  │  │              │  │ Bubbles      │  │ Widget          │    │ │
│  │  └──────────────┘  └──────────────┘  └─────────────────┘    │ │
│  │           │                │                  │             │ │
│  │           └────────────────┴──────────────────┘             │ │
│  │                          │                                  │ │
│  │                    ┌─────▼─────┐                            │ │
│  │                    │  Cubit    │                            │ │
│  │                    │  (State)  │                            │ │
│  │                    └─────┬─────┘                            │ │
│  └──────────────────────────┼──────────────────────────────  ┬─┘ │
│                             │                                │   │
│  ┌──────────────────────────▼──────────────────────────────▼─┐   │
│  │                     DOMAIN LAYER                            │ │
│  │                                                             │ │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐     │ │
│  │  │ Send     │  │ Send     │  │ Load     │  │ Get      │     │ │
│  │  │ Text     │  │ Voice    │  │ Conv     │  │ Summary  │     │ │
│  │  │ UseCase  │  │ UseCase  │  │ UseCase  │  │ UseCase  │     │ │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘     │ │
│  │       └─────────────┴──────────────┴─────────────┘          │ │
│  │                          │                                  │ │
│  │                    ┌─────▼─────┐                            │ │
│  │                    │Repository │                            │ │
│  │                    │ Interface │                            │ │
│  │                    └─────┬─────┘                            │ │
│  └──────────────────────────┼────────────────────────────────  ┘ │
│                             │                                    │
│  ┌──────────────────────────▼────────────────────────────────  ┐ │
│  │                     DATA LAYER                              │ │
│  │                                                             │ │
│  │  ┌──────────────────┬────────────────────┬───────────────┐  │ │
│  │  │ Local Datasource │ Remote Datasource  │ Firestore DS  │  │ │
│  │  │   (SQLite)       │  (Firebase Fn)     │  (Sync)       │  │ │
│  │  └────────┬─────────┴─────────┬──────────┴───────┬───────┘  │ │
│  └───────────┼───────────────────┼──────────────────┼────────┘   │
└──────────────┼───────────────────┼──────────────────┼──────────  ┘
               │                   │                  │
               ▼                   ▼                  ▼
         ┌──────────┐      ┌─────────────┐    ┌──────────┐
         │  SQLite  │      │  Firebase   │    │Firestore │
         │ Database │      │  Functions  │    │  (Cloud) │
         └──────────┘      └──────┬──────┘    └──────────┘
                                  │
                                  ▼
                          ┌──────────────┐
                          │   OpenAI     │
                          │   ChatGPT    │
                          │   Whisper    │
                          └──────────────┘
```

---

## **MESSAGE FLOW - TEXT MESSAGE**

```
┌─────────────────────────────────────────────────────────────────┐
│ 1. USER TYPES MESSAGE                                           │
│    "I'm exhausted after talking to him"                         │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ 2. SAVE TO LOCAL SQLITE                                         │
│    ┌───────────────────────────────────────────────────────── ┐ │
│    │ message_id: uuid                                         │ │
│    │ sender: 'user'                                           │ │
│    │ content: "I'm exhausted..."                              │ │
│    │ is_synced: false                                         │ │
│    │ timestamp: 2025-11-26T10:30:00Z                          │ │
│    └───────────────────────────────────────────────────────── ┘ │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ 3. LOAD CONVERSATION HISTORY FROM SQLITE                        │
│    [Previous messages for context]                              │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ 4. CALL FIREBASE FUNCTION                                       │
│    POST /analyzeConversation                                    │
│    {                                                            │
│      "message_type": "text",                                    │
│      "content": "I'm exhausted...",                             │
│      "conversation_history": [...],                             │
│      "user_green_flags": ["supportive"],                        │
│      "user_red_flags": ["dismissive"]                           │
│    }                                                            │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ 5. FIREBASE FUNCTION PROCESSES                                  │
│    ┌──────────────────────────────────────────────────────── ┐  │
│    │ • Build system prompt with user flags                   │  │
│    │ • Add conversation history                              │  │
│    │ • Add user's new message                                │  │
│    │ • Call ChatGPT API                                      │  │
│    │ • Analyze response for patterns                         │  │
│    └──────────────────────────────────────────────────────── ┘  │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ 6. CHATGPT GENERATES RESPONSE                                   │
│    "I hear how exhausting this feels. Having to repeatedly      │
│     explain yourself can be really draining..."                 │
│                                                                 │
│    message_type: "normal" (or "pattern_alert" if detected)      │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ 7. FIREBASE FUNCTION RETURNS                                    │
│    {                                                            │
│      "response": "I hear how exhausting...",                    │
│      "message_type": "normal"                                   │
│    }                                                            │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ 8. SAVE AI RESPONSE TO LOCAL SQLITE                             │
│    ┌───────────────────────────────────────────────────────── ┐ │
│    │ message_id: uuid                                         │ │
│    │ sender: 'ai'                                             │ │
│    │ content: "I hear how exhausting..."                      │ │
│    │ message_type: "normal"                                   │ │
│    │ is_synced: false                                         │ │
│    │ timestamp: 2025-11-26T10:30:05Z                          │ │
│    └───────────────────────────────────────────────────────── ┘ │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ 9. DISPLAY IN UI                                                │
│    User sees AI's empathetic response                           │
└─────────────────────────────────────────────────────────────────┘
```

---

## **MESSAGE FLOW - VOICE MESSAGE**

```
┌─────────────────────────────────────────────────────────────────┐
│ 1. USER RECORDS VOICE                                           │
│    Press mic button → Record → Release                          │
│    Audio saved to: /path/to/recording.m4a                       │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ 2. CONVERT AUDIO TO BASE64                                      │
│    Read audio file → Encode to base64 string                    │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ 3. CALL FIREBASE FUNCTION                                       │
│    POST /analyzeConversation                                    │
│    {                                                            │
│      "message_type": "voice",                                   │
│      "audio_data": "base64_encoded_audio...",                   │
│      "audio_format": "m4a",                                     │
│      "conversation_history": [...],                             │
│      "user_green_flags": [...],                                 │
│      "user_red_flags": [...]                                    │
│    }                                                            │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ 4. FIREBASE FUNCTION PROCESSES AUDIO                            │
│    ┌──────────────────────────────────────────────────────── ┐  │
│    │ • Decode base64 to audio file                           │  │
│    │ • Call OpenAI Whisper API                               │  │
│    │ • Get transcription                                     │  │
│    │ • Continue with text flow                               │  │
│    └──────────────────────────────────────────────────────── ┘  │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ 5. WHISPER TRANSCRIBES                                          │
│    Audio → "I feel like he doesn't listen to me anymore"        │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ 6. CHATGPT ANALYZES TRANSCRIPTION                               │
│    (Same as text message flow)                                  │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ 7. FIREBASE FUNCTION RETURNS                                    │
│    {                                                            │
│      "response": "That must feel isolating...",                 │
│      "message_type": "normal",                                  │
│      "transcription": "I feel like he doesn't..."               │
│    }                                                            │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ 8. SAVE USER MESSAGE TO SQLITE                                  │
│    ┌───────────────────────────────────────────────────────── ┐ │
│    │ message_id: uuid                                         │ │
│    │ sender: 'user'                                           │ │
│    │ content: "I feel like he doesn't..."                     │ │
│    │ voice_file_path: "/path/to/recording.m4a"                │ │
│    │ transcription: "I feel like he doesn't..."               │ │
│    │ is_synced: false                                         │ │
│    └───────────────────────────────────────────────────────── ┘ │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ 9. SAVE AI RESPONSE TO SQLITE                                   │
│    (Same as text message flow)                                  │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ 10. DISPLAY IN UI                                               │
│     User message shows: 🎤 Voice message + transcription        │
│     AI response shows: Empathetic response                      │
└─────────────────────────────────────────────────────────────────┘
```

---

## **SYNC FLOW (Called by Sync Module)**

```
┌─────────────────────────────────────────────────────────────────┐
│ SYNC MODULE TRIGGERED                                           │
│ (Manual sync, background sync, or scheduled sync)               │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ 1. CALL SYNC USE CASE                                           │
│    syncUseCase.call(param: userId)                              │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ 2. QUERY UNSYNCED MESSAGES                                      │
│    SELECT * FROM gpt_messages                                   │
│    WHERE user_id = ? AND is_synced = 'false'                    │
│                                                                 │
│    Result: [msg1, msg2, msg3, ...]                              │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ 3. UPLOAD TO FIRESTORE (BATCH)                                  │
│    For each message:                                            │
│    ┌───────────────────────────────────────────────────────── ┐ │
│    │ Firestore.collection('gpt_messages')                     │ │
│    │   .doc(message_id)                                       │ │
│    │   .set({...message_data})                                │ │
│    └───────────────────────────────────────────────────────── ┘ │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ 4. UPDATE LOCAL RECORDS                                         │
│    For each synced message:                                     │
│    UPDATE gpt_messages                                          │
│    SET is_synced = 'true', firestore_id = ?                     │
│    WHERE message_id = ?                                         │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ 5. RETURN SYNC COUNT                                            │
│    "Successfully synced 15 messages"                            │
└─────────────────────────────────────────────────────────────────┘
```

---

## **DATA STORAGE HIERARCHY**

```
┌────────────────────────────────────────────────────────────────┐
│                        USER'S DEVICE                            │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────  ┐ │
│  │                    SQLite Database                         │ │
│  │                  (brave_haven.db)                          │ │
│  │                                                            │ │
│  │  ┌────────────────────────────────────────────────────   ┐ │ │
│  │  │ users                                                 │ │ │
│  │  │  - id, name, email                                    │ │ │
│  │  │  - green_flags: ["supportive", "listening"]           │ │ │
│  │  │  - red_flags: ["dismissive", "yelling"]               │ │ │
│  │  └────────────────────────────────────────────────────   ┘ │ │
│  │                                                            │ │
│  │  ┌────────────────────────────────────────────────────   ┐ │ │
│  │  │ interest_profiles                                     │ │ │
│  │  │  - profile_id, name, email, phone                     │ │ │
│  │  │  - "John", "Mom", "Sarah", etc.                       │ │ │
│  │  └────────────────────────────────────────────────────   ┘ │ │
│  │                                                            │ │
│  │  ┌────────────────────────────────────────────────────   ┐ │ │
│  │  │ gpt_messages                                          │ │ │
│  │  │  - message_id, user_id, profile_id                    │ │ │
│  │  │  - sender ('user' | 'ai')                             │ │ │
│  │  │  - content, timestamp                                 │ │ │
│  │  │  - message_type, voice_file_path                      │ │ │
│  │  │  - is_synced, firestore_id                            │ │ │
│  │  └────────────────────────────────────────────────────   ┘ │ │
│  └──────────────────────────────────────────────────────────  ┘ │
└─────────────────────────────┬───────────────────────────────── ─┘
                              │
                    (Periodic Sync)
                              │
                              ▼
┌────────────────────────────────────────────────────────────────┐
│                       FIREBASE CLOUD                           │
│                                                                │
│  ┌────────────────────────────────────────────────────────── ┐ │
│  │                 Firestore Database                        │ │
│  │                                                           │ │
│  │  users/{userId}/                                          │ │
│  │    - user document                                        │ │
│  │                                                           │ │
│  │  interest_profiles/{profileId}/                           │ │
│  │    - profile document                                     │ │
│  │                                                           │ │
│  │  gpt_messages/{messageId}/                                │ │
│  │    - message document                                     │ │
│  │    - SYNCED FROM LOCAL DEVICE                             │ │
│  └────────────────────────────────────────────────────────── ┘ │
│                                                                │
│  ┌────────────────────────────────────────────────────────── ┐ │
│  │              Cloud Functions (Python)                     │ │
│  │                                                           │ │
│  │  /analyzeConversation  → ChatGPT + Whisper                │ │
│  │  /generateSummary      → ChatGPT                          │ │
│  └────────────────────────────────────────────────────────── ┘ │
└────────────────────────────┬───────────────────────────────── ─┘
                             │
                             ▼
┌────────────────────────────────────────────────────────────────┐
│                         OpenAI API                             │
│                                                                │
│  ┌────────────────────────────────────────────────────────── ┐ │
│  │ ChatGPT (GPT-4)                                           │ │
│  │  - Generate empathetic responses                          │ │
│  │  - Detect patterns and concerns                           │ │
│  │  - Create summaries                                       │ │
│  └────────────────────────────────────────────────────────── ┘ │
│                                                                │
│  ┌────────────────────────────────────────────────────────── ┐ │
│  │ Whisper                                                   │ │
│  │  - Transcribe voice messages                              │ │
│  └────────────────────────────────────────────────────────── ┘ │
└────────────────────────────────────────────────────────────────┘
```

---

## **STATE MANAGEMENT FLOW**

```
┌─────────────────────────────────────────────────────────────────┐
│                        GptChatCubit                             │
│                                                                 │
│  States:                                                        │
│  ┌──────────────────────────────────────────────────────────── ┐│
│  │ GptChatInitial      → App just opened                       ││
│  │ GptChatLoading      → Loading conversation                  ││
│  │ GptChatLoaded       → Conversation displayed                ││
│  │ GptChatSending      → Sending message to AI                 ││
│  │ GptChatMessageSent  → Message sent successfully             ││
│  │ GptChatGeneratingSummary → Generating summary               ││
│  │ GptChatSummaryGenerated  → Summary ready                    ││
│  │ GptChatError        → Error occurred                        ││
│  └──────────────────────────────────────────────────────────── ┘│
│                                                                 │
│  Methods:                                                       │
│  • loadConversation(profileId)                                  │
│  • sendTextMessage(...)                                         │
│  • sendVoiceMessage(...)                                        │
│  • requestSummary(...)                                          │
│  • clearSummaryCache()                                          │
└─────────────────────────────────────────────────────────────────┘
```

---

## **ERROR HANDLING FLOW**

```
┌─────────────────────────────────────────────────────────────────┐
│ ERROR OCCURS                                                    │
│ (Network, API, Database, Permission, etc.)                      │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ CAUGHT BY DATASOURCE                                            │
│ Return: Left(MyError('Descriptive error message'))              │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ PROPAGATED THROUGH REPOSITORY                                   │
│ Repository forwards error up the chain                          │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ HANDLED BY USE CASE                                             │
│ Use case may add context or retry logic                         │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ RECEIVED BY CUBIT                                               │
│ Cubit emits: GptChatError(errorMessage)                         │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ DISPLAYED IN UI                                                 │
│ BlocListener shows SnackBar or Error Dialog                     │
│ User sees: "Failed to send message. Please try again."          │
└─────────────────────────────────────────────────────────────────┘
```

---

## **PATTERN DETECTION LOGIC**

```
┌─────────────────────────────────────────────────────────────────┐
│ CHATGPT ANALYZES MESSAGE                                        │
│ User: "He ignored me again when I tried to talk about it"       │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ CHATGPT REVIEWS CONVERSATION HISTORY                            │
│ Finds similar messages:                                         │
│ • 3 days ago: "He dismissed my concerns again"                  │
│ • 1 week ago: "He walked away when I brought it up"             │
│ • 2 weeks ago: "He doesn't seem interested in my feelings"      │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ PATTERN DETECTED (3+ occurrences in timeframe)                  │
│ Pattern: User feeling unheard/dismissed                         │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ CHATGPT GENERATES RESPONSE WITH PATTERN MENTION                 │
│ "I hear your frustration. I'm also noticing this is the fourth  │
│  time in the past two weeks you've mentioned feeling unheard.   │
│  This pattern of dismissiveness might be worth examining."      │
│                                                                 │
│ message_type: "pattern_alert" 🟡                               │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ FIREBASE FUNCTION DETERMINES MESSAGE TYPE                       │
│ Checks for keywords: "pattern", "noticing", "time"              │
│ Returns: { message_type: "pattern_alert" }                      │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│ UI DISPLAYS WITH ORANGE INDICATOR                               │
│ 🟡 Pattern Noticed                                             │
│ "I hear your frustration..."                                    │
└─────────────────────────────────────────────────────────────────┘
```

---

**📊 This completes the architecture documentation!**
