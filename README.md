# ⏱️ Pomodoro Timer

A modern, minimalist Pomodoro Timer web application featuring a sleek **black and white theme**. Built with Vite, vanilla JavaScript, and Tailwind CSS, this app helps you boost productivity using the Pomodoro Technique.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Version](https://img.shields.io/badge/version-1.0.0-green.svg)

## ✨ Features

### ⏲️ Timer Modes
- **Focus Session** - Default 25 minutes (customizable 1-99 min)
- **Short Break** - Default 5 minutes (customizable 1-99 min)
- **Long Break** - Default 15 minutes (customizable 1-99 min)

### 🎨 Design
- **Monochrome Theme** - Clean black and white aesthetic
- **Dark Mode** - Automatic system theme detection
- **Responsive Design** - Works seamlessly on desktop and mobile
- **Smooth Animations** - Polished user experience

### 🔔 Notifications & Alarms
- Browser notifications when sessions end
- Multiple alarm sound options
- Upload custom alarm sounds
- Enable/disable notifications and alarms independently

### ⚙️ Customization
- Adjust duration for each timer mode
- Persistent settings (saved in browser)
- Reset to default settings anytime
- Custom alarm upload support

### 🖥️ Advanced Features
- **Picture-in-Picture Mode** - Keep timer visible while working
- **Fullscreen Mode** - Distraction-free focus
- **Keyboard Shortcuts** - Spacebar to start/stop timer
- **Click to Switch** - Tap timer circle to change modes

## 🚀 Quick Start

### Prerequisites

- [Node.js](https://nodejs.org/) (v16 or higher)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR-USERNAME/pomodoro-timer.git
   cd pomodoro-timer
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   
   Navigate to [http://localhost:5173](http://localhost:5173)

### Build for Production

```bash
npm run build
```

The optimized files will be in the `dist/` folder, ready for deployment.

## 📖 Usage

### Basic Controls

- **Start/Stop** - Click the START button or press `Spacebar`
- **Reset** - Click the reset icon to restart current session
- **Change Mode** - Click on the timer circle to cycle through modes
- **Settings** - Click the gear icon to customize durations and notifications

### Keyboard Shortcuts

- `Spacebar` - Toggle timer (start/stop)

### Settings

1. Click the **Settings** icon (⚙️)
2. Navigate between **Duration** and **Notification** tabs
3. Adjust timer durations (1-99 minutes)
4. Enable/disable notifications and alarms
5. Select alarm sound or upload custom audio
6. Click outside to close settings

## 🛠️ Tech Stack

- **[Vite](https://vitejs.dev/)** - Lightning-fast build tool
- **[Tailwind CSS v4](https://tailwindcss.com/)** - Utility-first CSS framework
- **[Vanilla JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)** - ES6+ modules
- **[Toastify.js](https://github.com/apvarun/toastify-js)** - Toast notifications

## 📁 Project Structure

```
pomodoro-timer/
├── public/              # Static assets (icons, sounds)
├── src/
│   ├── components/      # Reusable UI components
│   │   ├── Header.js    # Header with theme switcher
│   │   ├── Select.js    # Custom select dropdown
│   │   └── ...
│   ├── utils/           # Core functionality
│   │   ├── timer.js     # Timer logic
│   │   ├── settings.js  # Settings management
│   │   ├── alarm.js     # Alarm functionality
│   │   └── ...
│   ├── theme/           # Theme management
│   ├── css/             # Additional styles
│   ├── main.js          # Application entry point
│   └── style.css        # Global styles
├── index.html           # Main HTML file
├── package.json         # Dependencies and scripts
└── vite.config.js       # Vite configuration
```

## 🎯 Roadmap

### v1.1 (Planned)
- [ ] Session history tracking
- [ ] Productivity statistics
- [ ] More alarm sound options
- [ ] Improved accessibility (ARIA roles)

### v1.2 (Future)
- [ ] Multi-language support (i18n)
- [ ] Cloud sync (optional user accounts)
- [ ] Task management integration
- [ ] Export session data

### v2.0 (Vision)
- [ ] Progressive Web App (PWA)
- [ ] Mobile apps (iOS/Android)
- [ ] Advanced analytics
- [ ] Calendar integration

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Inspired by the [Pomodoro Technique](https://francescocirillo.com/pages/pomodoro-technique) by Francesco Cirillo
- Project idea from [roadmap.sh](https://roadmap.sh/projects/pomodoro-timer)
- Icons from [Lucide Icons](https://lucide.dev/)
- Toast notifications by [Toastify.js](https://github.com/apvarun/toastify-js)

## 📧 Contact

For questions or suggestions, please open an issue on GitHub.

---

**Made with ⚡ by [Your Name]**

*Boost your productivity, one Pomodoro at a time!* 🍅
