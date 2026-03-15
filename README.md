# CompressorLove

A modern, fast, and free online compression platform built with Next.js 14.

## Features

- **Image Compression**: Compress JPG, PNG, WebP images without losing quality
- **PDF Compression**: Reduce PDF file size while maintaining readability
- **Video Compression**: Compress videos for faster upload and download
- **ZIP Creation**: Compress multiple files into ZIP archives
- **Image Conversion**: Convert between JPG, PNG, WebP formats
- **Drag & Drop Upload**: Easy file upload with drag and drop
- **Progress Tracking**: Real-time compression progress
- **Mobile Friendly**: Responsive design for all devices
- **Dark Mode**: Toggle between light and dark themes
- **SEO Optimized**: Fast loading and search engine friendly

## Tech Stack

- **Framework**: Next.js 14 with App Router
- **Styling**: Tailwind CSS
- **Language**: TypeScript
- **Deployment**: Vercel

## Getting Started

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run the development server:
   ```bash
   npm run dev
   ```
   If the `next` command is not recognized in your terminal, you can also run:
   ```bash
   npx next dev
   ```
4. Open [http://localhost:3000](http://localhost:3000) in your browser

## Project Structure

```
compressorlove/
├── app/
│   ├── api/
│   │   └── compress/
│   │       └── image/
│   │           └── route.ts
│   ├── blog/
│   │   └── page.tsx
│   ├── tools/
│   │   ├── image-compressor/
│   │   │   └── page.tsx
│   │   ├── pdf-compressor/
│   │   │   └── page.tsx
│   │   ├── video-compressor/
│   │   │   └── page.tsx
│   │   ├── zip-compressor/
│   │   │   └── page.tsx
│   │   └── image-converter/
│   │       └── page.tsx
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── components/
│   ├── Navbar.tsx
│   ├── ToolCard.tsx
│   ├── UploadArea.tsx
│   ├── ProgressBar.tsx
│   └── Footer.tsx
├── public/
│   ├── sitemap.xml
│   └── robots.txt
├── package.json
├── next.config.js
├── tailwind.config.js
├── postcss.config.js
├── tsconfig.json
└── README.md
```

## API Integrations

The application includes placeholder API routes for:

- **Tinify API**: Image compression
- **CloudConvert API**: File conversion

To enable real compression, add your API keys to environment variables and implement the actual API calls in the route handlers.

## Deployment

Deploy to Vercel:

1. Push your code to GitHub
2. Connect your repository to Vercel
3. Deploy

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available under the [MIT License](LICENSE).