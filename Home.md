// Pattern yang digunakan: Client-Server dengan Real-time Updates
┌─────────────┐    HTTP Request/Response    ┌─────────────┐
│   Flutter   │ ←─────────────────────────→ │  Supabase   │
│   Client    │    WebSocket (Real-time)    │   Server    │
└─────────────┘ ←─────────────────────────→ └─────────────┘