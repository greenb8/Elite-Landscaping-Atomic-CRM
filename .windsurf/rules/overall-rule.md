---
trigger: always_on
---

# Atomic CRM Project Guidelines

## Core Principles

- Follow react-admin conventions and patterns throughout the application
- Leverage Supabase for all backend operations (database, auth, edge functions)
- Maintain strong TypeScript typing for early error detection
- Keep components composable and reusable following React best practices
- Prioritize developer experience and maintainability

## Documentation Requirements

- Update README.md when adding new features or changing setup procedures
- Document all custom hooks and components with JSDoc comments
- Keep /doc/developer files updated when modifying core functionality
- Include migration guides in /doc/migrations for database schema changes
- Maintain inline code comments for complex business logic
- Update CHANGELOG.md following semantic versioning conventions

## Architecture Decision Records

Create ADRs in /doc/adr for:
- Major dependency additions or updates
- Changes to react-admin data provider patterns
- Supabase schema modifications
- Authentication provider changes
- New integration patterns or API endpoints
- Performance optimization strategies

Follow the template in /doc/adr/template.md

## Code Style & Patterns

### TypeScript Standards
- Enable strict mode in tsconfig.json
- Define explicit return types for all functions
- Use interfaces over types for object definitions
- Avoid `any` type - use `unknown` when type is genuinely unknown
- Leverage generics for reusable components

### React & react-admin Conventions
- Use functional components with hooks exclusively
- Follow react-admin resource naming conventions (lowercase, plural)
- Implement custom components using react-admin's hooks and utilities
- Use react-admin's built-in components before creating custom ones
- Leverage react-admin's 230+ hooks for common functionality
- Follow the data provider conventions from ra-data-postgrest

### Component Structure
```
src/
├── components/       # Shared UI components
├── resources/       # react-admin resources (contacts, deals, etc.)
├── providers/       # Data and auth providers
├── hooks/          # Custom hooks
├── utils/          # Utility functions
└── types/          # TypeScript type definitions
```

### File Naming Conventions
- Components: PascalCase (e.g., `ContactList.tsx`)
- Hooks: camelCase with 'use' prefix (e.g., `useContactData.ts`)
- Utils: camelCase (e.g., `formatters.ts`)
- Types: PascalCase with .types.ts suffix (e.g., `Contact.types.ts`)
- Tests: Same name with .test.tsx/.test.ts suffix

## Supabase Integration

### Database Patterns
- Use Row Level Security (RLS) policies for all tables
- Create database types from Supabase schema
- Use Supabase realtime for live updates where appropriate
- Implement soft deletes using deleted_at timestamp
- Follow PostgreSQL naming conventions (snake_case)

### Edge Functions
- Place edge functions in /supabase/functions
- Use TypeScript for all edge functions
- Include proper CORS headers
- Implement rate limiting for public endpoints
- Log errors to Supabase logs

### Authentication
- Support multiple auth providers (Google, Azure, Auth0, Keycloak)
- Use Supabase Auth hooks for session management
- Implement proper redirect URLs for each environment
- Store user preferences in profiles table

## Testing Standards

### Unit Tests
- Required for all business logic functions
- Test custom hooks with @testing-library/react-hooks
- Mock Supabase client in tests
- Aim for >80% code coverage for utilities
- Place tests next to source files

### Integration Tests
- Test react-admin resources with full provider setup
- Verify data provider operations
- Test authentication flows
- Use MSW for API mocking

### E2E Tests
- Cover critical user journeys (login, CRUD operations)
- Test deals pipeline/kanban functionality
- Verify import/export features
- Test email-to-note functionality

### Test File Structure
```typescript
// *.test.tsx or *.test.ts
describe('ComponentName', () => {
  beforeEach(() => {
    // Setup
  });
  
  it('should handle expected behavior', () => {
    // Test implementation
  });
  
  it('should handle edge cases', () => {
    // Edge case testing
  });
});
```

## Data Provider Configuration

### Filter Conventions
- Use ra-data-postgrest filter syntax
- Filters use @ operator syntax (e.g., `first_name@eq`)
- Map FakeRest filters through supabaseAdapter for development
- Support complex filters with proper TypeScript types

### Resource Definitions
```typescript
// Follow this pattern for resources
export const ContactResource = {
  name: 'contacts',
  list: ContactList,
  show: ContactShow,
  edit: ContactEdit,
  create: ContactCreate,
  icon: ContactIcon,
};
```

## State Management

- Use react-admin's built-in store for UI state
- Leverage TanStack Query for server state
- Avoid redundant state management libraries
- Use React Context sparingly for cross-cutting concerns
- Implement optimistic updates for better UX

## Performance Optimization

- Implement pagination for all list views
- Use React.memo for expensive components
- Lazy load resource components
- Optimize bundle size with code splitting
- Use Supabase's query optimizations (select specific columns)
- Cache static assets with appropriate headers

## Security Best Practices

- Never expose Supabase anon key in production builds
- Implement proper RLS policies for all database tables
- Validate all inputs on both frontend and backend
- Sanitize user-generated content
- Use environment variables for sensitive configuration
- Implement CSRF protection for state-changing operations

## Deployment Guidelines

### Development
```bash
make install      # Install dependencies
make run         # Start dev server with Docker
make test        # Run test suite
make lint        # Run linting
```

### Production
- Build frontend with `make build`
- Deploy to CDN or GitHub Pages
- Configure Supabase instance with proper email provider
- Set up authentication callback URLs
- Enable appropriate auth providers
- Configure rate limits appropriately

### Environment Variables
```env
# Required environment variables
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
POSTMARK_API_TOKEN=        # For email features
POSTMARK_FROM_EMAIL=
POSTMARK_INBOUND_ADDRESS=
```

## CI/CD Pipeline

### GitHub Actions
- Run tests on all PRs
- Check TypeScript compilation
- Run linting and formatting checks
- Deploy to staging on develop branch
- Deploy to production on main branch
- Use secrets for sensitive environment variables

### Pre-commit Checks
```yaml
- TypeScript compilation
- ESLint with react-admin rules
- Prettier formatting
- Unit test execution
- Check for console.log statements
```

## Customization Guidelines

### Theming
- Modify theme in src/theme configuration
- Use Material-UI theme variables
- Support dark mode through MUI theme
- Maintain consistent spacing using theme.spacing()

### Adding Custom Resources
1. Create resource folder in src/resources
2. Implement List, Create, Edit, Show components
3. Define TypeScript interfaces
4. Add resource to App.tsx
5. Create Supabase migration if needed
6. Update data provider if required

### Custom Fields
- Extend database through migrations
- Update TypeScript types
- Create custom input/field components
- Follow react-admin Field/Input naming conventions

## Error Handling

- Use react-admin's notification system for user feedback
- Implement proper error boundaries
- Log errors to monitoring service
- Provide meaningful error messages
- Handle network failures gracefully
- Implement retry logic for transient failures

## Accessibility Standards

- Maintain WCAG 2.1 AA compliance
- Use semantic HTML elements
- Provide proper ARIA labels
- Ensure keyboard navigation works
- Test with screen readers
- Maintain proper color contrast ratios

## Monitoring & Analytics

- Implement error tracking (e.g., Sentry)
- Add performance monitoring
- Track user interactions for UX improvements
- Monitor Supabase usage and quotas
- Set up alerts for critical failures
- Log important business events

## Version Control

### Branch Strategy
- main: Production-ready code
- develop: Integration branch
- feature/*: New features
- bugfix/*: Bug fixes
- hotfix/*: Emergency production fixes

### Commit Messages
Follow conventional commits:
```
feat: Add email template customization
fix: Resolve contact import validation
docs: Update deployment guide
chore: Upgrade dependencies
refactor: Simplify auth provider logic
```

## Code Review Standards

### Review Checklist
- [ ] TypeScript types are properly defined
- [ ] react-admin conventions followed
- [ ] Tests included and passing
- [ ] Documentation updated
- [ ] No console.log statements
- [ ] Proper error handling implemented
- [ ] Accessibility requirements met
- [ ] Performance impact considered

## Migration Strategy

### Database Migrations
- Create migrations in /supabase/migrations
- Use sequential numbering
- Include rollback procedures
- Test migrations on staging first
- Document breaking changes

### Code Migrations
- Provide codemods when possible
- Include migration guides
- Use feature flags for gradual rollout
- Maintain backwards compatibility when feasible

## Support & Maintenance

- Keep dependencies up to date monthly
- Monitor security advisories
- Maintain compatibility with latest react-admin
- Regular Supabase version updates
- Performance audits quarterly
- Security audits bi-annually