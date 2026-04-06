# Todo App with API Backend

## Project Overview
- **Project name**: Todo API App
- **Type**: Full-stack web application (Node.js backend + vanilla JS frontend)
- **Core functionality**: CRUD operations for todo items via REST API
- **Target users**: Developers learning REST APIs

## Architecture

### Backend (Express.js)
- Port: 3000
- In-memory storage (array)
- RESTful API endpoints

### Frontend
- Vanilla HTML/CSS/JS
- Fetches from API

## API Specification

### Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/todos | Get all todos |
| POST | /api/todos | Create todo |
| PUT | /api/todos/:id | Update todo |
| DELETE | /api/todos/:id | Delete todo |

### Todo Schema
```json
{
  "id": "string",
  "title": "string",
  "completed": "boolean",
  "createdAt": "string"
}
```

## UI/UX Specification

### Layout
- Single page, centered content
- Max-width: 600px
- Header with title
- Input form for new todos
- Todo list with items

### Visual Design
- **Background**: #0f0f0f (near black)
- **Card background**: #1a1a1a
- **Primary accent**: #ff6b35 (orange)
- **Text primary**: #f5f5f5
- **Text secondary**: #888888
- **Border radius**: 8px
- **Font**: "JetBrains Mono", monospace

### Components
- **Header**: App title, subtle glow
- **Input form**: Text input + add button, inline
- **Todo item**: Checkbox, title text, delete button, hover effects
- **Empty state**: Message when no todos

### Animations
- Fade-in for new todos
- Strikethrough on complete
- Hover scale on buttons

## Functionality
1. Add todo via input field
2. Toggle todo completion status
3. Delete todo
4. Persist during server runtime

## Acceptance Criteria
- [x] API returns JSON
- [x] Frontend loads without errors
- [x] Can create, read, update, delete todos
- [x] Visual design matches spec
- [x] Works in modern browsers
