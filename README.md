# 🤖 Doritos AI — Intelligent Conversational Chatbot

> **Smart India Hackathon 2024 — Top 7 Finalists**

Doritos AI is a full-stack AI-powered chatbot platform built for the Smart India Hackathon (SIH) 2024, where it was recognized among the **top 7 finalist projects**. The application enables users to engage in intelligent, context-aware conversations with Google's Gemini 1.5 Flash model, complete with multi-turn chat persistence, real-time streaming responses, and image analysis capabilities. Users can create and manage multiple chat sessions, upload images for AI-powered visual analysis, and receive beautifully formatted Markdown responses — all within a sleek, dark-themed responsive interface secured by OAuth authentication.

---

## Table of Contents

- [Quick Start — Installation & Setup](#quick-start--installation--setup)
  - [Prerequisites](#prerequisites)
  - [1. Clone the Repository](#1-clone-the-repository)
  - [2. Backend Setup](#2-backend-setup)
  - [3. Frontend Setup](#3-frontend-setup)
  - [4. Run the Application](#4-run-the-application)
- [Project Architecture & Details](#project-architecture--details)
  - [Tech Stack](#tech-stack)
  - [Project Structure](#project-structure)
  - [Authentication Flow](#authentication-flow)
  - [AI Integration — Google Gemini](#ai-integration--google-gemini)
  - [Database Design](#database-design)
  - [API Endpoints](#api-endpoints)
  - [Image Upload Pipeline](#image-upload-pipeline)
  - [Frontend Routing & Layout](#frontend-routing--layout)
  - [UI/UX Highlights](#uiux-highlights)
  - [Data Flow — End to End](#data-flow--end-to-end)
- [Future Scope](#future-scope)

---

## Quick Start — Installation & Setup

### Prerequisites

Ensure the following are installed on your system before proceeding:

| Requirement | Version | Purpose |
|---|---|---|
| **Node.js** | v18+ | Runtime for both frontend and backend |
| **npm** | v9+ | Package management (ships with Node.js) |
| **MongoDB Atlas** | — | Cloud database ([free tier available](https://www.mongodb.com/atlas)) |
| **Clerk Account** | — | OAuth authentication ([clerk.com](https://clerk.com)) |
| **Google AI Studio** | — | Gemini API key ([aistudio.google.com](https://aistudio.google.com)) |
| **ImageKit Account** | — | Image CDN & uploads ([imagekit.io](https://imagekit.io)) |
| **Git** | — | Version control |

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/Doritos-CB.git
cd Doritos-CB
```

### 2. Backend Setup

```bash
cd BACKEND
npm install
```

Create a `.env` file inside the `BACKEND/` directory:

```env
PORT=3000
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/<dbname>?retryWrites=true&w=majority
CLIENT_URL=http://localhost:5173
CLERK_SECRET_KEY=sk_test_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
IMAGEKIT_URL_ENDPOINT=https://ik.imagekit.io/<your-imagekit-id>
IMAGEKIT_PUBLIC_KEY=public_xxxxxxxxxxxxxxxxxxxx
IMAGEKIT_PRIVATE_KEY=private_xxxxxxxxxxxxxxxxxxxx
```

**Where to get each value:**

- **MONGODB_URI** — From MongoDB Atlas → Database → Connect → Drivers → Connection string
- **CLERK_SECRET_KEY** — From Clerk Dashboard → API Keys → Secret Key
- **IMAGEKIT keys** — From ImageKit Dashboard → Developer Options

### 3. Frontend Setup

```bash
cd ../CLIENT
npm install
```

Create a `.env` file inside the `CLIENT/` directory:

```env
VITE_API_URL=http://localhost:3000
VITE_CLERK_PUBLISHABLE_KEY=pk_test_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
VITE_GEMINI_PUBLIC_KEY=AIzaSyxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
VITE_IMAGE_KIT_ENDPOINT=https://ik.imagekit.io/<your-imagekit-id>
VITE_IMAGE_KIT_PUBLIC_KEY=public_xxxxxxxxxxxxxxxxxxxx
```

**Where to get each value:**

- **VITE_CLERK_PUBLISHABLE_KEY** — From Clerk Dashboard → API Keys → Publishable Key
- **VITE_GEMINI_PUBLIC_KEY** — From [Google AI Studio](https://aistudio.google.com/app/apikey) → Create API Key
- **VITE_IMAGE_KIT keys** — Same ImageKit Dashboard as backend

### 4. Run the Application

**Terminal 1 — Start the backend:**

```bash
cd BACKEND
node index.js
```

> Server starts at `http://localhost:3000`

**Terminal 2 — Start the frontend:**

```bash
cd CLIENT
npm run dev
```

> App launches at `http://localhost:5173`

Open [http://localhost:5173](http://localhost:5173) in your browser. Sign up or sign in, and you're ready to chat.

---

## Project Architecture & Details

### Tech Stack

| Layer | Technology | Role |
|---|---|---|
| **Frontend** | React 19, Vite 5 | UI framework & build tool |
| **Routing** | React Router v6 | Client-side navigation with nested layouts |
| **Server State** | TanStack React Query | Data fetching, caching, and synchronization |
| **Authentication** | Clerk (React + Node SDKs) | OAuth sign-in/sign-up with session management |
| **AI Engine** | Google Generative AI (Gemini 1.5 Flash) | Conversational AI with streaming + vision |
| **Backend** | Express.js (Node.js, ES Modules) | REST API server |
| **Database** | MongoDB Atlas + Mongoose | Persistent chat storage |
| **Image CDN** | ImageKit | Image uploads, transformations, and delivery |
| **Markdown** | react-markdown | Rich formatting for AI responses |
| **Animations** | react-type-animation | Homepage typing effects |

### Project Structure

```
Doritos-CB/
├── BACKEND/
│   ├── index.js              # Express server, API routes, middleware
│   ├── package.json
│   └── models/
│       ├── chat.js            # Chat schema (userId, history[])
│       └── userChats.js       # UserChats schema (userId, chats[])
│
└── CLIENT/
    ├── index.html
    ├── vite.config.js
    ├── package.json
    └── src/
        ├── App.jsx            # Route definitions
        ├── main.jsx           # Entry point
        ├── index.css           # Global styles & theme
        ├── lib/
        │   └── gemini.js       # Gemini model configuration & safety settings
        ├── components/
        │   ├── chatList/       # Sidebar chat history list
        │   ├── newPrompt/      # Message input, streaming, image attach
        │   └── upload/         # ImageKit upload integration
        ├── layouts/
        │   ├── rootLayout/     # Clerk + QueryClient providers
        │   └── dashboardLayout/ # Auth guard + sidebar layout
        └── Routes/
            ├── HomePage/       # Landing page with typing animation
            ├── SignInPage/     # Clerk sign-in form
            ├── SignUpPage/     # Clerk sign-up form
            ├── DashboardPage/  # New chat creation screen
            └── ChatPage/       # Active conversation view
```

### Authentication Flow

Doritos AI uses **Clerk** for end-to-end authentication — no custom password management required.

1. **Provider Wrapping** — `RootLayout` wraps the entire app in `ClerkProvider` with the publishable key
2. **Route Protection** — `DashboardLayout` checks authentication status via `useAuth()`. Unauthenticated users are redirected to `/sign-in`
3. **Backend Verification** — All protected API routes use `ClerkExpressRequireAuth()` middleware, which extracts the verified `userId` from the request's auth token
4. **CORS Configuration** — Backend explicitly allows the frontend origin with credentials enabled, ensuring cookies/tokens pass through correctly

This means every chat, every message, and every query is scoped to the authenticated user — there is no cross-user data leakage.

### AI Integration — Google Gemini

The AI backbone is **Google Gemini 1.5 Flash**, configured in `CLIENT/src/lib/gemini.js`:

- **Model**: `gemini-1.5-flash` — optimized for speed while retaining strong reasoning
- **Safety Settings**: Harassment and hate speech filters set to `BLOCK_LOW_AND_ABOVE`, ensuring responsible AI output
- **Streaming Responses**: Messages are sent via `sendMessageStream()`, allowing the UI to progressively render the AI's answer chunk-by-chunk in real time rather than waiting for the full response
- **Context Retention**: The entire conversation history (stored in Gemini's `role`/`parts` format) is passed to `model.startChat({ history })` on each interaction, giving the AI full conversational context
- **Image Analysis**: When an image is uploaded, it is converted to base64 and sent as `inlineData` alongside the text prompt, enabling multimodal understanding (e.g., "What's in this image?")

### Database Design

MongoDB stores data across **two collections**, deliberately separated for performance:

**Chat Collection** — One document per conversation:

```
{
  userId:    String,          // Clerk user ID (owner)
  history:   [                // Ordered message array
    {
      role:  "user" | "model",
      parts: [{ text: String }],
      img:   String           // Optional ImageKit file path
    }
  ],
  createdAt, updatedAt        // Mongoose timestamps
}
```

**UserChats Collection** — One document per user, listing all their chats:

```
{
  userId:  String,
  chats:   [
    {
      _id:       String,      // References Chat document
      title:     String,      // Auto-generated (first 40 chars of initial message)
      createdAt: Date
    }
  ]
}
```

**Why two collections?** Embedding full message histories inside a user document would bloat reads when listing the sidebar. Separating them means fetching the chat list is lightweight (titles only), while full history loads only when a specific chat is opened.

### API Endpoints

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/api/upload` | No | Returns ImageKit authentication parameters for client-side upload |
| `POST` | `/api/chats` | Yes | Creates a new chat document & appends entry to the user's chat list |
| `GET` | `/api/userchats` | Yes | Returns all chat titles/IDs for the authenticated user's sidebar |
| `GET` | `/api/chats/:id` | Yes | Fetches full chat history for a specific conversation |
| `PUT` | `/api/chats/:id` | Yes | Appends a new user message + AI response to the chat history |

All authenticated endpoints verify ownership — a user can only access their own chats.

### Image Upload Pipeline

Image handling flows through three services:

1. **Frontend** triggers the ImageKit upload widget via `IKUpload` component
2. **Authentication** — The widget calls `GET /api/upload` to obtain a time-limited signature from ImageKit's server-side SDK
3. **Upload** — The image is uploaded directly from the browser to ImageKit's CDN (bypassing the backend entirely for performance)
4. **Display** — `IKImage` component renders the uploaded image with lazy loading, LQIP (Low Quality Image Placeholder at 20% quality), and responsive transformations (300×400px in chat, 380px in the input area)
5. **AI Analysis** — The image is simultaneously converted to base64 and passed as `inlineData` to Gemini for visual understanding

### Frontend Routing & Layout

React Router v6 manages navigation with nested layouts:

```
/ (RootLayout — providers)
├── /                     → HomePage (public landing)
├── /sign-in/*            → SignInPage (Clerk form)
├── /sign-up/*            → SignUpPage (Clerk form)
└── /dashboard (DashboardLayout — auth required)
    ├── /dashboard        → DashboardPage (start new chat)
    └── /dashboard/chats/:id → ChatPage (active conversation)
```

- **RootLayout**: Wraps everything in `ClerkProvider` and `QueryClientProvider`
- **DashboardLayout**: Acts as an auth guard. If `isLoaded && !isSignedIn`, redirects to `/sign-in`. Renders a two-column layout — sidebar (ChatList) + main content (Outlet)

### UI/UX Highlights

- **Dark Theme** — Deep navy/charcoal background (`#080808`, `#12101b`) with blue-to-pink gradient accents
- **Animated Landing Page** — Homepage features orbital background animations and a `react-type-animation` typing effect simulating a real AI conversation
- **Streaming Response Display** — AI answers appear word-by-word as they're generated, with a "New Prompt" component that auto-scrolls to the latest content
- **Responsive Design** — CSS breakpoints at 1200px, 768px, and 480px ensure usability across desktop, tablet, and mobile
- **Chat Sidebar** — Collapsible list of all conversations with direct navigation links
- **Lazy Image Loading** — Progressive image display with low-quality placeholders while full images load
- **Markdown Rendering** — AI responses support code blocks, lists, bold/italic text, and other Markdown formatting

### Data Flow — End to End

```
User types a message
        │
        ▼
[NewPrompt component] captures input + optional image
        │
        ▼
POST /api/chats ──► Backend creates Chat doc + updates UserChats
        │
        ▼
Frontend navigates to /dashboard/chats/:id
        │
        ▼
GET /api/chats/:id ──► Backend returns full chat history
        │
        ▼
Gemini model.startChat({ history }) ──► AI loads context
        │
        ▼
sendMessageStream(userMessage) ──► Streaming chunks arrive
        │
        ▼
Frontend accumulates chunks ──► UI updates progressively
        │
        ▼
PUT /api/chats/:id ──► Backend persists question + answer + image
        │
        ▼
React Query invalidates cache ──► Sidebar & chat auto-refresh
```

---

## Future Scope

- **Voice Input & Output** — Integrate Web Speech API or Google Cloud Speech-to-Text for hands-free conversations and text-to-speech for AI responses
- **Multi-Model Support** — Allow users to switch between AI models (GPT-4, Claude, Llama) from a dropdown, with a unified adapter layer on the backend
- **Chat Summarization** — Implement automatic conversation summarization for long chats to reduce token usage and improve Gemini context handling at scale
- **Export & Share** — Enable exporting chat transcripts as PDF/Markdown and sharing conversations via unique public links
- **Admin Dashboard** — Build an analytics panel showing usage metrics, active users, popular queries, and token consumption
- **RAG (Retrieval-Augmented Generation)** — Allow users to upload documents (PDF, DOCX) and have the AI answer questions grounded in that content
- **Prompt Templates** — Offer pre-built prompt templates for common use cases (code review, email drafting, brainstorming, translation)
- **Chat Folders & Tags** — Let users organize chats into folders or tag them for easier retrieval as conversation count grows
- **Collaborative Chats** — Enable multiple users to participate in a single AI conversation in real time
- **Offline Mode with PWA** — Convert to a Progressive Web App with service workers for offline access to cached conversations
- **Rate Limiting & Abuse Prevention** — Add server-side rate limiting per user to prevent API abuse and manage Gemini quota costs
- **Dark/Light Theme Toggle** — Provide a user-configurable theme switcher with system preference detection
- **Message Editing & Regeneration** — Allow users to edit a sent message and regenerate the AI's response from that point
- **Code Execution Sandbox** — When the AI generates code, provide an in-browser sandbox to run and test it directly
- **Multi-Language Support (i18n)** — Internationalize the UI to support multiple interface languages
- **WebSocket Integration** — Replace polling/refetch with WebSockets for true real-time updates across multiple tabs/devices
- **End-to-End Encryption** — Encrypt chat histories at rest and in transit for enhanced privacy compliance

---

<p align="center">
  Built with 💙 for <strong>Smart India Hackathon 2024</strong>
</p>
