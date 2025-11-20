# Soroban - Mental Arithmetic Training Application

A comprehensive web application for mental arithmetic training using interactive Soroban (Japanese abacus) visualization. Built with Next.js, React, and TypeScript, featuring voice synthesis/recognition, PWA capabilities, and Firebase integration.

## ✨ Features

### 🧮 Interactive Soroban
- SVG-based visual abacus with smooth animations
- Touch and mouse support for bead manipulation  
- Real-time value calculation and display
- Tutorial mode with step-by-step guidance

### 🎯 Training Modes
- **Simple Mode**: Practice number representation on Soroban
- **Chain Mode**: Sequential calculations with mixed operations
- **Flash Anzan**: Rapid-fire mental calculation training  
- **Mental Mode**: Audio-only practice for advanced users

### 🎤 Voice Features
- **Text-to-Speech**: Number announcements with configurable voices
- **Anzan Presets**: Japanese-style rhythmic counting at 120 BPM
- **Speech Recognition**: Voice answer input (English/Russian support)
- **Audio Fallback**: Pre-recorded audio files for Safari

### 🏆 Competition Mode
- Local and online leaderboards (opt-in)
- Time-based scoring with bonus points
- Progressive difficulty rounds
- Anonymous Firebase authentication

### ⚙️ Advanced Features
- **Chain Generator**: Create complex exercises with 1-4 operations
- **Lesson Builder**: Custom progressive training programs
- **PWA Support**: Install as standalone app on iOS/Android
- **Offline-First**: Full functionality without internet
- **Data Export/Import**: Backup and restore progress

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ 
- npm or yarn

### Installation

```bash
# Clone or download the project
cd saroban

# Install dependencies
npm install

# Run development server
npm run dev
```

Visit `http://localhost:3000` to see the app.

### Build for Production

```bash
# Create optimized static build
npm run build

# The output will be in the 'out' directory
```

## 🔥 Firebase Deployment

### Setup Firebase

1. Install Firebase CLI:
```bash
npm install -g firebase-tools
```

2. Login to Firebase:
```bash
firebase login
```

3. Initialize Firebase project:
```bash
firebase init
```
Select:
- Hosting
- Firestore (optional, for leaderboards)

4. Configure `firebase.json` (already included)

### Deploy

```bash
# Build and deploy
npm run build
firebase deploy --only hosting

# Or use the deploy script
npm run deploy
```

Your app will be live at `https://your-project.web.app`

### Firestore Setup (Optional)

For online leaderboards:

1. Enable Firestore in Firebase Console
2. Deploy security rules:
```bash
firebase deploy --only firestore:rules
```

3. Enable Anonymous Authentication in Firebase Console

## 📱 PWA Installation

### iOS (iPhone/iPad)

1. Open the app in Safari
2. Tap the Share button (square with arrow)
3. Scroll down and tap "Add to Home Screen"
4. Tap "Add" in the top right

The app will now launch in standalone mode without browser UI.

### Android

1. Open the app in Chrome
2. Tap the menu (three dots)
3. Tap "Add to Home screen"
4. Confirm the installation

## 🎨 Customization

### Voice Settings

Navigate to Settings → Voice Settings to customize:
- Enable/disable voice announcements
- Select voice (browser-dependent)
- Choose preset (Normal/Fast/Japanese Anzan)
- Adjust speed, pitch, and volume

### Training Configuration

Modify `lib/services/chainGenerator.ts` to adjust:
- Default difficulty levels
- Operation types and complexity
- Number of exercises per lesson
- Display duration for flash mode

## 🗂️ Project Structure

```
saroban/
├── app/                      # Next.js pages
│   ├── page.tsx             # Home page
│   ├── train/               # Training mode
│   ├── flash/               # Flash Anzan
│   ├── compete/             # Competition
│   └── settings/            # Settings
├── components/              # React components
│   ├── soroban/            # Soroban board components
│   └── voice/              # Voice input/output
├── lib/
│   ├── stores/             # Zustand state management
│   ├── services/           # Core services
│   │   ├── speech.ts       # TTS service
│   │   ├── recognition.ts  # STT service
│   │   ├── storage.ts      # Data persistence
│   │   └── chainGenerator.ts
│   ├── hooks/              # Custom React hooks
│   ├── utils/              # Utility functions
│   └── types/              # TypeScript definitions
├── public/                  # Static assets
│   ├── manifest.json       # PWA manifest
│   └── icons/              # App icons
└── firebase.json           # Firebase config
```

## 🛠️ Tech Stack

- **Framework**: Next.js 15 (App Router, Static Export)
- **UI**: React 18 + Tailwind CSS
- **Animations**: Framer Motion
- **State**: Zustand
- **Storage**: LocalStorage + IndexedDB (idb)
- **Backend**: Firebase (Hosting + Firestore + Auth)
- **PWA**: next-pwa + Workbox
- **Voice**: Web Speech API (TTS/STT)

## 📊 Browser Support

- **Chrome/Edge**: Full support (TTS + STT)
- **Safari (desktop)**: TTS supported, STT limited
- **Safari (iOS)**: TTS supported, STT not available (manual fallback)
- **Firefox**: TTS supported, STT not available (manual fallback)

## 🔒 Privacy & Security

- All data stored locally by default
- Online features are opt-in only
- Anonymous authentication (no PII collected)
- Firestore security rules enforce data validation
- Rate limiting on leaderboard submissions

## 📝 License

MIT License - feel free to use for personal or commercial projects.

## 🤝 Contributing

Contributions welcome! Please feel free to submit issues or pull requests.

## 💡 Tips for Best Experience

1. **iOS Standalone Mode**: Install as PWA for full-screen experience
2. **Voice Input**: Use Chrome for best STT accuracy
3. **Flash Anzan**: Start with slow speed, gradually increase
4. **Competition**: Enable online mode for global leaderboards
5. **Practice**: Consistency beats intensity - train 10 min/day

## 🐛 Troubleshooting

**Voice not working:**
- Check browser permissions for microphone
- Try selecting a different voice in Settings
- Enable audio fallback for Safari

**PWA not installing:**
- Ensure HTTPS (required for PWA)
- Check manifest.json is accessible
- Try clearing browser cache

**Build errors:**
- Delete `node_modules` and `.next`
- Run `npm install` again
- Ensure Node.js version is 18+

## 📧 Support

For issues or questions, please open an issue on GitHub.

---

Made with ❤️ for mental math enthusiasts
