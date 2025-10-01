# 🎬 Engget Visual - Portfolio Website

Modern, responsive portfolio website untuk video editor yang mengkhususkan diri dalam konten short-form (TikTok, Reels, YouTube Shorts).

![Engget Visual Portfolio](https://img.shields.io/badge/React-18+-blue.svg)
![Tailwind CSS](https://img.shields.io/badge/TailwindCSS-3.x-38B2AC.svg)
![Responsive](https://img.shields.io/badge/Responsive-✓-green.svg)

## ✨ Features

- **Modern Design**: Clean, professional design dengan blue gradient theme
- **Fully Responsive**: Bekerja sempurna di desktop, tablet, dan mobile
- **Interactive Portfolio**: Filtering portfolio berdasarkan kategori video
- **Smooth Animations**: Hover effects dan transitions yang smooth
- **Contact Form**: Form kontak dengan validasi frontend
- **Professional Typography**: Menggunakan Inter dan Poppins fonts

## 🚀 Tech Stack

- **Frontend**: React.js 19+
- **Styling**: Tailwind CSS + Shadcn UI Components
- **Icons**: Lucide React
- **Typography**: Inter & Poppins fonts
- **Build Tool**: Create React App dengan Craco

## 📱 Sections

1. **Hero Section** - Gradient background dengan CTA buttons
2. **About Section** - Informasi personal dan skills
3. **Portfolio Section** - Gallery video projects dengan filtering
4. **Services Section** - Layanan yang ditawarkan + workflow
5. **Contact Section** - Form kontak dan informasi sosial media
6. **Footer** - Links dan informasi tambahan

## 🛠 Installation & Setup

### Prerequisites
- Node.js 16+ 
- Yarn package manager

### Install Dependencies
```bash
yarn install
Development Server
yarn start
Buka http://localhost:3000 di browser.

Build for Production
yarn build
📁 Project Structure
src/
├── components/
│   ├── ui/              # Shadcn UI components
│   ├── Hero.jsx         # Hero section
│   ├── About.jsx        # About section  
│   ├── Portfolio.jsx    # Portfolio gallery
│   ├── Services.jsx     # Services & workflow
│   ├── Contact.jsx      # Contact form
│   ├── Footer.jsx       # Footer
│   └── Navigation.jsx   # Navigation bar
├── data/
│   └── mock.js         # Sample portfolio data
├── hooks/
│   └── use-toast.js    # Toast notifications
└── lib/
    └── utils.js        # Utility functions
🎨 Design Guidelines
Colors: Professional blue gradient theme (#1E3C72 to #2A5298)
Typography: Inter untuk body text, Poppins untuk headings
Spacing: Generous whitespace untuk clean look
Animations: Subtle hover effects dan smooth transitions
📝 Customization
Update Portfolio Items
Edit /src/data/mock.js untuk mengubah:

Portfolio video projects
Services yang ditawarkan
Skills dan experience
Contact information
Social media links
🌐 Deployment
GitHub Pages
Install gh-pages: yarn add --dev gh-pages
Add to package.json:
{
  "homepage": "https://username.github.io/repository-name",
  "scripts": {
    "predeploy": "yarn build",
    "deploy": "gh-pages -d build"
  }
}
Deploy: yarn deploy
👨‍💻 Developer
Engget Visual

Portfolio: Live Demo
GitHub: @thoriqzayadienggett-bit
⭐ Jika project ini membantu, berikan star di GitHub!
