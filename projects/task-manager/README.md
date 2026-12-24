# ✅ My Tasks – React Task Manager

**Because remembering everything in your head is not a reliable task management system. 🧠**

A simple task manager built with React to help you keep track of things you should probably have done yesterday.

Add tasks, edit them, mark them as done, delete them, and filter them by status. Your tasks are automatically saved in your browser, so refreshing the page won't magically erase your responsibilities.

## 🌐 Live Demo

🔗 **[Open My Tasks on Netlify](https://my-task-react-project-task-manager.netlify.app/)**

> **A little heads-up:** When you first open the link, you might see a `404 page was not found` message. This is because the app currently has no page at the root address (`/`). Just click any navigation button (**All**, **Done**, or **Not Done**) to reach the correct page. The same applies if you refresh a route like `/done`.

## ✨ Features

- **Add Tasks:** Create a task with a title and details. Time to pretend you're getting organized!
- **Edit Tasks:** Change task information using a popup (modal) form.
- **Complete Tasks:** Mark tasks as done or not done. Small victories count!
- **Delete Tasks:** Remove tasks that are no longer needed. Goodbye, responsibilities.
- **Filter Tasks:** Switch between three pages:
  - **All:** The complete list of things you need to do.
  - **Done:** Look at everything you've actually accomplished.
  - **Not Done:** A reminder that there's still work to do.
- **Automatic Saving:** Tasks are saved in `localStorage`, so they survive page refreshes.

## 🛠️ Tech Stack

| Technology | Used for |
|---|---|
| React | Building the UI from reusable components |
| Vite | Project setup and development server |
| React Router (`react-router-dom`) | Navigation between All / Done / Not Done pages |
| Context API (`createContext`, `useContext`) | Sharing tasks between components without prop drilling |
| React Hooks (`useState`) | Managing tasks, form inputs, active tabs, and editing state |
| localStorage | Saving tasks in the browser |
| Material UI Icons (`@mui/icons-material`) | Check, Edit, and Delete icons |
| CSS (Flexbox) | Styling and layout |

## 📂 Project Structure

```text
src/
├── main.jsx        # Entry point, wraps the app in BrowserRouter
├── App.jsx         # Global state, context provider, and routes
├── Container.jsx   # Main layout box
├── Header.jsx      # App title
├── NavList.jsx     # Navigation tabs (All / Done / Not Done)
├── All.jsx         # Page showing all tasks
├── Done.jsx        # Page showing completed tasks
├── NotDone.jsx     # Page showing unfinished tasks
├── Task.jsx        # Single task card (check, edit, delete)
├── AddTask.jsx     # Form for adding a new task
└── EditTask.jsx    # Modal form for editing a task
```

Each component has its own CSS file.

## ⚙️ How It Works

- **State Management:** `App.jsx` holds the tasks list, the next task ID, and the task currently being edited. These values are shared using a Context Provider.
- **Routing:** Each filter page (`All`, `Done`, `NotDone`) accesses the same tasks list and displays only the tasks matching its filter.
- **Persistence:** Whenever a task is added, edited, completed, or deleted, the updated list is saved to `localStorage` and loaded again when the app starts.
- **Reusable Components:** The `Task` component is shared across all three pages, keeping the card design and its actions in one place. Write it once, use it everywhere!

## 🚀 Getting Started

Want to run it locally? Here's how:

```bash
# Clone the repository
git clone <your-repo-url>

# Enter the project folder
cd <your-project-folder>

# Install dependencies
npm install

# Start the development server
npm run dev
```

Then open the local address shown in your terminal (usually `http://localhost:5173/home`).

## 🔮 Future Improvements

Things I'd like to add when I stop procrastinating and start managing my tasks properly:

- Generate unique task IDs based on the highest existing ID.
- Redirect `/` to `/home` so the 404 message disappears on first load.
- Add a Netlify redirects rule so refreshing routes like `/done` or `/not-done` works.
- Prevent users from adding empty tasks (even though we all have empty days sometimes).
- Add due dates and priorities.
- Add search and sorting.
- Make the layout responsive for mobile screens.
- Add a confirmation before deleting a task. No accidental productivity losses!

---

**Built with React, CSS, and the unrealistic ambition of completing every task on the list.** 🚀

*If you find a bug, it's probably just another task waiting to be done.* 🐛
