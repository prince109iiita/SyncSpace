
## 🌟 Overview

SyncSpace is a real-time collaboration application engineered to elevate teamwork and productivity. Whether you're managing complex projects, writing documentation collaboratively, or coordinating cross-functional teams, SyncSpace brings your workflow into one unified platform.

By blending state-of-the-art WebSockets for real-time capabilities with AI-assisted productivity features, SyncSpace offers a smooth user experience. It integrates real-time editing, presence tracking, **In-App Calling**, and a built-in **AI Co-Writer** to reduce context switching and improve efficiency.

---

## 🚀 Key Features

SyncSpace is packed with features designed for modern, agile teams. Here is an honest and comprehensive look at what the application currently supports.

### 🧠 Integrated AI Co-Writer
SyncSpace leverages the Google Generative AI (Gemini) API to bring an intelligent assistant directly into your document.
- **Ghost Collaborator:** Highlight text or set your cursor, and invoke the AI. It streams the generated text directly into the document in real-time, just like a human collaborator typing alongside you.
- **Context-Aware Prompts:** You can ask the AI to summarize, rewrite, or brainstorm. It reads the surrounding text of your document to ensure its generated responses are contextually accurate.

### 📞 Integrated WebRTC Calling
Communicate with your team without leaving the workspace. 
- **Peer-to-Peer Audio/Video:** Launch a WebRTC call with anyone currently viewing the same document room. The signaling is handled seamlessly by our custom Socket.io server.
- **In-Context Discussions:** Because the call is tied to the document room, the document itself acts as your collaborative whiteboard while you speak.

### 🤝 Real-Time Collaboration
- **Real-time Cursors:** See exactly where your team members are pointing and clicking in real-time.
- **Real-time Text Selection:** Highlight text and see other users' selections instantly, preventing editing conflicts.
- **Low-Latency Updates:** Built on WebSockets, delta changes are pushed instantly to all connected clients.
- **Optimistic UI:** The interface updates immediately for actions, providing a snappy, responsive experience.

### 👥 Presence & Organization
- **Real-Time Presence:** Know who's online and actively working in a document with live presence indicators.
- **Workspace Hierarchy:** Organize your data efficiently with nested structures: Workspaces -> Folders -> Files.
- **Move to Trash:** Soft-delete documents and manage deleted items effectively.

### 💳 Subscriptions & Authentication
- **Custom Authentication:** Secure, JWT-based authentication flow for user login and signup.
- **Stripe Integration:** Handle subscription payments securely.
- **Tiered Plans:** Automatic enforcement of usage limitations (e.g., storage limits) for free-tier users.
- **Payment Portal:** Provide users with an intuitive system to manage their active subscriptions.

---

## 💻 Tech Stack

SyncSpace is built using modern, highly scalable technologies.

### Frontend
- **Next.js 14:** React framework chosen for Server-Side Rendering (SSR) and seamless App Router routing.
- **React 18:** The core library for building user interfaces.
- **Tailwind CSS:** Utility-first CSS framework for rapid and responsive UI development.
- **Radix UI:** Unstyled, accessible components used as the foundation for the design system.
- **Quill Editor:** Used as the base for the rich-text editing experience, extended with custom collaboration modules.

### Backend & Database
- **Node.js (Custom Server):** A robust custom server setup (`server.mjs`) to handle WebSocket connections seamlessly alongside Next.js API routes on the same port.
- **Supabase:** Used for robust database hosting and initial auth scaffolding.
- **PostgreSQL:** The relational database storing all structured data.
- **Drizzle ORM:** A lightweight, type-safe ORM for interacting with PostgreSQL.
- **Socket.io:** Managing WebSocket rooms, broadcasting cursor movements, handling delta syncs, and managing WebRTC signaling.

### External APIs
- **Google Generative AI:** Powering the AI Co-Writer capabilities.
- **Stripe API:** For managing billing and subscriptions.

---

## 📸 Screenshots

*(Replace with actual paths/links once deployed)*

| Workspace Dashboard | Real-Time Collaboration |
| :---: | :---: |
| <img src="https://github.com/user-attachments/assets/0f267455-d17b-4660-a5ab-119583d83c75" width="400" /> | <img src="https://github.com/user-attachments/assets/a700c372-8c54-4909-993d-24cd71b019cd" width="400" /> |

| In-App Calling | AI Co-Writer |
| :---: | :---: |
| <img src="https://github.com/user-attachments/assets/a31e220b-0814-4c3c-ad4a-8e21e30de316" width="400" /> | <img src="https://github.com/user-attachments/assets/9419f0be-1138-4aa5-9320-c812e458c0eb" width="400" /> |

| Settings Portal | Billing & Stripe |
| :---: | :---: |
| <img src="https://github.com/user-attachments/assets/abf1e674-d747-4966-a90f-51004083f1ce" width="400" /> | <img src="https://github.com/user-attachments/assets/a49604a1-cf25-489c-97c6-5fec7aa4a583" width="400" /> |

---

## 🛠️ Installation & Setup

To get a local copy up and running, follow these simple steps.

### Prerequisites
Before you begin, ensure you have the following installed:
- Node.js (v18 or higher)
- npm or yarn
- Git

You will also need to create accounts and retrieve API keys for:
- Supabase (PostgreSQL Database URL)
- Stripe (Publishable Key, Secret Key, Webhook Secret)
- Google Generative AI (Gemini API Key)

### Step 1: Clone the Repository
```bash
git clone https://github.com/saurav/SyncSpace.git
cd SyncSpace
```

### Step 2: Install Dependencies
```bash
npm install
```

### Step 3: Environment Variables
Create a `.env` file in the root directory based on the provided `.env.example`. 

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
DATABASE_URL=your_postgres_connection_string

NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=your_stripe_publishable_key
STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret

GEMINI_API_KEY=your_google_api_key

NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

### Step 4: Database Setup
Run the Drizzle ORM commands to push the schema to your database:
```bash
npm run generate
npm run push
```

### Step 5: Start the Development Server
Because this project utilizes a custom WebSocket server alongside Next.js, you must start the application using the custom entry point:
```bash
npm run dev
```

Open your web browser and navigate to `http://localhost:3000`.

---

## 🏗️ Project Architecture

SyncSpace is engineered with a modular architecture to handle real-time sync efficiently.

### The Custom Server (`server.mjs`)
Next.js API routes are serverless, which makes maintaining long-lived WebSocket connections difficult natively. SyncSpace utilizes a custom Node.js server (`server.mjs`) that wraps the Next.js application handler. This allows us to handle HTTP requests via Next.js while simultaneously running a robust `Socket.io` instance on the same port. 
This custom server manages:
- Presence synchronization (`join-room`, `disconnect`).
- Document delta broadcasting (`send-changes`).
- WebRTC signaling (`webrtc-offer`, `webrtc-answer`).
- The AI ghost collaborator streaming (`spawn-ai`).

### Database Schema (Drizzle ORM)
The database is structured using Drizzle ORM, with clear relational mapping for:
- `users`: Core user accounts and authentication profiles.
- `workspaces`: The top-level organizational units.
- `folders`: Organizational folders within workspaces.
- `files`: The actual document entities containing the rich text content.
- `file_deltas`: Real-time history snapshots.
- `subscriptions`: Stripe subscription mapping for billing tiers.

---

## 🤝 Contributing

Contributions are what make the open source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Code Style
- We strictly adhere to `eslint` and `prettier` rules. Please ensure you run `npm run lint` before committing.
- Ensure all new components are strictly typed with TypeScript.

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

---

## 📞 Contact

**saurav** - [@saurav_dev](https://twitter.com/saurav_dev) - saurav@syncspace.io

Project Link: [https://github.com/saurav/SyncSpace](https://github.com/saurav/SyncSpace)

---

<p align="center">
  <i>Built with ❤️ for teams that demand excellence.</i>
</p>
