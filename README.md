# MenuBase React - Multiple Things On Single Platform

A modern React application converted from the original Streamlit project, providing a comprehensive dashboard for automation, AI, and development tools.

## 🚀 Features

- **🐍 Python Automation**: WhatsApp, Email, Instagram automation
- **🌐 HTML/JS Tools**: Camera, GPS, Calculator, Text-to-Speech
- **🧠 Machine Learning**: CSV upload, model training, predictions
- **🎯 Prompt Engineering**: AI prompt templates and testing
- **🐧 Linux Management**: SSH remote terminal operations
- **🐳 Docker Management**: Container and image operations
- **☁️ AWS Cloud**: EC2 instance management
- **☸ Kubernetes**: Cluster and pod management
- **🧞 Agentic AI**: Various AI agents for different tasks
- **📁 File Management**: Intelligent file operations
- **🪟 Windows Automation**: System operations and app launching

## 🛠️ Tech Stack

- **Frontend**: React 18 + TypeScript
- **UI Framework**: Material-UI (MUI)
- **Routing**: React Router DOM
- **Build Tool**: Vite
- **Icons**: Material Icons + Lucide React
- **Notifications**: React Hot Toast

## 📦 Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd menubase-react
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:5173`

## 🚀 Deployment to Netlify

### Option 1: Deploy via Netlify UI

1. Build the project:
```bash
npm run build
```

2. Go to [Netlify](https://netlify.com) and create an account
3. Drag and drop the `dist` folder to deploy

### Option 2: Deploy via Git

1. Push your code to GitHub
2. Connect your GitHub repository to Netlify
3. Set build command: `npm run build`
4. Set publish directory: `dist`
5. Deploy!

### Option 3: Deploy via Netlify CLI

1. Install Netlify CLI:
```bash
npm install -g netlify-cli
```

2. Build the project:
```bash
npm run build
```

3. Deploy:
```bash
netlify deploy --prod --dir=dist
```

## 📁 Project Structure

```
src/
├── components/          # React components
│   ├── Home.tsx        # Home dashboard
│   ├── Python.tsx      # Python automation
│   ├── HtmlJs.tsx      # HTML/JS tools
│   ├── MachineLearning.tsx # ML features
│   ├── Prompt.tsx      # Prompt engineering
│   ├── Linux.tsx       # Linux management
│   ├── Docker.tsx      # Docker operations
│   ├── AWS.tsx         # AWS cloud
│   ├── Kubernetes.tsx  # K8s management
│   ├── AgenticAI.tsx   # AI agents
│   ├── Files.tsx       # File management
│   └── Windows.tsx     # Windows automation
├── App.tsx             # Main app component
├── main.tsx           # Entry point
└── index.css          # Global styles
```

## 🎨 Features Overview

### Home Dashboard
- Modern card-based layout
- Feature overview with icons
- Quick access chips
- Responsive design

### Python Automation
- WhatsApp message scheduling
- Email composition and sending
- Instagram post automation
- Phone call initiation
- Gemini AI integration
- Web scraping tools

### HTML/JS Tools
- Age calculator
- Camera capture and download
- Email composition
- Dark mode toggle
- GPS location services
- WhatsApp message sender
- Text-to-speech converter

### Machine Learning
- CSV file upload and parsing
- Feature and target selection
- Model training (Linear Regression, Random Forest)
- Real-time training progress
- Model performance metrics
- Prediction interface

### Prompt Engineering
- Multiple AI model selection
- Temperature control for creativity
- Pre-built prompt templates
- Response generation and copying

## 🔧 Development

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

### Adding New Features

1. Create a new component in `src/components/`
2. Add the route in `App.tsx`
3. Update the navigation menu
4. Implement the functionality

## 🐛 Bug Fixes

- Fixed TypeScript compilation issues
- Resolved Material-UI theme integration
- Fixed routing configuration
- Optimized component imports
- Added proper error handling
- Improved responsive design

## 📱 Responsive Design

The application is fully responsive and works on:
- Desktop computers
- Tablets
- Mobile phones
- Different screen sizes

## 🌙 Dark/Light Mode

Toggle between dark and light themes using the theme button in the app bar.

## 🔒 Security Notes

- API keys should be stored in environment variables
- Sensitive operations should be handled server-side
- User input should be validated
- HTTPS should be used in production

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 👨‍💻 Author

Built with ❤️ by Hardik Gothwal

---

**Note**: This is a frontend-only implementation. For full functionality, you'll need to implement the backend APIs for features like WhatsApp automation, email sending, etc.
"# MenuBase" 
