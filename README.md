# 🚀 React Todo List App

A simple, interactive, and responsive **Todo List Application** built using React.js and Vite.

This project allows users to manage daily tasks efficiently with features like adding tasks, marking them as completed, deleting tasks, filtering tasks, and saving data using Browser Local Storage.

Developed as part of my React.js learning journey to strengthen my understanding of React Hooks, state management, event handling, and CRUD operations.

## ✨ Features

- ➕ Add new tasks.
- ✅ Mark tasks as completed.
- 🗑️ Delete individual tasks.
- 📋 View all tasks.
- 🔄 Filter tasks by All, Active, and Completed.
- 📊 Display total, pending, and completed task counts.
- 💾 Save tasks automatically using Local Storage.
- 🧹 Clear all completed tasks.
- ⌨️ Add tasks by pressing the Enter key.
- 📱 Clean and user-friendly interface.

## 🛠️ Technologies Used

- **React.js** – Building interactive user interfaces.
- **JavaScript (ES6+)** – Application logic and functionality.
- **HTML5** – Structuring the application.
- **CSS3** – Styling the user interface.
- **Vite** – Fast development environment.
- **Browser Local Storage** – Persistent task storage.
- **Git & GitHub** – Version control.

## 📚 React Concepts Practiced

| Concept | Implementation |
|---|---|
| `useState()` | Managing tasks, input values, and filters. |
| `useEffect()` | Synchronizing tasks with Local Storage. |
| Event Handling | Handling clicks, checkbox changes, and keyboard events. |
| Conditional Rendering | Displaying tasks based on their status. |
| `map()` | Rendering task lists dynamically. |
| `filter()` | Filtering and deleting tasks. |
| Spread Operator | Updating task objects and arrays. |
| Local Storage | Saving tasks in the browser. |
| CRUD Operations | Creating, reading, updating, and deleting tasks. |

## 📂 Project Structure

```text
React-Todo-List-App/
│
├── public/
│
├── src/
│   ├── assets/
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
│
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
└── README.md
```

## ⚙️ Installation & Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/ronyadhikary250905-cloud/React-Todo-List-App.git
```

### 2. Navigate to the Project Directory

```bash
cd React-Todo-List-App
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start the Development Server

```bash
npm run dev
```

### 5. Open in Browser

Visit the local URL provided by Vite, usually:

```text
http://localhost:5173/
```

## 💾 How Local Storage Works

This application uses Browser Local Storage to preserve tasks even after refreshing the page.

**Saving tasks:**

```javascript
useEffect(() => {
    localStorage.setItem("tasks", JSON.stringify(tasks));
}, [tasks]);
```

**Loading saved tasks:**

```javascript
const [tasks, setTasks] = useState(() => {
    const savedTasks = localStorage.getItem("tasks");
    return savedTasks ? JSON.parse(savedTasks) : [];
});
```

Whenever the task list changes, the updated data is saved automatically.

## 🎯 Learning Outcomes

Through this project, I practiced:

- Understanding React Hooks and state management.
- Working with arrays and objects in React.
- Implementing CRUD functionality.
- Managing user interactions and events.
- Using conditional rendering.
- Persisting application data with Local Storage.
- Building interactive and dynamic user interfaces.

## 🔮 Future Improvements

- Add task editing functionality.
- Add task deadlines and priority levels.
- Implement search functionality.
- Add dark mode.
- Integrate a backend database for cloud-based task storage.

## 👨‍💻 About Me

I'm continuously learning and exploring **Full-Stack Development and Artificial Intelligence & Machine Learning**.

I believe in learning by building projects and improving my development skills through practical implementation.

**GitHub:** [Rony Adhikary](https://github.com/ronyadhikary250905-cloud)

---

⭐ If you find this project useful, feel free to explore the repository!

**Learning | Building | Improving | Growing 🚀**
