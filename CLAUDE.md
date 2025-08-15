# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a React-based password generator web application that creates cryptographically secure passwords in the browser. The app uses Material-UI components and Web Workers for performance, with no network requests - everything runs client-side.

## Development Commands

- **Build**: `npm run build` - Creates production build in `dist/` directory
- **Development server**: `npm start` - Starts webpack dev server with hot reload
- **Lint**: `npm run lint` - Runs ESLint on all JS/JSX files in src/
- **Format**: `npm run format` - Runs Prettier and ESLint --fix on all source files

## Architecture

### Component Structure
- **App** (`src/components/App/`): Root component managing state and layout
- **PasswordGenerator** (`src/components/PasswordGenerator/`): Core component handling password display, generation, and user interactions
- **Options** (`src/components/Options/`): Container for all password generation settings
- **SliderOption**, **SwitchOption**, **SwitchTextOption**: Reusable UI components for different setting types

### Password Generation System
- **PasswordGeneratorUtil** (`src/util/PasswordGeneratorUtil.js`): Main class coordinating password generation across multiple Web Workers
- **generate-password.worker.js**: Web Worker that performs the actual password generation using `Crypto.getRandomValues()`
- Multi-worker architecture utilizing `navigator.hardwareConcurrency` for parallel processing
- Implements request cancellation and timeout handling for responsive UI

### Key Design Patterns
- Uses Web Workers to prevent UI blocking during password generation
- Implements a request/response system with unique request IDs for worker coordination
- Promise-based API with proper error handling (TimeoutError, CancelError)
- Component state management uses class components with lifecycle methods

### Webpack Configuration
- **webpack.common.js**: Shared configuration with path aliases for clean imports:
  - `components/` → `src/components/`
  - `util/` → `src/util/`
  - `style/` → `src/style/`
  - `static/` → `static/`
- **webpack.dev.js**: Development configuration with dev server
- **webpack.prod.js**: Production build with optimizations

### Styling
- SCSS files co-located with components
- Global variables in `src/style/variables.scss`
- Material-UI theme integration