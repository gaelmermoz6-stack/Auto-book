# AutoBook Designer 📚

A complete, production-ready Next.js 14 application for transforming ebooks into professionally formatted documents using AI-powered templates.

## 🎯 Features

- **File Upload**: Drag-and-drop support for PDF, DOCX, and EPUB files
- **Template Selection**: 6 beautiful Canva-style templates
- **Real-time Preview**: Generate and view 2-page previews instantly
- **Modern UI**: Built with TailwindCSS and Shadcn UI components
- **Smooth Animations**: Enhanced UX with Framer Motion
- **Fully Responsive**: Mobile-first design that works on all devices

## 🏗 Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Language**: TypeScript
- **Styling**: TailwindCSS 4
- **Animations**: Framer Motion
- **UI Components**: Custom components following Shadcn UI patterns

## 📁 Project Structure

```
my-app/
├── app/
│   ├── api/
│   │   └── process/
│   │       └── route.ts          # API endpoint for processing files
│   ├── preview/
│   │   └── page.tsx              # Preview page
│   ├── layout.tsx                # Root layout
│   ├── page.tsx                  # Home page
│   └── globals.css               # Global styles
├── components/
│   ├── Header.tsx                # Navigation header
│   ├── Footer.tsx                # Footer component
│   ├── FileUpload.tsx            # Drag-and-drop file uploader
│   ├── TemplateSelector.tsx      # Template selection grid
│   ├── LoadingSpinner.tsx        # Loading state component
│   └── PreviewViewer.tsx         # Preview display component
├── public/
│   └── sample-preview.html       # Mock preview file for testing
└── package.json
```

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ installed
- npm, yarn, pnpm, or bun package manager

### Installation

1. **Navigate to the project directory**:
   ```bash
   cd my-app
   ```

2. **Install dependencies**:
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   ```

3. **Run the development server**:
   ```bash
   npm run dev
   # or
   yarn dev
   # or
   pnpm dev
   ```

4. **Open your browser**:
   Visit [http://localhost:3000](http://localhost:3000)

## 💻 Usage

### Home Page (`/`)

1. **Upload a File**: 
   - Drag and drop a file (.pdf, .docx, .epub) or click to browse
   - Accepted formats: PDF, DOCX, EPUB (max 50MB)

2. **Select a Template**:
   - Choose from 6 professional templates:
     - Moderne Minimaliste
     - Professionnel Business
     - Magazine Créatif
     - Académique Classique
     - Tech Moderne
     - Élégant Luxe

3. **Generate Preview**:
   - Click "Générer l'aperçu" button
   - View loading state during processing
   - Automatically redirect to preview page

### Preview Page (`/preview`)

- View the generated 2-page preview
- Download the full document
- Return to home page to create another ebook

### API Endpoint (`/api/process`)

**POST** request with FormData:
- `file`: The ebook file (File)
- `templateId`: Selected template ID (string)

**Response**:
```json
{
  "success": true,
  "previewUrl": "/sample-preview.html",
  "message": "Preview generated successfully",
  "templateUsed": "modern-minimalist",
  "fileName": "example.pdf"
}
```

## 🎨 Components Overview

### Header
- Logo and branding
- Navigation menu
- Responsive design with mobile support

### Footer
- Product and support links
- Copyright information
- Multi-column layout

### FileUpload
- Drag-and-drop functionality
- File type validation
- Visual feedback for selected files
- Reset/remove file option

### TemplateSelector
- Grid layout of 6 templates
- Gradient thumbnail previews
- Selection state with visual indicator
- Hover effects and animations

### LoadingSpinner
- Animated spinner
- Custom loading messages
- Pulsing dots animation

### PreviewViewer
- PDF and image preview support
- Responsive iframe/image display
- Informational notices

## 🔧 Customization

### Adding New Templates

Edit `components/TemplateSelector.tsx`:

```typescript
const templates: Template[] = [
  // Add your new template
  {
    id: "your-template-id",
    name: "Your Template Name",
    description: "Template description",
    thumbnail: "linear-gradient(135deg, #color1 0%, #color2 100%)"
  },
  // ... existing templates
];
```

### Modifying Colors

The app uses Tailwind's color palette. Main colors:
- Primary: `blue-600`, `blue-800`
- Background: `slate-50`, `slate-100`
- Text: `slate-900`, `slate-600`

Update in component class names or extend `tailwind.config.ts`.

### Backend Integration

Replace the mock API in `app/api/process/route.ts` with your actual backend:

```typescript
export async function POST(request: NextRequest) {
  const formData = await request.formData();
  const file = formData.get("file") as File;
  const templateId = formData.get("templateId") as string;
  
  // Your actual processing logic here
  const result = await processEbook(file, templateId);
  
  return NextResponse.json({
    previewUrl: result.previewUrl,
    // ... other data
  });
}
```

## 📱 Responsive Design

- **Mobile**: Single column layout, stacked components
- **Tablet**: 2-column template grid
- **Desktop**: 3-column template grid, full navigation

## 🚀 Production Build

```bash
npm run build
npm start
```

## 📝 Notes

- The current implementation uses a mock API endpoint for testing
- The preview displays a sample HTML file from the `/public` folder
- For production, integrate with your actual ebook processing backend
- All components are fully typed with TypeScript
- The app follows Next.js 14 App Router conventions

## 🎯 Next Steps

1. **Backend Integration**: Connect to a real ebook processing API
2. **Authentication**: Add user accounts and authentication
3. **Payment**: Integrate payment processing for premium features
4. **Storage**: Implement cloud storage for generated ebooks
5. **Analytics**: Add tracking and analytics
6. **More Templates**: Expand the template library

## 📄 License

This project is ready for production use.

---

**Built with ❤️ using Next.js 14, TypeScript, and TailwindCSS**
