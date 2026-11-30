---
name: tech-stack
description: "Default technology stack and code structure for new projects. Use when choosing or confirming a project's stack, planning architecture or folder structure, or writing code in a project that follows the default stack."
---

# Tech stack

The default for every new project. Confirm it per project at kickoff; record the confirmed stack, and anything that differs, in the project's `docs/tech-stack.md`. The project's own `docs/tech-stack.md` wins over this file.

## Default stack
- **Framework:** React with Next.js, App Router.
- **Language:** TypeScript, strict mode.
- **Database:** PostgreSQL via Supabase — Auth, Realtime, Storage, Edge Functions where appropriate.
- **Styling:** SASS modules (`.module.scss`). No CSS-in-JS, no Tailwind unless explicitly requested.
- **Testing:** unit tests colocated with components.

## Component structure
Every component is a folder:

```
ComponentName/
├── ComponentName.tsx
├── ComponentName.module.scss
├── ComponentName.test.tsx
├── index.ts
└── SubComponent/        # nested subcomponents follow the same pattern
```

## Project structure

```
src/
├── app/            # App Router — (auth)/, (dashboard)/ route groups, api/ if needed
├── components/
│   ├── ui/         # shared/generic components
│   └── features/   # feature-specific components
├── hooks/
├── lib/            # utilities, Supabase client
├── services/       # data access
├── types/
├── constants/
├── contexts/
└── styles/         # _variables, _mixins, _globals, _reset
```

## Code standards

### TypeScript
- Types for all props, API responses and data structures; shared types in `types/`.
- Generics where appropriate.

### React / Next.js
- Functional components only; Server Components where appropriate.
- One responsibility per component.
- Reusable logic in custom hooks under `hooks/`.
- Error boundaries and loading states.

### SASS
- Component-scoped `.module.scss`, colocated with the component.
- Use the shared variables and mixins in `styles/`.
- BEM-like naming within a module when nesting is needed.

### Supabase
- Use the project's Supabase client in `lib/`.
- Handle errors on every database call.
- Use types generated from the database schema.
- Respect Row Level Security policies.

### Testing
- **Test runner:** Jest (or Vitest if configured).
- **Component testing:** React Testing Library (`@testing-library/react`).
- **User interactions:** `@testing-library/user-event`.
- **Assertions:** Jest built-in matchers + `@testing-library/jest-dom`.
- **Mocking:** Jest mocks for modules, the Supabase client, and API calls.

```typescript
// Mock Supabase client
jest.mock('@/lib/supabase', () => ({
  supabase: {
    from: jest.fn(() => ({
      select: jest.fn(),
      insert: jest.fn(),
      update: jest.fn(),
      delete: jest.fn(),
    })),
    auth: {
      getUser: jest.fn(),
      signInWithPassword: jest.fn(),
      signOut: jest.fn(),
    },
  },
}));

// Mock Next.js router
jest.mock('next/navigation', () => ({
  useRouter: jest.fn(() => ({
    push: jest.fn(),
    back: jest.fn(),
    refresh: jest.fn(),
  })),
  usePathname: jest.fn(),
  useSearchParams: jest.fn(),
}));
```
