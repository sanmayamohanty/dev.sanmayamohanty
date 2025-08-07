<h1 align="center">
  Sanmaya Mohanty - Portfolio
</h1>
<p align="center">
  Personal portfolio website for Sanmaya Mohanty, Fractional CTO. Built with <a href="https://nuxt.com/" target="_blank">Nuxt.js 3.0</a> and customized for modern development workflows.
</p>

<p align="center">
  <a href="https://dev.sanmayamohanty.com" target="_blank">
    <img src="./public/images/demo-share.png" />
  </a>
</p>

## 🛠 Installation & Quick Start Guide

### Prerequisites
- Node.js 18+ and npm installed on your machine

### Step 1: Clone and Setup
1. Clone the project to your local machine:
```sh
git clone https://github.com/sanmayamohanty/dev.sanmayamohanty.git
cd dev.sanmayamohanty
```

### Step 2: Install Dependencies
Install the required dependencies using npm:
```sh
npm install
```

### Step 3: Start Development Server
Start the development server:
```sh
npm run dev
```

The development server will be running on [http://localhost:3000/](http://localhost:3000/)

### 🔧 Troubleshooting

If you see a "Starting Nuxt..." screen instead of the portfolio:
1. Stop the server (Ctrl+C)
2. Clear cache and restart:
```sh
rm -rf .nuxt
npm run dev
```

If you encounter browserslist warnings:
```sh
npx update-browserslist-db@latest
```

### 📁 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run generate` - Generate static site


## ✒️ Customization

The portfolio template includes some default content, but you can easily customize it to fit your needs. Here are some of the things you can change:

* Update the `developer.json` file on root directory, which contains all the text for the project and the portfolio "user" information, including *projects*, *about-me*, *gists* (Ids) and *contact* info.

* Update the `nuxt.config.ts` file for meta tags of website and some additional config.

* Update the `public/pwa/manifest.json` file for PWA config.

* Change the styling and design of the website to match your personal style.

## 🚀 Building and Running for Production

1. Generate a full static production build

```sh
npm run build
```

2. Preview the site as it will appear once deployed.

```sh
npm run preview
```

## 🤝 Contributors

This portfolio was customized and developed by:
- **Sanmaya Mohanty** - Portfolio Owner & Customization
- **Claude Code** - AI Assistant for Development & Setup

## 📄 License

This project is licensed under the MIT License.