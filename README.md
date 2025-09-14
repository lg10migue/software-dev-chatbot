# Software Development Chatbot

A web-based chatbot application powered by OpenAI's GPT-4o-mini model, designed to assist with software development questions and provide coding guidance.

## Features

-   **Interactive Chat Interface**: Clean, responsive web interface for seamless conversation
-   **OpenAI Integration**: Powered by GPT-4o-mini for intelligent responses
-   **Real-time Communication**: Instant responses through Express.js backend
-   **Modern UI**: Gradient design with chat bubbles and smooth animations
-   **Responsive Design**: Works on desktop and mobile devices

## Project Structure

```
software-dev-chatbot/
├── .env                    # Environment variables (API keys)
├── .gitignore             # Git ignore rules
├── package.json           # Node.js dependencies and scripts
├── server.js              # Express.js backend server
├── openai.js              # OpenAI API integration
├── README.md              # Project documentation
└── public/                # Frontend assets
    ├── index.html         # Main HTML page
    ├── main.js            # Client-side JavaScript
    ├── styles.css         # CSS styles
    └── chat.png           # Chat interface logo
```

## Prerequisites

-   **Node.js** (v24 or higher)
-   **npm** (Node Package Manager)
-   **OpenAI API Key** (from [OpenAI Platform](https://platform.openai.com/))

## Installation

1. **Clone the repository**

    ```bash
    git clone <repository-url>
    cd software-dev-chatbot
    ```

2. **Install dependencies**

    ```bash
    npm install
    ```

3. **Set up environment variables**

    Create a `.env` file in the root directory:

    ```env
    OPENAI_API_KEY=your_openai_api_key_here
    ```

    > ⚠️ **Security Note**: Never commit your `.env` file to version control. It's already included in `.gitignore`.

4. **Start the server**

    ```bash
    node server.js
    ```

5. **Open your browser**

    Navigate to `http://localhost:3000` to start chatting!

## Usage

1. **Start a Conversation**: Type your software development question in the input field
2. **Send Message**: Click "Send" or press Enter
3. **View Response**: The chatbot will respond with helpful information
4. **Continue Chatting**: Ask follow-up questions or new topics

### Example Questions

-   "How do I implement authentication in Node.js?"
-   "What's the difference between let and const in JavaScript?"
-   "How to handle errors in async/await functions?"
-   "Best practices for API design"

## Configuration

### Server Configuration

The server runs on port 3000 by default. You can change this by setting the `PORT` environment variable:

```env
PORT=8080
OPENAI_API_KEY=your_api_key_here
```

### OpenAI Settings

The chatbot uses the following OpenAI configuration:

-   **Model**: gpt-4o-mini
-   **Max Tokens**: 150 (configurable in [`openai.js`](openai.js))
-   **Temperature**: Default (not specified, uses OpenAI default)
