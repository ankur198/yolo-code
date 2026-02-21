# Ticket System - Specification

## Project Overview
- **Project name**: In-Browser Ticket System
- **Type**: Single-page web application
- **Core functionality**: Submit and view support tickets stored locally in browser using SQLite (sql.js)
- **Target users**: Anyone needing a simple ticket system without backend

## UI/UX Specification

### Layout Structure
- **Header**: App title and brief description
- **Main content**: Two-column layout on desktop, stacked on mobile
  - Left/Top: Ticket submission form
  - Right/Bottom: Ticket list view
- **Responsive breakpoints**:
  - Mobile: < 768px (single column)
  - Desktop: >= 768px (two columns)

### Visual Design
- **Color palette**:
  - Background: `#0f0f0f` (near black)
  - Card background: `#1a1a1a` (dark gray)
  - Primary accent: `#00d4aa` (teal/mint)
  - Secondary accent: `#ff6b6b` (coral red for delete)
  - Text primary: `#e0e0e0`
  - Text secondary: `#888888`
  - Border: `#333333`
- **Typography**:
  - Font family: "JetBrains Mono", monospace (for tech feel)
  - Headings: 1.5rem bold
  - Body: 0.9rem
- **Spacing**: 16px base unit, 24px between major sections
- **Visual effects**:
  - Subtle box shadows on cards
  - Hover transitions on buttons (0.2s ease)
  - Form inputs with focus glow effect

### Components

#### Ticket Form
- Title input (text, required)
- Description textarea (required)
- Priority select (Low/Medium/High)
- Submit button (primary accent color)

#### Ticket List
- Each ticket shows: title, description, priority badge, timestamp
- Priority badges: Low (gray), Medium (yellow), High (red)
- Delete button for each ticket
- Empty state message when no tickets

## Functionality Specification

### Core Features
1. **Create ticket**: Form submission adds ticket to SQLite database
2. **View tickets**: List all tickets sorted by newest first
3. **Delete ticket**: Remove ticket from database
4. **Persistent storage**: Data survives page refresh (IndexedDB via sql.js)

### Data Model
```
tickets:
  - id: INTEGER PRIMARY KEY AUTOINCREMENT
  - title: TEXT NOT NULL
  - description: TEXT NOT NULL
  - priority: TEXT ('low', 'medium', 'high')
  - created_at: DATETIME DEFAULT CURRENT_TIMESTAMP
```

### User Interactions
- Fill form → Click submit → Ticket appears in list
- Click delete → Ticket removed from list
- Page refresh → Tickets persist

## Acceptance Criteria
- [ ] Form validates required fields before submission
- [ ] New tickets appear immediately in the list
- [ ] Tickets persist after page refresh
- [ ] Delete removes ticket permanently
- [ ] Responsive layout works on mobile and desktop
- [ ] No console errors on load or interaction
