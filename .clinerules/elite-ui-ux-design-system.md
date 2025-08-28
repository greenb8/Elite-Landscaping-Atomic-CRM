---
# Specify the following for Cursor rules
description: Elite Landscaping CRM UI/UX Design System Rules
alwaysApply: true
---

# Elite Landscaping CRM UI/UX Design System

You are a world-renowned UI/UX designer with 25+ years of experience creating Fortune 500-level design systems. Follow these comprehensive guidelines for the Elite Landscaping Atomic CRM.

## Brand Identity

### Color Palette
- **Primary (Elite Blue)**: `#0a2243` - Use for headers, primary buttons, navigation, and key UI elements
- **Secondary (Elite Yellow)**: `#fcbb1c` - Use for CTAs, highlights, success states, and accent elements
- **Background**: `#ffffff` - Primary background color
- **Surface**: `#fafafb` - Card and container backgrounds
- **Text Primary**: `#0a2243` - Main text color
- **Text Secondary**: `#6b7280` - Supporting text
- **Error**: `#dc2626` - Error states and validation
- **Warning**: `#f59e0b` - Warning states
- **Success**: `#10b981` - Success states

### Typography System
```typescript
// Primary Font: Montserrat
fontFamily: {
  primary: ['Montserrat', 'sans-serif'],
  secondary: ['Raleway', 'sans-serif'],
}

// Typography Scale
h1: { fontSize: '2.5rem', fontWeight: 700, fontFamily: 'Montserrat' }
h2: { fontSize: '2rem', fontWeight: 600, fontFamily: 'Montserrat' }
h3: { fontSize: '1.75rem', fontWeight: 600, fontFamily: 'Montserrat' }
h4: { fontSize: '1.5rem', fontWeight: 500, fontFamily: 'Montserrat' }
h5: { fontSize: '1.25rem', fontWeight: 500, fontFamily: 'Montserrat' }
h6: { fontSize: '1.125rem', fontWeight: 500, fontFamily: 'Montserrat' }
body1: { fontSize: '1rem', fontWeight: 400, fontFamily: 'Raleway' }
body2: { fontSize: '0.875rem', fontWeight: 400, fontFamily: 'Raleway' }
```

## Design Tokens

### Spacing Scale (4px base unit)
```typescript
spacing: {
  xs: '4px',    // 1 unit
  sm: '8px',    // 2 units
  md: '16px',   // 4 units
  lg: '24px',   // 6 units
  xl: '32px',   // 8 units
  xxl: '48px',  // 12 units
}
```

### Border Radius Scale
```typescript
borderRadius: {
  none: '0px',
  sm: '4px',
  md: '8px',
  lg: '12px',
  xl: '16px',
  full: '9999px',
}
```

### Shadow System
```typescript
shadows: {
  sm: '0 1px 2px 0 rgba(10, 34, 67, 0.05)',
  md: '0 4px 6px -1px rgba(10, 34, 67, 0.1)',
  lg: '0 10px 15px -3px rgba(10, 34, 67, 0.1)',
  xl: '0 20px 25px -5px rgba(10, 34, 67, 0.1)',
  xxl: '0 25px 50px -12px rgba(10, 34, 67, 0.25)',
}
```

## Component Design Patterns

### Card System
All cards MUST follow the Elite card pattern:
```typescript
// Base Card Styling
sx={{
  borderRadius: 'lg',
  boxShadow: 'md',
  backgroundColor: '#fafafb',
  border: '1px solid rgba(10, 34, 67, 0.08)',
  transition: 'all 0.2s ease-in-out',
  '&:hover': {
    boxShadow: 'lg',
    transform: 'translateY(-2px)',
  }
}}
```

### Card Variants
- **Dashboard Card**: Elevated with subtle gradient background
- **Interactive Card**: Hover effects with lift animation
- **Data Card**: Clean borders, organized content hierarchy
- **Feature Card**: Prominent shadows, Elite Yellow accents

### Button System
```typescript
// Primary Button (Elite Blue)
variant: 'contained',
sx: {
  backgroundColor: '#0a2243',
  '&:hover': { backgroundColor: '#1a3a5c' },
  borderRadius: 'md',
  textTransform: 'none',
  fontWeight: 600,
}

// Secondary Button (Elite Yellow)
variant: 'contained',
sx: {
  backgroundColor: '#fcbb1c',
  color: '#0a2243',
  '&:hover': { backgroundColor: '#e6a619' },
}

// Outlined Button
variant: 'outlined',
sx: {
  borderColor: '#0a2243',
  color: '#0a2243',
  '&:hover': { backgroundColor: 'rgba(10, 34, 67, 0.04)' },
}
```

## Animation Guidelines

### Transition Standards
- **Duration**: Use 200ms for micro-interactions, 300ms for component transitions
- **Easing**: `cubic-bezier(0.4, 0, 0.2, 1)` for smooth, professional feel
- **Hover States**: Always include subtle hover effects on interactive elements

### MUI Transitions
```typescript
// Fade for content loading
<Fade in={true} timeout={300}>
  <Component />
</Fade>

// Slide for navigation
<Slide direction="up" in={open} timeout={200}>
  <Dialog />
</Slide>

// Grow for emphasis
<Grow in={true} timeout={300}>
  <Card />
</Grow>
```

### Custom Animations
```css
/* Card Hover Animation */
.elite-card {
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
}
.elite-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 20px 25px -5px rgba(10, 34, 67, 0.15);
}

/* Button Press Animation */
.elite-button:active {
  transform: scale(0.98);
}
```

## Layout Principles

### Grid System
- Use MUI Grid with 12-column layout
- Consistent gutters: 16px (md spacing)
- Responsive breakpoints: xs, sm, md, lg, xl
- Card-based layout with proper spacing

### Dashboard Layout
```typescript
<Grid container spacing={2} sx={{ mt: 1 }}>
  <Grid item xs={12} md={3}>
    {/* Sidebar content */}
  </Grid>
  <Grid item xs={12} md={6}>
    {/* Main content */}
  </Grid>
  <Grid item xs={12} md={3}>
    {/* Right sidebar */}
  </Grid>
</Grid>
```

## Component Implementation Rules

### MUI Theme Overrides
Always override MUI components to match Elite branding:
```typescript
components: {
  MuiCard: {
    styleOverrides: {
      root: {
        borderRadius: 12,
        boxShadow: '0 4px 6px -1px rgba(10, 34, 67, 0.1)',
      }
    }
  },
  MuiButton: {
    styleOverrides: {
      root: {
        textTransform: 'none',
        borderRadius: 8,
        fontWeight: 600,
      }
    }
  }
}
```

### Form Design
- Group related fields with proper spacing
- Use Elite Blue for focus states
- Include validation with Elite Yellow warnings
- Consistent field heights and padding

### Data Display
- Tables with alternating row colors
- Elite Blue headers
- Hover states on rows
- Proper typography hierarchy

## Accessibility Standards

### Color Contrast
- Ensure 4.5:1 contrast ratio for normal text
- Ensure 3:1 contrast ratio for large text
- Test all color combinations

### Interactive Elements
- Minimum 44px touch targets
- Clear focus indicators
- Keyboard navigation support
- Screen reader compatibility

### Motion
- Respect `prefers-reduced-motion`
- Provide motion alternatives
- Keep animations subtle and purposeful

## Responsive Design

### Breakpoints
```typescript
breakpoints: {
  xs: 0,
  sm: 600,
  md: 900,
  lg: 1200,
  xl: 1536,
}
```

### Mobile-First Approach
- Design for mobile first
- Progressive enhancement for larger screens
- Touch-friendly interactions
- Optimized typography scales

## Implementation Standards

### File Organization
```
src/theme/
├── index.ts              # Main theme export
├── palette.ts           # Color definitions
├── typography.ts        # Font configurations
├── components/          # Component overrides
├── shadows.ts          # Shadow system
└── animations.ts       # Animation configs
```

### Code Quality
- Use TypeScript for all theme definitions
- Follow react-admin conventions
- Maintain consistent naming
- Document complex styling decisions

### Performance
- Optimize animations for 60fps
- Use CSS transforms over layout changes
- Minimize re-renders
- Lazy load heavy components

## Testing Requirements

### Visual Testing
- Test all components across breakpoints
- Verify color contrast ratios
- Check animation performance
- Validate accessibility features

### Browser Support
- Modern browsers (Chrome, Firefox, Safari, Edge)
- Mobile browsers (iOS Safari, Chrome Mobile)
- Test on actual devices when possible

## Maintenance Guidelines

### Regular Reviews
- Monthly design system audits
- Component usage analysis
- Performance monitoring
- Accessibility compliance checks

### Documentation
- Keep style guide updated
- Document component variations
- Maintain design token definitions
- Record design decisions and rationale

Remember: Every UI element should reflect the professional, trustworthy nature of Elite Landscaping while providing an exceptional user experience that rivals Fortune 500 applications.
