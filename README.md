# TaskFlow

A clean, responsive task manager built with React and TypeScript. You can add tasks with due dates, track your progress, and filter by status. Tasks are saved in the browser, so they're still there next time.

**Live demo:** [task-flow-azure-alpha.vercel.app](https://task-flow-azure-alpha.vercel.app)

---

## Features

- **Add, complete and delete tasks**, each with a due date chosen from a calendar picker.
- **Progress tracking**: a progress bar shows how much of your list is done.
- **Filters**: All, Active and Completed, plus "clear completed".
- **Saved between visits**: tasks are stored in `localStorage`.
- **Responsive layouts**: a table view on desktop and a card list on mobile.
- **Reusable UI components**: Button, Card, Checkbox, Dropdown, Popover, Calendar, Progress and Table, built on Base UI and styled with Tailwind using variants (`class-variance-authority`).

## Tech stack

| Layer | Technology |
| --- | --- |
| Framework | React 19, TypeScript, Vite |
| Styling | Tailwind CSS v4, class-variance-authority, tailwind-merge |
| UI building blocks | Base UI, react-day-picker, lucide-react |
| Dates | date-fns |
| State | React Context |
| Hosting | Vercel |

## Project structure

```
src/context/TaskContext.tsx   # task state, filters, localStorage persistence
src/components/todo-form/     # add-task form with date picker
src/components/todo-list/     # desktop table and mobile list
src/components/ui/            # reusable component library
src/types/                    # shared TypeScript types
```

## Running it locally

```bash
git clone https://github.com/Isaacjosh23/task-flow.git
cd task-flow
npm install
npm run dev   # http://localhost:5173
```

---

Built by **Ebhamen Joshua Isaac** · [GitHub](https://github.com/Isaacjosh23) · [LinkedIn](https://www.linkedin.com/in/joshua-ebhamen-4904aa344)
