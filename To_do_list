<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Glass To-Do</title>
    <style>
        /* --- CSS: The Glassmorphic UI --- */
        :root {
            --glass-bg: rgba(255, 255, 255, 0.15);
            --glass-border: rgba(255, 255, 255, 0.2);
            --accent: #00f2fe;
            --text-main: #ffffff;
        }

        body {
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .todo-card {
            background: var(--glass-bg);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid var(--glass-border);
            border-radius: 24px;
            width: 90%;
            max-width: 450px;
            padding: 2.5rem;
            box-shadow: 0 8px 32px 0 rgba(31, 38, 135, 0.2);
            color: var(--text-main);
        }

        h2 {
            font-weight: 300;
            font-size: 2rem;
            margin-bottom: 1.5rem;
            text-align: center;
            letter-spacing: 1px;
        }

        .input-box {
            display: flex;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 12px;
            padding: 5px;
            border: 1px solid var(--glass-border);
            margin-bottom: 25px;
        }

        input {
            background: transparent;
            border: none;
            outline: none;
            padding: 12px 15px;
            color: white;
            flex: 1;
            font-size: 1rem;
        }

        input::placeholder { color: rgba(255, 255, 255, 0.7); }

        button#add-btn {
            background: white;
            color: #4facfe;
            border: none;
            padding: 0 20px;
            border-radius: 10px;
            font-weight: bold;
            cursor: pointer;
            transition: transform 0.2s, background 0.2s;
        }

        button#add-btn:hover {
            transform: scale(1.05);
            background: #f0f0f0;
        }

        ul {
            list-style: none;
            padding: 0;
            max-height: 350px;
            overflow-y: auto;
        }

        /* Custom Scrollbar for the list */
        ul::-webkit-scrollbar { width: 5px; }
        ul::-webkit-scrollbar-thumb { background: var(--glass-border); border-radius: 10px; }

        li {
            background: rgba(255, 255, 255, 0.1);
            margin-bottom: 10px;
            padding: 15px;
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            animation: fadeIn 0.3s ease;
            transition: background 0.3s;
        }

        li:hover { background: rgba(255, 255, 255, 0.2); }

        .task-content {
            display: flex;
            align-items: center;
            gap: 12px;
            cursor: pointer;
            flex: 1;
        }

        /* Styled Checkbox Replacement */
        .check-circle {
            width: 20px;
            height: 20px;
            border: 2px solid white;
            border-radius: 50%;
            display: inline-block;
            position: relative;
        }

        .completed .check-circle {
            background: #fff;
        }

        .completed .task-text {
            text-decoration: line-through;
            opacity: 0.6;
        }

        .delete-icon {
            color: rgba(255, 255, 255, 0.5);
            cursor: pointer;
            font-size: 1.2rem;
            transition: color 0.2s;
        }

        .delete-icon:hover { color: #ff4b2b; }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>

    <div class="todo-card">
        <h2>Focus List</h2>
        <div class="input-box">
            <input type="text" id="todo-input" placeholder="What needs doing?">
            <button id="add-btn">Add</button>
        </div>
        <ul id="todo-list"></ul>
    </div>

    <script>
        /* --- JavaScript: The "Brain" --- */
        const input = document.getElementById('todo-input');
        const addBtn = document.getElementById('add-btn');
        const list = document.getElementById('todo-list');

        // Load data
        document.addEventListener('DOMContentLoaded', () => {
            const savedTasks = JSON.parse(localStorage.getItem('glass-tasks')) || [];
            savedTasks.forEach(task => renderTask(task.text, task.completed));
        });

        const saveToLocal = () => {
            const tasks = [];
            document.querySelectorAll('li').forEach(li => {
                tasks.push({
                    text: li.querySelector('.task-text').innerText,
                    completed: li.classList.contains('completed')
                });
            });
            localStorage.setItem('glass-tasks', JSON.stringify(tasks));
        };

        const renderTask = (text, isCompleted = false) => {
            const li = document.createElement('li');
            if (isCompleted) li.classList.add('completed');

            li.innerHTML = `
                <div class="task-content">
                    <span class="check-circle"></span>
                    <span class="task-text">${text}</span>
                </div>
                <span class="delete-icon">&times;</span>
            `;

            // Toggle Complete
            li.querySelector('.task-content').addEventListener('click', () => {
                li.classList.toggle('completed');
                saveToLocal();
            });

            // Delete
            li.querySelector('.delete-icon').addEventListener('click', () => {
                li.style.transform = "translateX(20px)";
                li.style.opacity = "0";
                setTimeout(() => {
                    li.remove();
                    saveToLocal();
                }, 200);
            });

            list.appendChild(li);
        };

        const handleAddTask = () => {
            const val = input.value.trim();
            if (val) {
                renderTask(val);
                saveToLocal();
                input.value = '';
            }
        };

        addBtn.addEventListener('click', handleAddTask);
        input.addEventListener('keypress', (e) => e.key === 'Enter' && handleAddTask());
    </script>
</body>
</html>
