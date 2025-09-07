# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a monorepo using pnpm workspaces with two main applications:

- **web**: Next.js 15 application using React 19, TypeScript, and Tailwind CSS (v4)
- **admin**: Vite + React 19 application using TypeScript

## Development Commands

### Root Level Commands (from project root)
- `pnpm dev:web` - Start the Next.js development server with Turbopack
- `pnpm dev:admin` - Start the Vite development server for admin
- `pnpm build:web` - Build the Next.js application
- `pnpm build:admin` - Build the admin application (runs TypeScript check first)

### Package-Specific Commands (run from web/ or admin/ directories)
- `pnpm dev` - Start development server for current package
- `pnpm build` - Build current package
- `pnpm lint` - Run ESLint for current package
- `pnpm start` - Start production server (Next.js only)
- `pnpm preview` - Preview built Vite app (admin only)

## Architecture

### Monorepo Structure
- **Root**: Contains workspace configuration and shared development dependencies
- **web/**: Next.js application with App Router
  - Uses Turbopack for faster builds and development
  - Configured with Tailwind CSS v4 and PostCSS
  - App Router structure in `src/app/`
- **admin/**: Vite-based React application
  - Standard Vite + React + TypeScript setup
  - Source files in `src/`
  - Separate TypeScript configurations for app and Node.js

### Key Configuration Files
- `pnpm-workspace.yaml`: Defines workspace packages
- `web/next.config.ts`: Next.js configuration with Turbopack
- `admin/vite.config.ts`: Vite configuration
- Both packages have their own ESLint configurations

### Technology Stack
- **Package Manager**: pnpm (v10.5.2)
- **Frontend Frameworks**: Next.js 15 (web), Vite (admin)
- **UI Library**: React 19
- **Language**: TypeScript 5.6+
- **Styling**: Tailwind CSS v4 (web package)
- **Build Tools**: Turbopack (Next.js), Vite
- **Linting**: ESLint 9 with framework-specific configs

## Development Notes

- Both applications are currently in starter/template state
- The web package uses Next.js App Router with the new `src/app` directory structure
- Turbopack is enabled for both development and production builds in the web package
- The admin package uses modern Vite with React 19 and TypeScript ESLint integration
- Each workspace has its own dependencies and can be developed independently