# Project Specification

## Project Overview

**Project Name:** Reigns  
**Type:** React Native Mobile Application  
**Version:** 1.0.0  
**Description:** A React Native application built with Expo and React Native Reusables, featuring cross-platform support for iOS, Android, and Web.

## Tech Stack

### Core Framework
- **React Native** (0.81.5) - Mobile app framework
- **React** (19.1.0) - UI library
- **Expo** (54.0.0) - Development platform and toolchain
- **Expo Router** (6.0.10) - File-based routing system

### Navigation & Routing
- **React Navigation** (7.0.0) - Navigation library
- **Expo Router** - File-based routing with typed routes enabled

### UI & Styling
- **React Native Reusables** - Component library
- **Tailwind CSS** (3.4.14) - Utility-first CSS framework
- **NativeWind** (4.2.1) - Tailwind CSS for React Native
- **Tailwind CSS Animate** - Animation utilities
- **Lucide React Native** (0.545.0) - Icon library

### State Management & Interactivity
- **React Native Reanimated** (4.1.1) - Animation library
- **React Native Gesture Handler** (2.29.1) - Touch gesture handling
- **React Native Swiper List** (3.0.0) - Swiper component

### Development Tools
- **TypeScript** (5.9.2) - Type safety
- **Prettier** (3.6.2) - Code formatting
- **Babel** (7.26.0) - JavaScript compiler

## Project Structure

```
reigns/
├── app/                    # Expo Router pages and layouts
│   ├── _layout.tsx        # Root layout with theme provider
│   ├── +html.tsx          # HTML template for web
│   ├── +not-found.tsx     # 404 page
│   └── index.tsx          # Home page
├── components/
│   └── ui/                # Reusable UI components
│       ├── button.tsx     # Button component with variants
│       ├── icon.tsx       # Icon wrapper component
│       └── text.tsx       # Text component with context
├── lib/
│   ├── theme.ts           # Theme configuration (light/dark)
│   └── utils.ts           # Utility functions
├── assets/
│   └── images/            # App icons and images
└── global.css             # Global styles and CSS variables
```

## Design System

### Theme Configuration
- **Light/Dark Mode Support** - Automatic theme switching
- **CSS Variables** - HSL color system with semantic naming
- **Design Tokens** - Consistent spacing, colors, and typography

### Color Palette
- **Primary:** Neutral grayscale system
- **Semantic Colors:** Destructive (red), muted, accent
- **Chart Colors:** 5-color palette for data visualization
- **Border Radius:** 0.625rem base radius with variations

### Component Variants
- **Button Variants:** default, destructive, outline, secondary, ghost, link
- **Button Sizes:** default, sm, lg, icon
- **Platform-specific:** Different styles for web vs native

## Code Conventions

### TypeScript Configuration
- **Strict Mode:** Enabled for type safety
- **Path Aliases:** 
  - `@/components` → `./components`
  - `@/lib` → `./lib`
  - `@/hooks` → `./hooks`
  - `@/components/ui` → `./components/ui`

### Code Style (Prettier)
- **Print Width:** 100 characters
- **Tab Width:** 2 spaces
- **Quotes:** Single quotes
- **Trailing Comma:** ES5
- **Plugins:** Tailwind CSS plugin with `cva` function support

### Component Patterns
- **Class Variance Authority (CVA):** For component variants
- **Compound Components:** Using React Context for related components
- **Platform-specific Code:** Conditional logic for web vs native
- **Accessibility:** Proper ARIA attributes and semantic HTML

### File Naming
- **Components:** PascalCase (e.g., `Button.tsx`)
- **Utilities:** camelCase (e.g., `utils.ts`)
- **Pages:** kebab-case or index files for routes
- **Assets:** Descriptive names with appropriate extensions

## Development Workflow

### Available Scripts
```bash
npm run dev          # Start development server with cache reset
npm run android      # Run on Android emulator
npm run ios          # Run on iOS simulator
npm run web          # Run in web browser
npm run clean        # Clean node_modules and .expo
```

### Development Features
- **Hot Reloading:** Fast refresh during development
- **Expo Go:** Quick testing on physical devices
- **Metro Bundler:** Fast JavaScript bundling
- **New Architecture:** Enabled for performance improvements
- **Edge to Edge:** Full-screen experience on Android

## Platform Support

### Target Platforms
- **iOS:** iPhone and iPad support
- **Android:** Edge-to-edge enabled
- **Web:** Static output with Metro bundler

### Expo Configuration
- **Scheme:** `reigns` for deep linking
- **Orientation:** Portrait only
- **New Architecture:** Enabled
- **Typed Routes:** Enabled for better TypeScript support

## Build & Deployment

### Build Tools
- **Metro:** JavaScript bundler for all platforms
- **Expo CLI:** Development and building
- **EAS (Expo Application Services):** Recommended for deployment

### Asset Handling
- **Asset Bundle Patterns:** All files included
- **Adaptive Icons:** Android adaptive icon support
- **Splash Screen:** Configured for all platforms

## Testing & Quality

### Type Safety
- **TypeScript:** Full type coverage
- **Typed Routes:** Route parameter type checking
- **Component Props:** Strict typing for all components

### Code Quality
- **Prettier:** Automatic code formatting
- **ESLint:** Recommended for React Native projects
- **Tailwind Plugin:** Consistent class ordering

## Performance Optimizations

### Bundle Optimization
- **Metro:** Optimized bundling
- **Code Splitting:** Route-based splitting
- **Asset Optimization:** Image and asset optimization

### Runtime Performance
- **React Native Reanimated:** Native animations
- **Gesture Handler:** Smooth touch interactions
- **New Architecture:** Improved JavaScript bridge performance

## Security Considerations

### Dependencies
- **Regular Updates:** Keep dependencies updated
- **Security Scanning:** Recommended for production
- **Minimal Permissions:** Only necessary app permissions

### Data Handling
- **No External APIs:** Currently self-contained
- **Local Storage:** Consider secure storage options
- **Network Security:** HTTPS for any external requests

## Future Enhancements

### Potential Features
- **State Management:** Consider Redux Toolkit or Zustand
- **Testing:** Jest and React Native Testing Library
- **CI/CD:** GitHub Actions for automated testing
- **Analytics:** Crashlytics or similar for monitoring

### Scalability
- **Modular Architecture:** Feature-based organization
- **Component Library:** Expand reusable components
- **Design System:** Comprehensive style guide
- **Documentation:** Storybook for component showcase