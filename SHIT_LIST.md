# SHIT LIST: Code That's Genuinely Bad

## Files That Need Rewrites

### src/components/chat-bot.tsx
- **Race conditions** in MCP refresh logic with multiple setTimeout calls
- **God component** doing everything: auth, data fetching, UI, state management
- **Debug code committed** - 300+ lines of console.logs
- **useEffect hell** - 6+ effects with complex dependencies

### src/app/api/chat/route.ts
- **378 lines** of mixed concerns
- **Inline business logic** in HTTP handler
- **Complex tool loading** with nested safe() calls
- **Temperature hack** for GPT-5 models

### src/lib/utils.ts
- **Kitchen sink approach** - 435 lines of random utilities
- **Unused functions** like `objectFlow`, `Locker`, `createEmitter`
- **Over-engineered solutions** to simple problems

## Patterns That Should Be Abandoned

### State Management Anti-Patterns
- **Store scattering** - state accessed from everywhere
- **Complex selectors** with shallow comparison
- **Partialize overkill** in Zustand config

### Component Anti-Patterns
- **Props drilling** through 5+ levels
- **Dynamic imports** for basic components
- **Inline styles** mixed with Tailwind classes

### API Anti-Patterns
- **Route handlers** doing data validation, business logic, and responses
- **Nested try/catch** with inconsistent error handling
- **Magic strings** for tool names and config

## Code Smells

### In chat-bot.tsx
```typescript
// This is actual code - timing hacks for MCP refresh
setTimeout(async () => {
  // 100+ lines of complex logic
}, 500);
```

### In route.ts
```typescript
// Temperature hack for specific models
if (isGPT5Model) {
  streamTextOptions.temperature = 1;
} else {
  streamTextOptions.temperature = 0;
}
```

### In utils.ts
```typescript
// Over-engineered object manipulation
export function objectFlow<T extends Record<string, any>>(obj: T) {
  return {
    map: <R>(fn: (value: T[keyof T], key: keyof T) => R) => { /* 15 lines */ },
    filter: (fn: (value: T[keyof T], key: keyof T) => boolean) => { /* 10 lines */ },
    // ... 10 more methods
  };
}
```

## Quick Wins for Cleanup

1. **Delete all console.log statements** - they're everywhere
2. **Remove unused utility functions** - 80% are dead code
3. **Split chat-bot.tsx** into logical components
4. **Use proper error boundaries** instead of try/catch everywhere
5. **Remove feature flags** - hardcode decisions or use env vars
6. **Simplify database queries** - stop over-indexing everything