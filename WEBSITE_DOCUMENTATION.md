# NotionFlow Website Documentation

## Overview
**NotionFlow** is a modern web application for creating and managing Notion-powered websites. Built with React, TypeScript, and Tailwind CSS, it provides a clean, professional interface for users to deploy and customize websites from Notion pages.

## Technical Stack

### Frontend Framework
- **React 18.3.1** - Main UI framework with Strict Mode enabled
- **TypeScript 5.2.2** - Type safety and enhanced development experience
- **Vite 5.2.0** - Build tool and development server
- **React Router DOM 6.22.3** - Client-side routing for navigation

### Styling & UI
- **Tailwind CSS 4.0.0** - Utility-first CSS framework with custom theme
- **Framer Motion 11.0.0** - Animations and micro-interactions
- **Lucide React 0.454.0** - Icon library (via Material Symbols)

### Development Tools
- **ESLint** - Code linting with React and TypeScript support
- **PostCSS** - CSS processing
- **Autoprefixer** - CSS vendor prefixing

## Application Structure

### Core Files
```
src/
├── App.tsx           # Main application component with routing
├── SiteEditor.tsx     # Site editor page component
├── main.tsx          # Application entry point with BrowserRouter
└── index.css         # Global styles and Tailwind configuration
```

### Component Architecture
- **AppContent**: Top-level component with routing logic
- **Dashboard**: Main dashboard component with site management
- **SiteEditor**: Full-featured site editing interface
- **CreateModal**: Enhanced site creation form component

### Configuration Files
```
├── package.json      # Dependencies and scripts
├── vite.config.ts    # Vite configuration
├── tsconfig.json     # TypeScript configuration
├── tsconfig.app.json # App-specific TypeScript config
└── tsconfig.node.json # Node/Build TypeScript config
```

## Features & Functionality

### 1. Sidebar Navigation
- **Fixed positioning** with backdrop blur effects
- Navigation items: Sites, Themes, Domains, Account, Support
- Active state highlighting with shadows
- User profile section with avatar and plan status
- Dark mode toggle (UI only)

### 2. Sites Management
- **Grid layout** displaying site cards
- Search functionality for filtering sites
- Status indicators (Live/Draft) with pulse animations
- Site cards with hover effects and preview images

### 3. Create New Site Modal
- **Modal overlay** with backdrop blur and enhanced design
- Form inputs for site name, subdomain, and Notion URL
- Animated entry/exit transitions with Framer Motion
- Auto-generated subdomain suffix (.notionflow.site)
- **Amber accent theme** with custom styling
- **Help accordion** for Notion URL instructions
- Visual hierarchy with icon headers and improved UX

### 4. Site Cards
- **Premium card design** with hover animations
- Site preview images with overlay status badges
- Edit site and Notion page links
- Responsive grid layout (1-4 columns for better space utilization)
- **Status indicators**: Live (green pulse) and Draft (gray)

### 5. Site Editor Page (Attio Style)
- **Three-column layout**: 68px navigation rail, 320px settings panel, full preview area
- **Black & white theme**: Modern Attio-inspired design with minimal aesthetic
- **Left navigation rail**: Vertical icon-based navigation with active states and labels
- **Settings panel**: Site info with plan badge, publishing options, interactive checklist
- **Live preview**: Full site preview with desktop/mobile toggle and zoom controls
- **Interactive checklist**: Toggleable setup items with completion progress (4/6)
- **Pro Plan section**: Upgrade prompts with feature benefits and CTA buttons
- **Responsive controls**: View mode switcher, zoom, and fullscreen options
- **Site branding**: Dynamic favicon, site name, and free/pro plan indicators

### 6. Status Bar
- **Fixed positioning** at bottom-right
- Real-time metrics: Total Visits (12.4k), Storage (42%), System Status
- Glass morphism effect with backdrop blur
- **Animated entry** with delayed appearance

## Design System

### Color Palette
```css
--color-primary: #3b82f6 (Blue 500) - Main UI elements
--color-primary-hover: #2563eb (Blue 600) - Hover states
--color-primary-light: #dbeafe (Blue 100) - Background accents
--color-bg-main: #F9FAFB (Gray 50) - Main background
--color-bg-sidebar: #F3F4F6 (Gray 100) - Sidebar background
--color-border-light: #E5E7EB (Gray 200) - Border elements
```

### Color Scheme Variations
```css
/* Dashboard (Blue Theme) */
--color-primary: #3b82f6

/* Create Modal (Amber Theme) */
--color-primary-amber: #f59e0b - Modal accents and highlights
--color-amber-50: #fffbeb - Background highlights
--color-amber-100: #fef3c7 - Border highlights
--color-amber-200: #fde68a - Border tones
--color-amber-500: #f59e0b - Primary amber
--color-amber-900: #78350f - Text accents

/* SiteEditor (Attio Black & White Theme) */
--color-canvas: #F5F5F7 - Main background
--color-panel: #FFFFFF - Panel backgrounds
--color-rail: #FFFFFF - Navigation rail
--color-border-subtle: #EBEBEB - Subtle borders
--color-attio-gray: #636366 - Gray text
--color-attio-hover: #F2F2F7 - Hover states
--border-radius-attio: 6px - Consistent border radius
```

### Typography
- **Font Family**: Inter, system-ui fallback
- **Font Weights**: Regular (400), Medium (500), Bold (700), Black (900)
- **Responsive sizing** using Tailwind utilities

### Shadows
- **Soft Shadow**: Subtle elevation for UI elements
- **Premium Shadow**: Enhanced depth for hover states
- **Custom component shadows** for specific use cases

### Components
- **Sidebar Items**: Rounded corners, hover states, active highlighting
- **Premium Cards**: Border transitions, shadow effects, overflow handling
- **Glass Effect**: Backdrop blur with semi-transparent backgrounds
- **Navigation Rail**: 68px vertical navigation with icon and label buttons
- **Checklist Items**: Interactive buttons with completion states and dashed borders
- **Modal Enhancements**: Amber-themed overlays with visual hierarchy
- **View Mode Toggles**: Desktop/mobile switcher with active states
- **Progress Indicators**: Visual completion tracking with counters
- **Attio Buttons**: Primary (black) and secondary (white) button styles
- **Site Editor Controls**: Zoom, refresh, and fullscreen functionality
- **Pro Plan Cards**: Feature lists with checkmarks and upgrade CTAs

## User Interface Elements

### Interactive Elements
- **Buttons**: Primary (blue), secondary (gray), with hover/tap animations
- **Inputs**: Focus states with ring effects, placeholder styling
- **Cards**: Hover lift effect, scale transitions, border color changes

### Animations
- **Page transitions**: Layout animations for grid items
- **Modal animations**: Scale and fade effects
- **Micro-interactions**: Button scale, card hover, status pulse

### Responsive Design
- **Grid system**: Responsive columns (1 on mobile, 2 on md, 4 on lg)
- **Flexible layouts**: Flexbox for sidebar, grid for site cards
- **Mobile optimization**: Touch-friendly buttons and spacing
- **SiteEditor Responsive**: Three-column layout with fixed navigation rail
- **View Mode Switching**: Desktop/mobile preview modes in SiteEditor
- **Adaptive Components**: Content reflows based on available space
- **Responsive Typography**: Dynamic text sizing across breakpoints

## Data & State Management

### State (React Hooks)
- **useState**: Active tab, search query, modal visibility, form data
- **useMemo**: Filtered sites based on search
- **useNavigate**: Programmatic navigation for routing
- **useLocation**: Current route detection (React Router)

### Routing State
- **BrowserRouter**: Client-side routing wrapper
- **Routes & Route**: Navigation path definitions
- **Navigation Flow**: `/` (dashboard) ↔ `/siteeditor` (editor)

### Mock Data Structures
```typescript
interface Site {
  title: string;
  url: string;
  image: string;
  status: 'Live' | 'Draft';
}

interface ChecklistItem {
  id: string;
  label: string;
  completed: boolean;
}

interface DashboardProps {
  activeTab: string;
  setActiveTab: (tab: string) => void;
  search: string;
  setSearch: (search: string) => void;
  isModalOpen: boolean;
  setIsModalOpen: (open: boolean) => void;
  newSiteName: string;
  setNewSiteName: (name: string) => void;
  newSubdomain: string;
  setNewSubdomain: (subdomain: string) => void;
  filteredSites: any[];
  navigate: (path: string) => void;
}

interface SiteEditorProps {
  onBack: () => void;
  siteName: string;
  subdomain: string;
}
```

### Sample Sites
1. **Design Portfolio 2024** - portfolio.notionflow.site (Live)
2. **Engineering Blog** - tech-notes.notionflow.site (Live)
3. **Product Wiki** - internal-wiki.notionflow.site (Draft)

## Build & Development

### Available Scripts
```bash
npm run dev      # Start development server
npm run build    # Build for production (TypeScript + Vite)
npm run lint     # Run ESLint
npm run preview  # Preview production build
```

### Development Workflow
1. **Hot Module Replacement** via Vite
2. **TypeScript compilation** during build
3. **ESLint integration** for code quality
4. **Tailwind CSS processing** with PostCSS

## Accessibility Considerations
- **Semantic HTML5** elements
- **ARIA labels** where appropriate
- **Keyboard navigation** support
- **Focus states** for interactive elements
- **Color contrast** compliance

## Performance Optimizations
- **React Strict Mode** for development warnings
- **Framer Motion** optimized animations
- **Image lazy loading** (implied for site previews)
- **Component memoization** with useMemo

## Browser Compatibility
- **Modern browsers** with ES6+ support
- **CSS custom properties** (CSS variables)
- **Flexbox and Grid** layout support
- **Intersection Observer** (for future scroll features)

## Navigation Flow
1. **Dashboard (`/`)**: Main site management interface
2. **Create Site**: Click "Create site" button → Open modal
3. **Form Submission**: Fill modal → Click "Create Site" → Navigate to SiteEditor
4. **SiteEditor (`/siteeditor`)**: Attio-style site editing interface
5. **Return Navigation**: Click "Back" button → Return to dashboard
6. **Browser History**: Full back/forward navigation support
7. **SiteEditor Sections**: Navigate between Site, Settings, Domains, Pages, SEO, Design, Nav, Code, Options, Files, Stats
8. **View Mode Switching**: Toggle between desktop and mobile preview modes

## Current Implementation Status

### Completed Features
- ✅ **Main dashboard** with site management and search
- ✅ **Enhanced site creation modal** with amber theme and help accordion
- ✅ **SiteEditor page** with Attio-style black & white theme
- ✅ **React Router integration** for client-side navigation
- ✅ **Interactive checklist** with progress tracking and completion states
- ✅ **Responsive grid layout** (4 cards per row)
- ✅ **Search functionality** for filtering sites
- ✅ **Animated modal** with backdrop blur effects
- ✅ **View mode toggles** (desktop/mobile preview)
- ✅ **Component architecture** with prop interfaces
- ✅ **Attio-style navigation rail** with 12 editor sections
- ✅ **Pro Plan upgrade section** with feature benefits
- ✅ **Live preview controls** with zoom and fullscreen options
- ✅ **Modern black & white theme** with consistent design language

### Technical Features
- ✅ **TypeScript interfaces** for complete type safety
- ✅ **React Router DOM** for client-side routing
- ✅ **React hooks** for state management
- ✅ **Tailwind CSS theming** with multiple color schemes
- ✅ **Framer Motion** animations throughout
- ✅ **Component composition** and reusability
- ✅ **Prop drilling** with typed interfaces
- ✅ **Responsive design** across all breakpoints

### Enhanced User Experience
- ✅ **Amber-themed modal** for visual hierarchy
- ✅ **Help accordion** with smooth animations
- ✅ **Progress tracking** in SiteEditor checklist
- ✅ **Live preview** with responsive modes
- ✅ **Smooth transitions** between pages
- ✅ **Interactive elements** with hover states
- ✅ **Glass morphism effects** for modern UI

## Future Enhancements
- **Themes section** for customization and dark mode
- **Domain management** for custom domains  
- **Account management** for user settings
- **Support system** for help documentation
- **Analytics integration** for site tracking
- **Custom domain configuration** in checklist
- **Real-time preview** updates in SiteEditor
- **Template library** for quick site creation
- **Collaborative editing** features
- **Advanced SEO** settings and customization

## Deployment Notes
- **Static site generation** possible with Vite
- **Environment variables** for API endpoints
- **Build optimization** with code splitting
- **Asset optimization** and compression

## API Integration Points
- **Notion API** for page content fetching
- **Analytics API** for visit tracking
- **Storage API** for usage metrics
- **User authentication** system (implied)

---

This documentation provides a comprehensive overview of the NotionFlow application architecture, design system, and implementation details for other chat models and developers to understand and work with the codebase effectively.

**Last Updated**: February 2026  
**Version**: 2.1.0 (Attio-style SiteEditor with enhanced design)

---

## Changelog

### Version 2.1.0 (Current)
- 🎨 **Attio-style SiteEditor** redesign with black & white theme
- 📐 **68px navigation rail** with 12 editor sections and labels
- 🎯 **Enhanced layout**: 320px settings panel with organized sections
- ✨ **Modern button styles**: Primary (black) and secondary (white) attio-btn classes
- 📋 **Improved checklist**: Better visual hierarchy and completion states
- 💎 **Pro Plan section**: Feature benefits with checkmarks and upgrade CTAs
- 🎭 **Consistent design language**: 6px border radius throughout SiteEditor
- 🎪 **Enhanced color scheme**: Canvas (#F5F5F7), panel (#FFFFFF), subtle borders (#EBEBEB)
- 🔍 **Preview controls**: Zoom, refresh, and fullscreen functionality
- 📱 **View mode switching**: Desktop and mobile preview with active states

### Version 2.0.0 (Previous)
- 🚀 Added React Router DOM for client-side navigation
- ✨ Implemented full-featured SiteEditor page
- 🎨 Enhanced Create Modal with amber theme and help accordion
- 🏗️ Restructured component architecture with proper interfaces
- 📱 Added responsive design improvements
- ✅ Interactive checklist with progress tracking
- 🔄 View mode toggles (desktop/mobile) in SiteEditor
- 🧩 Enhanced component composition and reusability

### Version 1.0.0 (Original)
- ✅ Core dashboard with site management
- 📊 Site cards with status indicators
- 🔍 Search functionality
- 📋 Status bar with metrics