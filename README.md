FriendFoodTab – Bill Splitting & Expense Tracker

A React application that allows users to manage shared expenses with friends, track balances, and split bills dynamically through a clean, state-driven interface.
This project focuses on lifting state, managing shared data between components, and modeling real-world financial interactions in React.

✨ Features:
* Add and manage a list of friends
* Split bills between you and a selected friend
* Track who owes whom and how much
* Real-time balance updates based on user input
* Conditional UI flows (select friend → split bill → update state)
* Responsive and simple user interface

🧰 Tech Stack:
* Frontend: React
* State Management: useState (lifted state pattern)
* Styling: CSS
* Tooling: Vite / Create React App

🧩 Architecture & Key Concepts
* Lifting State Up (Core Concept):
Centralized shared state at a higher-level component to synchronize data across the app.
* Derived State Logic:
Calculates balances dynamically based on bill inputs and user selections.
* Component Communication:
Props are used to pass data and handlers between components (FriendList, FormSplitBill, etc.).
* Conditional Rendering:
UI changes based on selected friend and app state.
* Event-Driven Updates:
User actions (adding friends, splitting bills) trigger predictable state updates.
