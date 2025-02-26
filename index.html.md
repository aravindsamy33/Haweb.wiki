Welcome to the Haweb wiki!
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>AI-Powered E-Campus</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" />
  <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&display=swap" rel="stylesheet">
  <style>
    /* Global Theme */
    :root {
      --primary: #1e88e5;
      --secondary: #1565c0;
      --accent: #ff4081;
      --light: #fafafa;
      --dark: #212121;
      --white: #ffffff;
    }

    /* Reset & Base Styles */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Roboto', sans-serif;
    }
    body {
      background: var(--light);
      color: var(--dark);
      line-height: 1.6;
    }

    /* Fixed Header with Centered Title & Navigation */
    header {
      position: fixed;
      top: 0;
      width: 100%;
      background: linear-gradient(135deg, var(--secondary), var(--primary));
      box-shadow: 0 2px 6px rgba(0,0,0,0.2);
      z-index: 100;
    }
    .header-container {
      max-width: 1200px;
      margin: 0 auto;
      padding: 1rem 2rem;
      display: flex;
      flex-direction: column;
      align-items: center;
    }
    .header-title {
      color: var(--white);
      font-size: 2rem;
      margin-bottom: 0.5rem;
      text-align: center;
      letter-spacing: 1px;
    }
    .nav-menu {
      width: 100%;
    }
    .nav-list {
      display: flex;
      justify-content: center;
      list-style: none;
    }
    .nav-item {
      margin: 0 1rem;
      padding: 0.75rem 1.5rem;
      cursor: pointer;
      border-radius: 30px;
      color: var(--white);
      font-weight: 500;
      transition: background 0.3s, transform 0.3s;
      position: relative;
    }
    .nav-item:hover,
    .nav-item.active-menu {
      background: rgba(255, 255, 255, 0.2);
      transform: translateY(-3px);
    }

    /* Dropdown Menu */
    .dropdown {
      position: relative;
    }
    .dropdown-content {
      position: absolute;
      top: 100%;
      left: 0;
      background: var(--white);
      min-width: 200px;
      border-radius: 8px;
      box-shadow: 0 8px 16px rgba(0,0,0,0.15);
      overflow: hidden;
      display: none;
      z-index: 100;
    }
    .dropdown:hover .dropdown-content {
      display: block;
    }
    .dropdown-content a {
      display: block;
      padding: 0.75rem 1rem;
      color: var(--secondary);
      text-decoration: none;
      transition: background 0.2s;
      font-size: 0.9rem;
    }
    .dropdown-content a:hover {
      background: var(--light);
    }

    /* Main Container */
    .container {
      max-width: 1200px;
      margin: 100px auto 2rem; /* Top margin adjusted for fixed header */
      padding: 0 1rem;
    }
    .page-section {
      background: var(--white);
      border-radius: 8px;
      padding: 2rem;
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
      margin-bottom: 2rem;
      display: none;
      animation: fadeIn 0.4s ease;
    }
    .active-section {
      display: block;
    }
    .banner {
      text-align: center;
      padding: 3rem 1rem;
      background: linear-gradient(135deg, #e3f2fd, #bbdefb);
      border-radius: 8px;
      margin-bottom: 2rem;
    }
    .banner h2 {
      font-size: 2rem;
      color: var(--secondary);
      margin-bottom: 0.5rem;
    }
    .banner p {
      font-size: 1rem;
      color: var(--dark);
    }

    /* AI Interaction Section */
    .ai-section .model-selector {
      margin-bottom: 1rem;
      padding: 1rem;
      background: #e3f2fd;
      border-left: 4px solid var(--primary);
      border-radius: 4px;
      font-weight: 500;
      color: var(--secondary);
    }
    .input-container {
      position: relative;
      margin-bottom: 1rem;
    }
    .input-box {
      width: 100%;
      min-height: 150px;
      padding: 1rem;
      border: 2px solid var(--primary);
      border-radius: 8px;
      resize: vertical;
      font-size: 1rem;
      transition: border-color 0.3s;
    }
    .input-box:focus {
      outline: none;
      border-color: var(--secondary);
    }
    .send-button {
      position: absolute;
      right: 15px;
      bottom: 15px;
      background: var(--primary);
      color: var(--white);
      border: none;
      border-radius: 30px;
      padding: 0.5rem 1rem;
      cursor: pointer;
      transition: background 0.3s, transform 0.3s;
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }
    .send-button:hover {
      background: var(--secondary);
      transform: translateY(-2px);
    }
    .loader {
      border: 3px solid #f3f3f3;
      border-top: 3px solid var(--accent);
      border-radius: 50%;
      width: 20px;
      height: 20px;
      animation: spin 1s linear infinite;
      display: none;
    }
    .error-message {
      margin-top: 0.5rem;
      background: #ffcdd2;
      color: #c62828;
      padding: 0.5rem;
      border-radius: 4px;
      display: none;
      font-size: 0.9rem;
    }

    /* Chatbot Styles */
    .chatbot-container {
      position: fixed;
      bottom: 20px;
      right: 20px;
      z-index: 150;
    }
    .chatbot-button {
      background: var(--accent);
      color: var(--white);
      width: 60px;
      height: 60px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      box-shadow: 0 4px 12px rgba(0,0,0,0.2);
      transition: transform 0.3s;
    }
    .chatbot-button:hover {
      transform: scale(1.1);
    }
    .chat-interface {
      display: none;
      position: absolute;
      bottom: 80px;
      right: 0;
      width: 350px;
      background: var(--white);
      border-radius: 8px;
      box-shadow: 0 8px 24px rgba(0,0,0,0.15);
      overflow: hidden;
    }
    .chat-header {
      background: var(--accent);
      color: var(--white);
      padding: 1rem;
      font-size: 1.1rem;
      font-weight: 500;
    }
    .chat-messages {
      height: 300px;
      overflow-y: auto;
      padding: 1rem;
      background: #f5f5f5;
    }
    .message {
      margin: 0.5rem 0;
      padding: 0.75rem;
      border-radius: 8px;
      animation: slideIn 0.3s ease;
      max-width: 80%;
    }
    .user-message {
      background: var(--primary);
      color: var(--white);
      align-self: flex-end;
      margin-left: auto;
    }
    .bot-message {
      background: #fff;
      border: 1px solid #ddd;
    }
    .chat-input {
      display: flex;
      padding: 0.75rem;
      background: var(--white);
      border-top: 1px solid #eee;
    }
    .chat-input input {
      flex: 1;
      padding: 0.5rem 1rem;
      border: 1px solid #ddd;
      border-radius: 20px;
      outline: none;
      transition: border 0.3s;
    }
    .chat-input input:focus {
      border-color: var(--primary);
    }
    .chat-input button {
      background: var(--accent);
      border: none;
      color: var(--white);
      padding: 0.5rem;
      border-radius: 50%;
      margin-left: 0.5rem;
      cursor: pointer;
      transition: background 0.3s;
    }
    .chat-input button:hover {
      background: var(--primary);
    }

    /* Courses Section */
    .course-list {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 1.5rem;
    }
    .course-card {
      background: var(--white);
      padding: 1.5rem;
      border-radius: 8px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
      transition: transform 0.3s;
    }
    .course-card:hover {
      transform: translateY(-5px);
    }
    .course-card h3 {
      margin-bottom: 0.5rem;
      color: var(--primary);
    }

    /* About Section */
    .about-content {
      background: #f5f5f5;
      padding: 1.5rem;
      border-radius: 8px;
    }
    .about-content ul {
      margin-top: 1rem;
      padding-left: 1.5rem;
    }
    .about-content li {
      margin-bottom: 0.5rem;
    }

    /* Animations */
    @keyframes spin {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }
    @keyframes slideIn {
      from { opacity: 0; transform: translateX(10px); }
      to { opacity: 1; transform: translateX(0); }
    }

    /* Responsive */
    @media (max-width: 768px) {
      .nav-list {
        flex-direction: column;
      }
      .header-container {
        padding: 1rem;
      }
      .chat-interface {
        width: 90vw;
      }
      .course-list {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>
  <header>
    <div class="header-container">
      <div class="header-title">AI-Powered E-Campus – Smarter Learning for Everyone!</div>
      <nav class="nav-menu">
        <ul class="nav-list">
          <li class="nav-item active-menu" data-section="home">Home</li>
          <li class="nav-item dropdown">
            AI Models
            <div class="dropdown-content">
              <a href="#" data-model="Deepseek">Deepseek</a>
              <a href="#" data-model="ChatGPT">ChatGPT</a>
              <a href="#" data-model="Gemini">Gemini</a>
              <a href="#" data-model="Pepr">Pepr</a>
            </div>
          </li>
          <li class="nav-item" data-section="courses">Courses</li>
          <li class="nav-item" data-section="about">About</li>
        </ul>
      </nav>
    </div>
  </header>
  
  <div class="container">
    <!-- Home Section -->
    <section class="page-section active-section" id="home">
      <div class="banner">
        <h2>Welcome to the Future of Learning</h2>
        <p>Experience personalized education powered by cutting-edge AI technology</p>
      </div>
      <div class="ai-section">
        <div class="model-selector" id="modelSelector">
          Selected Model: ChatGPT
        </div>
        <div class="input-container">
          <textarea class="input-box" id="mainInput" placeholder="Enter your question here..."></textarea>
          <button class="send-button" onclick="handleMainInput()">
            <span class="loader" id="mainLoader"></span>
            Send
          </button>
        </div>
        <div id="mainError" class="error-message"></div>
      </div>
    </section>
    
    <!-- Courses Section -->
    <section class="page-section" id="courses">
      <h2>Available Courses</h2>
      <div class="course-list">
        <div class="course-card">
          <h3>Introduction to AI</h3>
          <p>Learn fundamentals of artificial intelligence and machine learning</p>
          <p>Duration: 6 weeks | Level: Beginner</p>
        </div>
        <div class="course-card">
          <h3>Natural Language Processing</h3>
          <p>Explore text processing and language models</p>
          <p>Duration: 8 weeks | Level: Intermediate</p>
        </div>
        <div class="course-card">
          <h3>Computer Vision Basics</h3>
          <p>Introduction to image recognition and processing</p>
          <p>Duration: 6 weeks | Level: Beginner</p>
        </div>
      </div>
    </section>
    
    <!-- About Section -->
    <section class="page-section" id="about">
      <h2>About Our Platform</h2>
      <div class="about-content">
        <p>AI-Powered E-Campus revolutionizes education through:</p>
        <ul>
          <li>Personalized learning paths using AI algorithms</li>
          <li>24/7 access to AI tutors</li>
          <li>Real-time progress tracking</li>
          <li>Multi-model AI support</li>
          <li>Adaptive learning materials</li>
        </ul>
        <h3>Our Mission</h3>
        <p>Democratizing access to quality education through artificial intelligence, making personalized learning available to everyone regardless of location or background.</p>
      </div>
    </section>
  </div>
  
  <!-- Chatbot Interface -->
  <div class="chatbot-container">
    <div class="chat-interface" id="chatInterface">
      <div class="chat-header">
        AI Assistant
      </div>
      <div class="chat-messages" id="chatMessages"></div>
      <div class="chat-input">
        <input type="text" id="userInput" placeholder="Type your message..." />
        <button onclick="sendMessage()">
          <i class="fas fa-paper-plane"></i>
        </button>
        <button onclick="startVoiceInput()">
          <i class="fas fa-microphone"></i>
        </button>
      </div>
    </div>
    <div class="chatbot-button" onclick="toggleChat()">
      <i class="fas fa-robot"></i>
    </div>
  </div>
  
  <script>
    // Application State
    let selectedModel = 'ChatGPT';
    let currentSection = 'home';
    
    // Initialize Navigation
    document.querySelector('.nav-item[data-section="home"]').classList.add('active-menu');
    
    // Model Selection
    document.querySelectorAll('.dropdown-content a').forEach(item => {
      item.addEventListener('click', (e) => {
        e.preventDefault();
        selectedModel = e.target.dataset.model;
        document.getElementById('modelSelector').textContent = `Selected Model: ${selectedModel}`;
      });
    });
    
    // Navigation Handling
    document.querySelectorAll('.nav-item[data-section]').forEach(item => {
      item.addEventListener('click', () => {
        // Update active menu item
        document.querySelectorAll('.nav-item').forEach(i => i.classList.remove('active-menu'));
        item.classList.add('active-menu');
    
        // Switch sections
        currentSection = item.dataset.section;
        document.querySelectorAll('.page-section').forEach(section => {
          section.classList.remove('active-section');
        });
        document.getElementById(currentSection).classList.add('active-section');
      });
    });
    
    // Chatbot Functionality
    function toggleChat() {
      const chatInterface = document.getElementById('chatInterface');
      chatInterface.style.display = chatInterface.style.display === 'block' ? 'none' : 'block';
    }
    
    async function sendMessage() {
      const userInput = document.getElementById('userInput');
      const chatMessages = document.getElementById('chatMessages');
      const loader = document.createElement('div');
      
      if (!userInput.value.trim()) return;
      
      // Add user message
      chatMessages.innerHTML += `
        <div class="message user-message">
          ${userInput.value}
        </div>
      `;
      
      // Add loader
      loader.className = 'loader';
      chatMessages.appendChild(loader);
      loader.style.display = 'block';
      chatMessages.scrollTop = chatMessages.scrollHeight;
      
      try {
        const response = await getAIResponse(selectedModel, userInput.value);
        loader.remove();
        chatMessages.innerHTML += `
          <div class="message bot-message">
            <strong>${selectedModel}:</strong><br>
            ${response}
          </div>
        `;
      } catch (error) {
        loader.remove();
        chatMessages.innerHTML += `
          <div class="message bot-message error">
            Error: ${error.message}
          </div>
        `;
      }
      
      chatMessages.scrollTop = chatMessages.scrollHeight;
      userInput.value = '';
    }
    
    // Main Input Handler
    async function handleMainInput() {
      const input = document.getElementById('mainInput');
      const errorDiv = document.getElementById('mainError');
      const loader = document.getElementById('mainLoader');
      
      if (!input.value.trim()) {
        errorDiv.textContent = 'Please enter a question';
        errorDiv.style.display = 'block';
        return;
      }
      
      errorDiv.style.display = 'none';
      loader.style.display = 'inline-block';
      
      try {
        const response = await getAIResponse(selectedModel, input.value);
        input.value += `\n\n${selectedModel} Response:\n${response}`;
      } catch (error) {
        errorDiv.textContent = error.message;
        errorDiv.style.display = 'block';
      } finally {
        loader.style.display = 'none';
      }
    }
    
    // Unified API Handler
    async function getAIResponse(model, prompt) {
      if (!API_KEYS[model]) {
        throw new Error('API key not configured for this model');
      }
    
      switch (model) {
        case 'ChatGPT':
          return fetchOpenAIResponse(prompt);
        case 'Gemini':
          return fetchGeminiResponse(prompt);
        case 'Deepseek':
          return fetchDeepseekResponse(prompt);
        case 'Pepr':
          return fetchPeprResponse(prompt);
        default:
          throw new Error('Selected model not supported');
      }
    }
    
    // API Implementations (Add your keys here)
    const API_KEYS = {
      ChatGPT: 'sk-your-openai-key-here',
      Gemini: 'your-google-api-key-here',
      Deepseek: 'sk-1fad23a76dd94bea803d7661a21969e2',
      Pepr: 'your-pepr-key-here'
    };
    
    async function fetchOpenAIResponse(prompt) {
      throw new Error('Chat GPT integration not implemented');
    }
    
    async function fetchGeminiResponse(prompt) {
      throw new Error('Gemini integration not implemented');
    }
    
    async function fetchDeepseekResponse(prompt) {
      try {
        const response = await fetch('https://api.deepseek.com/v1/chat/completions', {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            'Authorization': `Bearer ${API_KEYS.Deepseek}`
          },
          body: JSON.stringify({
            model: "deepseek-chat",
            messages: [
              { role: "user", content: prompt }
            ],
            temperature: 0.7,
            max_tokens: 2048
          })
        });
        if (!response.ok) {
          const errorData = await response.json();
          throw new Error(errorData.error?.message || 'Deepseek API request failed');
        }
        const data = await response.json();
        return data.choices[0].message.content;
      } catch (error) {
        throw new Error(`Deepseek Error: ${error.message}`);
      }
    }
    
    async function fetchPeprResponse(prompt) {
      throw new Error('Perplexity integration not implemented');
    }
    
    function startVoiceInput() {
      alert('Voice input feature coming soon!');
    }
  </script>
</body>
</html>