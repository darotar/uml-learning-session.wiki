## Todo List Creation Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant UIForm
    participant TodoService
    participant API
    participant Database

    User->>UIForm: fill in “title” & “details” and click Submit
    UIForm->>TodoService: createTodo({ title, details })
    TodoService->>API: POST /todos with payload
    API->>Database: INSERT new record into todos table
    Database-->>API: return inserted todo (with id, timestamps)
    API-->>TodoService: respond with created todo object
    TodoService-->>UIForm: return success & todo data
    UIForm-->>User: display confirmation & new item in list
```

### Diagram Code

```
sequenceDiagram
    participant User
    participant UIForm
    participant TodoService
    participant API
    participant Database

    User->>UIForm: fill in “title” & “details” and click Submit
    UIForm->>TodoService: createTodo({ title, details })
    TodoService->>API: POST /todos with payload
    API->>Database: INSERT new record into todos table
    Database-->>API: return inserted todo (with id, timestamps)
    API-->>TodoService: respond with created todo object
    TodoService-->>UIForm: return success & todo data
    UIForm-->>User: display confirmation & new item in list
```

### Diagram Breakdown

1. **User → UIForm (`fill in “title” & “details” and click Submit`)**  
   The user completes the form fields for a new to‑do and submits.

2. **UIForm → TodoService (`createTodo({ title, details })`)**  
   The front-end component calls a service layer helper (e.g. a custom hook or context) to initiate creation.

3. **TodoService → API (`POST /todos with payload`)**  
   Your service makes an HTTP POST to the backend endpoint, sending the to‑do data as JSON.

4. **API → Database (`INSERT new record into todos table`)**  
   The server-side controller or resolver persists the new to‑do in the database.

5. **Database → API (`return inserted todo (with id, timestamps)`)**  
   Once saved, the database returns the complete record (including generated ID and timestamps).

6. **API → TodoService (`respond with created todo object`)**  
   The backend responds to the POST request with the newly created to‑do object.

7. **TodoService → UIForm (`return success & todo data`)**  
   The front-end service receives the response and passes the to‑do data back to the UI.

8. **UIForm → User (`display confirmation & new item in list`)**  
   Finally, the UI shows a success message and updates the on‑screen list with the new item.

---

```ts
// types.ts

export interface Todo {
  id: number;
  title: string;
  details: string;
  createdAt: string;
  updatedAt: string;
}

export interface CreateTodoPayload {
  title: string;
  details: string;
}
```

```ts
// TodoService

import { Todo, CreateTodoPayload } from "./types";

const API_BASE = "/api"; // adjust as needed

/**
 * UIForm → TodoService: createTodo({ title, details })
 * TodoService → API: POST /todos with payload
 * API → TodoService: respond with created todo object
 */
export async function createTodo(payload: CreateTodoPayload): Promise<Todo> {
  const res = await fetch(`${API_BASE}/todos`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(payload),
  });

  if (!res.ok) {
    throw new Error(`Failed to create todo (${res.status})`);
  }

  const todo: Todo = await res.json();
  return todo;
}
```

```ts
// todoReducer.ts

import type { Todo } from "./types";

type State = {
  title: string;
  details: string;
  todos: Todo[];
  loading: boolean;
  error: string | null;
  success: boolean;
};

type Action =
  | { type: "FIELD_CHANGE"; field: "title" | "details"; value: string }
  | { type: "SUBMIT_START" }
  | { type: "SUBMIT_SUCCESS"; todo: Todo }
  | { type: "SUBMIT_ERROR"; error: string }
  | { type: "RESET_FEEDBACK" };

export const initialState: State = {
  title: "",
  details: "",
  todos: [],
  loading: false,
  error: null,
  success: false,
};

export function reducer(state: State, action: Action): State {
  switch (action.type) {
    case "FIELD_CHANGE":
      return {
        ...state,
        [action.field]: action.value,
        // clear feedback when user edits
        error: null,
        success: false,
      };
    case "SUBMIT_START":
      return { ...state, loading: true, error: null, success: false };
    case "SUBMIT_SUCCESS":
      return {
        ...state,
        loading: false,
        success: true,
        todos: [...state.todos, action.todo],
        title: "",
        details: "",
      };
    case "SUBMIT_ERROR":
      return { ...state, loading: false, error: action.error, success: false };
    case "RESET_FEEDBACK":
      return { ...state, error: null, success: false };
    default:
      return state;
  }
}
```

```tsx
// UIForm.tsx

import React, { useReducer } from "react";
import { reducer, initialState } from "./todoReducer";
import type { CreateTodoPayload } from "./types";
import { createTodo } from "./TodoService";

export const UIForm: React.FC = () => {
  const [state, dispatch] = useReducer(reducer, initialState);
  const { title, details, todos, loading, error, success } = state;

  const handleChange =
    (field: "title" | "details") =>
    (e: React.ChangeEvent<HTMLInputElement | HTMLTextAreaElement>) => {
      dispatch({ type: "FIELD_CHANGE", field, value: e.target.value });
    };

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    dispatch({ type: "SUBMIT_START" });

    const payload: CreateTodoPayload = { title, details };

    try {
      const newTodo = await createTodo(payload);
      dispatch({ type: "SUBMIT_SUCCESS", todo: newTodo });
    } catch (err: any) {
      dispatch({ type: "SUBMIT_ERROR", error: err.message || "Unknown error" });
    }
  };

  return (
    <div style={{ maxWidth: 400, margin: "0 auto" }}>
      <form onSubmit={handleSubmit}>
        <div>
          <label>
            Title
            <input
              value={title}
              onChange={handleChange("title")}
              required
              disabled={loading}
            />
          </label>
        </div>
        <div style={{ marginTop: 8 }}>
          <label>
            Details
            <textarea
              value={details}
              onChange={handleChange("details")}
              required
              disabled={loading}
            />
          </label>
        </div>
        <button
          type="submit"
          disabled={loading || !title.trim() || !details.trim()}
          style={{ marginTop: 12 }}
        >
          {loading ? "Submitting…" : "Submit"}
        </button>
      </form>

      {error && (
        <div style={{ color: "red", marginTop: 12 }}>Error: {error}</div>
      )}
      {success && !error && (
        <div style={{ color: "green", marginTop: 12 }}>
          To‑Do created successfully!
        </div>
      )}

      {todos.length > 0 && (
        <ul style={{ marginTop: 16 }}>
          {todos.map((t) => (
            <li key={t.id}>
              <strong>{t.title}</strong> – {t.details}{" "}
              <em>({new Date(t.createdAt).toLocaleString()})</em>
            </li>
          ))}
        </ul>
      )}
    </div>
  );
};
```
