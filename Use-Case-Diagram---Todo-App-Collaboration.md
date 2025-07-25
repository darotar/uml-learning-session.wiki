## Team‑Collaboration Use‑Case Diagram

```mermaid
graph TD
  %% Actors
  User[Regular User]
  Manager[Project Manager]
  System[Notification Service]

  %% Use‑Case Groups
  subgraph Task Management
    CT(["Create Task"])
    AS(["Assign Task"])
    SD(["Set/Update Due Date"])
    PR(["Set/Update Priority"])
    CO(["Add Comment"])
    CP(["Complete Task"])
    RE(["Reopen Task"])
  end

  subgraph Notifications
    SN(["Send Due Reminder"])
    SU(["Send Daily Summary"])
  end

  subgraph Reporting
    GR(["Generate Task Report"])
  end

  %% Relationships
  User     --> CT
  User     --> CO
  User     --> CP
  User     --> RE

  Manager  --> AS
  Manager  --> SD
  Manager  --> PR
  Manager  --> GR

  System   --> SN
  System   --> SU
```

### Diagram Code

```ts
graph TD
  %% Actors
  User[Regular User]
  Manager[Project Manager]
  System[Notification Service]

  %% Use‑Case Groups
  subgraph Task Management
    CT(["Create Task"])
    AS(["Assign Task"])
    SD(["Set/Update Due Date"])
    PR(["Set/Update Priority"])
    CO(["Add Comment"])
    CP(["Complete Task"])
    RE(["Reopen Task"])
  end

  subgraph Notifications
    SN(["Send Due Reminder"])
    SU(["Send Daily Summary"])
  end

  subgraph Reporting
    GR(["Generate Task Report"])
  end

  %% Relationships
  User     --> CT
  User     --> CO
  User     --> CP
  User     --> RE

  Manager  --> AS
  Manager  --> SD
  Manager  --> PR
  Manager  --> GR

  System   --> SN
  System   --> SU
```

### Diagram Breakdown & Analytic Event Mapping

- **Actors**

  - **Regular User**: creates, comments on, completes, and reopens tasks.
  - **Project Manager**: all user capabilities, plus assigning tasks, setting due dates/priorities, and generating reports.
  - **Notification Service** (the system itself): automatically sends reminders and summaries.

- **Task Management Use Cases**

  - **Create Task** → `task_create`
  - **Assign Task** → `task_assign`
  - **Set/Update Due Date** → `task_set_due_date`
  - **Set/Update Priority** → `task_set_priority`
  - **Add Comment** → `task_comment`
  - **Complete Task** → `task_complete`
  - **Reopen Task** → `task_reopen`

- **Notifications**

  - **Send Due Reminder** → `notification_due_reminder`
  - **Send Daily Summary** → `notification_daily_summary`

- **Reporting**
  - **Generate Task Report** → `report_generate`

---

```ts
// analyticsService
/*
 * Provides a simple, typed wrapper around your analytics backend.
 * Each function corresponds to a use-case event defined in the team-collaboration diagram.
 * Replace the `sendToBackend` stub with your real analytics integration.
 */

// 1. Define all possible analytics event types
export type AnalyticsEventType =
  | "task_create"
  | "task_assign"
  | "task_set_due_date"
  | "task_set_priority"
  | "task_comment"
  | "task_complete"
  | "task_reopen"
  | "notification_due_reminder"
  | "notification_daily_summary"
  | "report_generate";

// 2. Optional: define payload interfaces for events that carry data
interface TaskPayload {
  taskId: string;
  projectId?: string;
}

interface DueDatePayload extends TaskPayload {
  dueDate: string; // ISO timestamp
}

interface PriorityPayload extends TaskPayload {
  priority: "low" | "medium" | "high";
}

interface CommentPayload extends TaskPayload {
  commentId: string;
  contentLength: number;
}

interface ReopenPayload extends TaskPayload {
  reopenedBy: string; // userId
}

interface ReportPayload {
  reportType: string;
  generatedBy: string; // userId
}

// Union of all payload shapes
type AnalyticsPayload =
  | TaskPayload
  | DueDatePayload
  | PriorityPayload
  | CommentPayload
  | ReopenPayload
  | ReportPayload
  | Record<string, any>;

// 3. Stub: replace this with your actual analytics call (e.g., Segment, GA, custom endpoint)
async function sendToBackend(
  event: AnalyticsEventType,
  payload: AnalyticsPayload = {}
): Promise<void> {
  try {
    // Example: send to your analytics HTTP endpoint
    await fetch("/analytics/track", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ event, payload }),
    });
  } catch (err) {
    console.error(`Analytics tracking failed for ${event}`, err);
  }
}

// 4. Export convenience functions for each event
export const analyticsService = {
  taskCreate: (payload: TaskPayload) => sendToBackend("task_create", payload),
  taskAssign: (payload: TaskPayload) => sendToBackend("task_assign", payload),
  taskSetDueDate: (payload: DueDatePayload) =>
    sendToBackend("task_set_due_date", payload),
  taskSetPriority: (payload: PriorityPayload) =>
    sendToBackend("task_set_priority", payload),
  taskComment: (payload: CommentPayload) =>
    sendToBackend("task_comment", payload),
  taskComplete: (payload: TaskPayload) =>
    sendToBackend("task_complete", payload),
  taskReopen: (payload: ReopenPayload) => sendToBackend("task_reopen", payload),
  notificationDueReminder: (payload: TaskPayload) =>
    sendToBackend("notification_due_reminder", payload),
  notificationDailySummary: (payload: Record<string, any>) =>
    sendToBackend("notification_daily_summary", payload),
  reportGenerate: (payload: ReportPayload) =>
    sendToBackend("report_generate", payload),
};

// 5. Example usage:
// import { analyticsService } from './analyticsService';
// analyticsService.taskCreate({ taskId: '123', projectId: 'proj-1' });
```
