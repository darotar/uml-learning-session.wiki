## To‑Do Item Lifecycle

```mermaid
stateDiagram-v2
    [*] --> New

    New --> InProgress : start
    InProgress --> Blocked    : block
    Blocked    --> InProgress : unblock
    InProgress --> Completed  : complete
    Completed  --> Archived   : archive

    Archived --> [*]
```

### Diagram Code

```ts
stateDiagram-v2
    [*] --> New

    New --> InProgress : start
    InProgress --> Blocked    : block
    Blocked    --> InProgress : unblock
    InProgress --> Completed  : complete
    Completed  --> Archived   : archive

    Archived --> [*]
```

### Diagram Breakdown

- **\[\*\] → New**  
  The “start” pseudo‑state shows that every to‑do item begins its life in the **New** state upon creation.

- **New → InProgress (`start`)**  
  When you pick up a task and begin work, you fire the **start** event, moving the item into **InProgress**.

- **InProgress → Blocked (`block`)**  
  If you hit an obstacle—waiting on a dependency, missing information, etc.—you trigger **block**, sending the item to **Blocked**.

- **Blocked → InProgress (`unblock`)**  
  Once the blocker is resolved (an answer arrives, a dependency completes), you fire **unblock**, returning the item to **InProgress**.

- **InProgress → Completed (`complete`)**  
  When all work is done, you trigger **complete**. The item moves into **Completed**, indicating it’s ready for closure.

- **Completed → Archived (`archive`)**  
  To keep your board clean, you can **archive** finished items. This moves them into **Archived**—a final “resting” state.

- **Archived → \[\*\]**  
  The “end” pseudo‑state shows that archiving effectively ends the lifecycle.

---

```ts
// todoMachine.ts
import { createMachine, state, transition } from "robot3";

export type TodoEvent = "start" | "block" | "unblock" | "complete" | "archive";

export const todoMachine = createMachine({
  new: state(transition("start", "inProgress")),
  inProgress: state(
    transition("block", "blocked"),
    transition("complete", "completed")
  ),
  blocked: state(transition("unblock", "inProgress")),
  completed: state(transition("archive", "archived")),
  archived: state(), // final state, no outgoing transitions
});
```

```tsx
// TodoItem.tsx
import React from "react";
import { useMachine } from "react-robot";
import { todoMachine, TodoEvent } from "./todoMachine";

const transitions: Record<string, TodoEvent[]> = {
  new: ["start"],
  inProgress: ["block", "complete"],
  blocked: ["unblock"],
  completed: ["archive"],
  archived: [], // no further actions
};

export const TodoItem: React.FC = () => {
  const [current, send] = useMachine(todoMachine);
  const stateName = current.name; // 'new' | 'inProgress' | ...

  const available = transitions[stateName] || [];

  return (
    <div style={{ padding: "1rem", border: "1px solid #ddd", borderRadius: 4 }}>
      <h3>
        To‑Do State: <code>{stateName}</code>
      </h3>
      <div style={{ display: "flex", gap: "0.5rem", flexWrap: "wrap" }}>
        {available.map((evt) => (
          <button key={evt} onClick={() => send(evt)}>
            {evt}
          </button>
        ))}
        {available.length === 0 && <em>No further actions</em>}
      </div>
    </div>
  );
};
```
