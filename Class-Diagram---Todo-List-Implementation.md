## Todo List Implementation

```mermaid
classDiagram
    class TodoItem {
        +int id
        +string title
        +bool completed
        +toggleComplete()
    }

    class TodoList {
        +int id
        +string name
        +add(item: TodoItem)
        +remove(id: int)
    }

    TodoList *-- "1..*" TodoItem
```

### Diagram Code

```ts
classDiagram
    class TodoItem {
        +int id
        +string title
        +bool completed
        +toggleComplete()
    }

    class TodoList {
        +int id
        +string name
        +add(item: TodoItem)
        +remove(id: int)
    }

    TodoList *-- "1..*" TodoItem
```

### AI-generated Code after reading the Diagram

```tsx
// TodoItem

import React, { useState } from "react";
import { TodoList as TodoListModel, TodoItem as TodoItemModel } from "./models";

// Props for the TodoItem component
interface TodoItemProps {
  item: TodoItemModel;
  onToggle: (id: number) => void;
  onRemove: (id: number) => void;
}

/**
 * Renders a single to-do item with toggle and remove actions.
 */
export const TodoItem: React.FC<TodoItemProps> = ({
  item,
  onToggle,
  onRemove,
}) => {
  return (
    <li
      style={{
        display: "flex",
        justifyContent: "space-between",
        alignItems: "center",
        padding: "0.5rem 0",
        textDecoration: item.completed ? "line-through" : "none",
        cursor: "pointer",
      }}
    >
      <span onClick={() => onToggle(item.id)}>{item.title}</span>
      <button onClick={() => onRemove(item.id)}>Remove</button>
    </li>
  );
};
```

```tsx
// TodoList
/**
 * Renders and manages a list of to-do items using the TodoListModel.
 */
export const TodoList: React.FC = () => {
  // Initialize the model and React state
  const [list] = useState(() => new TodoListModel(1, "My To-Dos"));
  const [items, setItems] = useState<TodoItemModel[]>(list.getItems());
  const [newTitle, setNewTitle] = useState("");

  const handleAdd = () => {
    const id = Date.now();
    const item = new TodoItemModel(id, newTitle);
    list.add(item);
    setItems(list.getItems());
    setNewTitle("");
  };

  const handleToggle = (id: number) => {
    const item = list.getItems().find((i) => i.id === id);
    if (item) {
      item.toggleComplete();
      setItems(list.getItems());
    }
  };

  const handleRemove = (id: number) => {
    list.remove(id);
    setItems(list.getItems());
  };

  return (
    <div
      style={{ maxWidth: 400, margin: "2rem auto", fontFamily: "sans-serif" }}
    >
      <h2>{list.name}</h2>
      <div style={{ display: "flex", gap: "0.5rem", marginBottom: "1rem" }}>
        <input
          value={newTitle}
          onChange={(e) => setNewTitle(e.target.value)}
          placeholder="Enter new to-do"
          style={{ flex: 1, padding: "0.5rem" }}
        />
        <button onClick={handleAdd} disabled={!newTitle.trim()}>
          Add
        </button>
      </div>
      <ul style={{ listStyle: "none", padding: 0 }}>
        {items.map((item) => (
          <TodoItem
            key={item.id}
            item={item}
            onToggle={handleToggle}
            onRemove={handleRemove}
          />
        ))}
      </ul>
    </div>
  );
};
```
