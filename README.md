# React Essentials: Component-Based UI & State Management

This project is a comprehensive deep dive into the core building blocks of React. It focuses on creating a modular, interactive user interface using modern React patterns, such as functional components and hooks.

## 🎯 Project Objective

The goal was to move beyond static HTML and build a dynamic application where the UI responds to user interactions through state changes and efficient data rendering.

## 🏗️ Architecture & Clean Code Concepts

I applied key architectural principles to ensure the scalability and readability of the application:

- **Component-Based Architecture:** The UI is broken down into small, reusable pieces (`Header`, `CoreConcept`, `TabButton`), making the code easier to maintain and test.
- **Separation of Concerns (SoC):** Application data and content are decoupled from the UI logic and stored in a centralized `data.js` file.
- **Declarative UI:** Instead of manually manipulating the DOM, I defined how the UI should look based on the current state, letting React handle the updates.
- **Single Responsibility Principle (SRP):** Each component has a clear, single role—from rendering a simple list item to managing the main application layout.

## 🧠 Technical Reference (Study Guide)

### 1. Components & Props

Components are the foundation of React. I used **Props** to pass data from the parent `App` component down to child components, allowing them to be dynamic and reusable.

- **Destructuring:** Used to extract data directly in the component argument list for cleaner code.

### 2. State Management (`useState`)

The "Examples" section demonstrates React's reactivity. By using the `useState` hook, the application "remembers" which topic is selected and re-renders the specific part of the UI to show the corresponding content.

### 3. Dynamic List Rendering

Instead of hardcoding items, I used the `map()` method to transform an array of data objects into an array of JSX elements, which is the standard way to handle collections in React.

### 4. Conditional Content

I implemented logic to display a fallback message ("Please select a topic") when no state is selected, ensuring a smooth user experience.

## 🛠️ How to Run

1.  **Install dependencies:**
    ```bash
    npm install
    ```
2.  **Run the development server:**
    ```bash
    npm run dev
    ```
3.  **Access:**
    Open the local URL provided in your terminal (usually `http://localhost:5173`).

## 📂 Project Structure

- `App.jsx`: Main logic, state management, and layout.
- `components/`: Modular UI pieces like `Header`, `TabButton`, and `CoreConcept`.
- `data.js`: Centralized data store for concepts and examples.
