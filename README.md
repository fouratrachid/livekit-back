# LiveKit Backend Server

A robust and simple Node.js backend server designed to generate Access Tokens for [LiveKit](https://livekit.io/) applications. This server creates JSON Web Tokens (JWTs) that allow clients to connect to LiveKit rooms.

## 🚀 Features

- **Token Generation**: Securely generates LiveKit access tokens.
- **Configurable**: easily customizable via environment variables.
- **RESTful API**: Simple HTTP endpoint for client applications.
- **CORS Support**: Ready for cross-origin requests from your frontend.

## 🛠️ Tech Stack

- [Node.js](https://nodejs.org/)
- [Express](https://expressjs.com/)
- [LiveKit Server SDK](https://docs.livekit.io/server-sdk-js/)

## 🏁 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v14 or higher recommended)
- A LiveKit project (Cloud or Self-hosted) with API Key and Secret.

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/fouratrachid/livekit-back.git
    cd livekit-back
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

### Configuration

Create a `.env` file in the root directory and add your LiveKit credentials:

```env
LIVEKIT_URL=wss://your-project.livekit.cloud
LIVEKIT_API_KEY=your_api_key
LIVEKIT_API_SECRET=your_api_secret
```

> **Note:** You can find these credentials in your [LiveKit Dashboard](https://cloud.livekit.io/) under **Settings > Keys**.

## 🏃‍♂️ Usage

### Running Locally

To run the server in development mode with auto-reload:

```bash
npm run dev
```

To run in production mode:

```bash
npm start
```

The server will start on `http://localhost:3000`.

### API Reference

#### Generate Token

**Endpoint:** `POST /getToken`

Generates an access token for a participant to join a room.

**Request Body:**

| Field | Type | Description | Default |
| :--- | :--- | :--- | :--- |
| `room_name` | string | The name of the room to join. | `quickstart-room` |
| `participant_identity` | string | Unique identifier for the user. | `quickstart-identity` |
| `participant_name` | string | Display name for the user. | `quickstart-username` |
| `participant_metadata` | string | Custom metadata for the user. | `""` |
| `participant_attributes` | object | Custom attributes for the user. | `{}` |

**Example Request:**

```bash
curl -X POST http://localhost:3000/getToken \
  -H "Content-Type: application/json" \
  -d '{
    "room_name": "daily-standup",
    "participant_identity": "user-123",
    "participant_name": "Alice"
  }'
```

**Example Response:**

```json
{
  "serverURL": "wss://your-project.livekit.cloud",
  "participantToken": "eyJhbGciOiJIUzI1NiIsInR..."
}
```

## 📦 Deployment

You can deploy this server to any valid Node.js hosting provider (Vercel, Railway, Render, Heroku, etc.).

**Environment Variables for Production:**
Ensure to set `LIVEKIT_URL`, `LIVEKIT_API_KEY`, and `LIVEKIT_API_SECRET` in your deployment provider's environment configuration.


