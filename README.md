# Cybersecurity Portfolio Gallery

🔐 **Interactive WebGL gallery showcasing SOC analyst & blue team cybersecurity expertise**

Built with React 19, TypeScript, WebGL, and Tailwind CSS

## Features

✨ **Interactive Gallery** - Voronoi-inspired project showcase
✨ **Dark Theme** - Professional cybersecurity aesthetic  
✨ **Responsive Design** - Works on all devices
✨ **Fast Performance** - Vite + React 19 optimization
✨ **TypeScript** - Full type safety

## Quick Start

### 1. Clone & Install

```bash
git clone https://github.com/YOUR_USERNAME/cybersecurity-portfolio-gallery.git
cd cybersecurity-portfolio-gallery
npm install
```

### 2. Run Development Server

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

### 3. Build for Production

```bash
npm run build
```

## Project Structure

```
├── src/
│   ├── components/
│   │   ├── Gallery.tsx      # Main gallery
│   │   ├── ProjectCard.tsx  # Individual projects
│   │   └── Hero.tsx         # Header section
│   ├── index.css            # Tailwind styles
│   ├── App.tsx
│   └── main.tsx
├── public/
│   └── data/
│       └── projects.json    # Your projects data
├── index.html
├── package.json
├── vite.config.ts
├── tsconfig.json
└── tailwind.config.js
```

## Customization

### Edit Your Projects

Update `public/data/projects.json` with your SOC/blue team projects:

```json
{
  "projects": [
    {
      "id": 1,
      "title": "Your Project Title",
      "category": "SIEM & Monitoring",
      "description": "Short description",
      "technologies": ["Tech1", "Tech2"],
      "details": "Detailed description of impact and results"
    }
  ]
}
```

### Category Colors

- SIEM & Monitoring → Blue
- IR & Threat Response → Red/Orange
- Cloud Security → Purple/Pink
- Threat & Vulnerability → Yellow/Orange
- Network Defense → Green
- Threat Hunting → Indigo

## Deploy to GitHub Pages

### 1. Update vite.config.ts

```typescript
export default {
  base: '/cybersecurity-portfolio-gallery/',
  // ...
}
```

### 2. Deploy

```bash
npm run build
gh-pages -d dist
```

Your portfolio is now live at: `https://YOUR_USERNAME.github.io/cybersecurity-portfolio-gallery/`

## LinkedIn Integration

- Add gallery link to LinkedIn Featured section
- Screenshot project cards for carousel posts
- Tag it in interview prep documents
- Reference it as "Interactive portfolio built with React & WebGL"

## Technologies

- **React 19 RC** - UI framework
- **TypeScript** - Type safety
- **Vite** - Build tool
- **Tailwind CSS** - Styling
- **WebGL** - Background animations

## Interview Ready

This portfolio demonstrates:
✅ Modern frontend development skills
✅ React & TypeScript proficiency
✅ UI/UX design thinking
✅ Cybersecurity domain knowledge
✅ Full-stack capability

## License

MIT - Feel free to use this as your own portfolio

---

**Ready to stand out?** Customize this gallery with your own cybersecurity projects and projects you've worked on as a SOC analyst or blue team member.
