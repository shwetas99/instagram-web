# AGENTS.md

Guide for AI agents working on the Instagram Web clone codebase.

## Project Overview

**Instagram Web** is a full-stack Instagram clone where users can create posts, share stories, message friends, and discover content. Built with Next.js 15.5 (App Router) on the frontend and Express.js on the backend, connected via Socket.IO for real-time features like messaging, typing indicators, and online status.

### Tech Stack

**Frontend:**
- Next.js 15.5 (App Router, Turbopack)
- TypeScript 5
- Tailwind CSS 4
- Zustand (state management)
- TanStack Query / React Query (data fetching)
- Better Auth (authentication)
- Socket.IO Client (real-time)
- Framer Motion (animations)
- Radix UI (accessible components)
- React Hook Form (forms)
- Axios (HTTP client)

**Backend:**
- Node.js with Express.js 5
- TypeScript 5
- MongoDB with Mongoose ORM
- Better Auth (authentication)
- Socket.IO (real-time)
- Cloudinary (image uploads)
- Nodemailer (emails)
- bcrypt.js (password hashing)
- Sharp (image processing)

## Project Structure

```
instagram-web/
├── frontend/
│   ├── src/
│   │   ├── app/              # Next.js App Router pages
│   │   │   ├── page.tsx      # Home feed (/)
│   │   │   ├── [username]/   # User profile pages
│   │   │   ├── explore/      # Explore page
│   │   │   ├── messages/     # Messages page
│   │   │   ├── notifications/# Notifications page
│   │   │   ├── search/       # Search page
│   │   │   ├── login/        # Login page
│   │   │   ├── register/     # Registration page
│   │   │   ├── layout.tsx    # Root layout
│   │   │   └── globals.css   # Global styles
│   │   ├── components/       # React components
│   │   │   ├── ui/           # Reusable UI components
│   │   │   ├── Feed.tsx      # Main feed component
│   │   │   ├── Messages.tsx  # Chat interface
│   │   │   ├── Explore.tsx   # Explore grid
│   │   │   ├── Search.tsx    # Search interface
│   │   │   └── ...           # Other feature components
│   │   ├── auth/             # Better Auth client setup
│   │   ├── config/           # Configuration (axios instance, etc.)
│   │   ├── hooks/            # Custom React hooks
│   │   ├── lib/              # Utility libraries
│   │   ├── store/            # Zustand stores
│   │   │   └── store.ts      # All Zustand stores
│   │   └── types/            # TypeScript type definitions
│   ├── public/               # Static assets
│   ├── package.json
│   ├── next.config.ts
│   ├── tailwind.config.ts
│   ├── tsconfig.json
│   └── biome.json            # Biome linter config
│
└── backend/
    ├── src/
    │   ├── auth/             # Better Auth server setup
    │   ├── config/           # Database, Cloudinary config
    │   ├── controllers/      # Request handlers
    │   │   ├── post.controller.ts
    │   │   ├── user.controller.ts
    │   │   ├── message.controller.ts
    │   │   ├── story.controller.ts
    │   │   └── notification.controller.ts
    │   ├── middlewares/      # Auth, error handling
    │   ├── models/           # Mongoose schemas
    │   │   ├── user.model.ts
    │   │   ├── post.model.ts
    │   │   ├── message.model.ts
    │   │   ├── story.model.ts
    │   │   └── notification.model.ts
    │   ├── routes/           # Express routes
    │   ├── socket/           # Socket.IO setup
    │   │   └── socket.ts     # Real-time event handlers
    │   ├── utils/            # Helper functions
    │   └── server.ts         # Express app entry point
    ├── package.json
    └── tsconfig.json
```

## Key Features & Where They Live

### Feed (`/`)
- **Component**: `frontend/src/components/Feed.tsx`
- **Backend**: `backend/src/controllers/post.controller.ts`
- Shows posts from followed users with infinite scroll
- Stories carousel at the top

### Messages (`/messages`)
- **Component**: `frontend/src/components/Messages.tsx`, `ChatMessages.tsx`
- **Backend**: `backend/src/socket/socket.ts`, `backend/src/models/message.model.ts`
- Real-time one-on-one chat with Socket.IO
- Typing indicators, read receipts, online status

### Profile (`/[username]`)
- **Page**: `frontend/src/app/[username]/`
- **Component**: `frontend/src/components/ui/user-profile.tsx`
- **Backend**: `backend/src/controllers/user.controller.ts`
- User posts grid, follower counts, bio, edit profile

### Explore (`/explore`)
- **Component**: `frontend/src/components/Explore.tsx`
- **Backend**: `backend/src/controllers/post.controller.ts`
- Discover posts from accounts user doesn't follow

### Search (`/search`)
- **Component**: `frontend/src/components/Search.tsx`
- **Backend**: `backend/src/controllers/user.controller.ts`, `post.controller.ts`
- Search users and posts by keyword

### Stories
- **Component**: `frontend/src/components/ui/stories.tsx`, `story-viewer.tsx`
- **Backend**: `backend/src/controllers/story.controller.ts`
- 24-hour ephemeral stories with viewer

### Notifications (`/notifications`)
- **Component**: `frontend/src/components/Notification.tsx`
- **Backend**: `backend/src/controllers/notification.controller.ts`
- Real-time alerts for likes, comments, follows

### Authentication
- **Components**: `frontend/src/components/LoginForm.tsx`, `RegisterForm.tsx`
- **Backend**: `backend/src/auth/auth.ts`
- Better Auth handles email/password, OAuth (GitHub, Google), email verification, password reset

## How to Work with This Codebase

### State Management

**Zustand stores** (`frontend/src/store/store.ts`):
- `useUserStore` - Current user data (persisted to localStorage)
- `useSocketStore` - Socket.IO connection
- `useOnlineUsersStore` - List of online user IDs
- `useLastMessagesStore` - Chat conversations and available users
- `useUnreadStore` - Unread message counts per chat
- `useSessionExpiredStore` - Session expiration state

**TanStack Query** for server state:
- Used for fetching posts, messages, user profiles, etc.
- Query keys follow pattern: `["resource", id]` (e.g., `["chats", userId]`)
- Automatic refetching and caching

### Real-time with Socket.IO

**Frontend** (`frontend/src/app/socketProvider.tsx`):
- Socket connection initialized in provider
- Stored in `useSocketStore`

**Backend** (`backend/src/socket/socket.ts`):
- Handles events: `sendMessage`, `typing`, `messagesRead`, `newMessage`, `onlineUsers`
- Emits to specific users via socket rooms

**Common pattern**:
```typescript
// Listen for events
socket?.on("eventName", (data) => {
  // Handle event, refetch queries
  queryClient.refetchQueries({ queryKey: ["resource"] })
})

// Emit events
socket?.emit("eventName", payload, (response) => {
  // Handle response
})

// Clean up
return () => {
  socket?.off("eventName")
}
```

### API Calls

**Frontend** uses axios instance (`frontend/src/config/axios.ts`):
```typescript
import axios_instance from "@/config/axios"

const { data } = await axios_instance.get("/endpoint")
```

**Backend routes** (`backend/src/routes/`):
- Mounted in `server.ts`
- Controllers handle business logic
- Middleware for auth, validation

### Styling

**Tailwind CSS 4**:
- Utility-first classes
- Custom colors defined in config
- Responsive with `sm:`, `md:`, `lg:` prefixes
- Dark mode not currently implemented

**Common patterns**:
- Flexbox layouts: `flex items-center justify-between`
- Spacing: `p-4`, `m-2`, `gap-4`
- Borders: `border`, `border-gray-200`, `rounded-lg`
- Hover states: `hover:bg-gray-100`
- Transitions: `transition-all duration-200`

### Component Patterns

**Functional components with hooks**:
```typescript
const ComponentName = () => {
  const [state, setState] = useState<Type>(initialValue)
  const store = useStore((state) => state.value)
  
  useEffect(() => {
    // Side effects
  }, [dependencies])
  
  return (
    <div className="tailwind-classes">
      {/* JSX */}
    </div>
  )
}

export default ComponentName
```

**Props typing**:
```typescript
interface ComponentProps {
  prop1: string
  prop2?: number // Optional
  onAction: () => void
}

const Component = ({ prop1, prop2, onAction }: ComponentProps) => {
  // ...
}
```

### File Naming Conventions

- **Components**: PascalCase (e.g., `Messages.tsx`, `ChatMessages.tsx`)
- **Pages**: lowercase with hyphens for routes (e.g., `reset-password/`)
- **Utilities**: camelCase (e.g., `axios.ts`)
- **Types**: camelCase files, PascalCase interfaces (e.g., `message.ts` exports `Message`)
- **Models**: camelCase with `.model.ts` suffix (e.g., `user.model.ts`)
- **Controllers**: camelCase with `.controller.ts` suffix (e.g., `post.controller.ts`)

## Development Workflow

### Installation

```bash
# Frontend
cd frontend
npm install

# Backend
cd backend
npm install
```

### Running the App

**Backend** (from `backend/` directory):
```bash
npm run build  # Compile TypeScript (watch mode)
npm run dev    # Run with nodemon (in separate terminal)
```

**Frontend** (from `frontend/` directory):
```bash
npm run dev    # Start Next.js dev server with Turbopack
```

**Access**:
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000

### Environment Variables

**Frontend** (`.env.local`):
```env
NEXT_PUBLIC_API_URL=http://localhost:5000
NEXT_PUBLIC_FRONTEND_URL=http://localhost:3000
BETTER_AUTH_SECRET=your_secret_key
BETTER_AUTH_URL=http://localhost:3000
```

**Backend** (`.env`):
```env
PORT=5000
FRONTEND_URL=http://localhost:3000
BETTER_AUTH_URL=http://localhost:5000
BETTER_AUTH_SECRET=your_secret_key
MONGODB_URI=your_mongodb_connection_string
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
# Optional OAuth
GITHUB_CLIENT_ID=your_github_client_id
GITHUB_CLIENT_SECRET=your_github_client_secret
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_APP_PASSWORD=your_google_app_password
```

### Code Quality

**Linting** (frontend):
```bash
npm run lint    # Run Biome linter
npm run format  # Format with Biome
```

**Type checking**:
```bash
npx tsc --noEmit  # Check TypeScript errors
```

**Build**:
```bash
npm run build  # Production build
```

## Accessibility Standards

This project aims for **WCAG 2.1 AA compliance**. When working on UI:

### Required Practices

1. **Semantic HTML**
   - Use `<button>` for actions, `<a>` for navigation
   - Use heading hierarchy (`<h1>`, `<h2>`, etc.)
   - Use `<nav>`, `<main>`, `<article>`, `<section>` appropriately

2. **Keyboard Navigation**
   - All interactive elements must be keyboard accessible
   - Visible focus indicators (`:focus-visible`)
   - Logical tab order
   - No keyboard traps

3. **ARIA Labels**
   - Add `aria-label` to icon-only buttons
   - Use `aria-labelledby` and `aria-describedby` for complex widgets
   - Add `role` when semantic HTML isn't sufficient
   - Example: `<button aria-label="Send message"><SendIcon /></button>`

4. **Color & Contrast**
   - Text contrast ratio ≥ 4.5:1 (normal text)
   - Text contrast ratio ≥ 3:1 (large text, 18pt+)
   - UI component contrast ≥ 3:1
   - Don't rely on color alone to convey information
   - Provide patterns, icons, or text labels alongside color

5. **Images**
   - All `<Image>` components need meaningful `alt` text
   - Decorative images: `alt=""`
   - Profile pictures: `alt="[Username]'s profile picture"`

6. **Forms**
   - Associate `<label>` with inputs (explicit `htmlFor` or wrapping)
   - Provide error messages with `aria-describedby`
   - Mark required fields with `aria-required` or `required`

7. **Screen Reader Announcements**
   - Use `aria-live` regions for dynamic content updates
   - Announce loading states
   - Announce success/error messages

### Common Patterns in This Codebase

**Icon-only buttons**:
```typescript
<button aria-label="Send message" onClick={sendMessage}>
  <SendIcon />
</button>
```

**Status indicators**:
```typescript
// Online status with non-color indicator
<span 
  className="w-3 h-3 bg-green-600 rounded-full"
  aria-label="Online"
  role="img"
>
  <span className="w-1 h-1 bg-white rounded-full"></span>
</span>
```

**Form inputs**:
```typescript
<label htmlFor="message-input" className="sr-only">
  Message
</label>
<Input
  id="message-input"
  placeholder="Type your message..."
  value={newMessage}
  onChange={(e) => setNewMessage(e.target.value)}
/>
```

**Loading states**:
```typescript
{isLoading && <div aria-live="polite">Loading messages...</div>}
```

## Testing & Quality Checks

### Before Committing

1. **Type check**: `npx tsc --noEmit` (in frontend and backend)
2. **Lint**: `npm run lint` (in frontend)
3. **Build**: `npm run build` (in frontend)
4. **Manual test**: Run the app and test your changes
5. **Accessibility check**: Test keyboard navigation and screen reader announcements

### No Automated Tests Yet

This project doesn't currently have Jest/Vitest tests. Manual testing is required.

## Common Tasks

### Adding a New Page

1. Create folder in `frontend/src/app/[route-name]/`
2. Add `page.tsx` with default export
3. Add to navigation if needed
4. Update backend routes if data fetching required

### Adding a New Component

1. Create file in `frontend/src/components/` (or `ui/` for reusable)
2. Use TypeScript with proper prop types
3. Follow existing patterns (functional component, hooks)
4. Export as default

### Adding a New API Endpoint

1. Create/update controller in `backend/src/controllers/`
2. Add route in `backend/src/routes/`
3. Mount route in `backend/src/server.ts`
4. Update frontend to call new endpoint

### Adding Real-time Features

1. Add event handler in `backend/src/socket/socket.ts`
2. Emit events to specific users via socket rooms
3. Listen for events in frontend component
4. Update UI and refetch queries as needed

### Modifying Database Schema

1. Update Mongoose model in `backend/src/models/`
2. Update TypeScript types in `frontend/src/types/`
3. Update controllers that use the model
4. Consider migration if changing existing fields

## Important Notes

### Authentication Flow

- Better Auth handles sessions with cookies
- Frontend checks auth state via Better Auth client
- Backend middleware validates sessions
- Logout clears cookies and redirects to login

### Image Uploads

- Handled by Cloudinary
- Sharp processes images before upload
- Multer handles multipart form data
- Images stored as URLs in MongoDB

### Real-time Architecture

- Socket.IO connects on app load
- User joins room with their user ID
- Server emits to specific rooms for targeted messages
- Frontend listens and updates UI reactively

### Performance Considerations

- TanStack Query caches API responses
- Infinite scroll for feed (not yet implemented everywhere)
- Images lazy-loaded with Next.js Image component
- Turbopack for fast dev builds

## Debugging Tips

### Frontend Issues

- Check browser console for errors
- Inspect Network tab for failed API calls
- Check React DevTools for component state
- Verify Zustand store values in DevTools

### Backend Issues

- Check terminal for Express errors
- Verify MongoDB connection
- Check Socket.IO connection logs
- Test API endpoints with curl/Postman

### Real-time Issues

- Verify socket connection in browser DevTools (Network → WS)
- Check socket event names match frontend/backend
- Ensure user is in correct socket room
- Check for event listener cleanup in useEffect

## Resources

- [Next.js Docs](https://nextjs.org/docs)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [TanStack Query Docs](https://tanstack.com/query/latest)
- [Socket.IO Docs](https://socket.io/docs/v4/)
- [Better Auth Docs](https://www.better-auth.com/docs)
- [WCAG 2.1 Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- [Radix UI Docs](https://www.radix-ui.com/primitives/docs/overview/introduction)

## Getting Help

- Check existing components for patterns
- Read the Knowledge Base (if available)
- Review recent commits for context
- Test changes locally before committing

---

**Last Updated**: 2025-01-XX  
**Maintained By**: Project contributors
