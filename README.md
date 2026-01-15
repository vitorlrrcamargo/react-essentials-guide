# React Essentials: Component-Based UI & State Management

This project is a comprehensive deep dive into the core building blocks of React. It focuses on creating a modular, interactive user interface using modern React patterns, such as functional components and hooks.

## 🎯 Project Objective

The goal was to move beyond static HTML and build a dynamic application where the UI responds to user interactions through state changes and efficient data rendering.

## 🏗️ Architecture & Clean Code Concepts

I applied key architectural principles to ensure the scalability and readability of the application:

- **Component-Based Architecture:** The UI is broken down into small, reusable pieces (`Header`, `CoreConcept`, `TabButton`), making the code easier to maintain and test.
- **Separation of Concerns (SoC):** Application data and content are decoupled from the UI logic and stored in a centralized `data.js` file.
- **Declarative UI:** Instead of manually manipulating the DOM, I defined how the UI should look based on the current state, letting React handle the updates.
- **Component Composition:** Using the `children` prop to create flexible wrapper components like `Tabs` and `Section`.

## 🧠 Technical Reference (Study Guide)

### 1. Components & Props

Components are the foundation of React. I used **Props** to pass data down to child components.

- **Destructuring:** Used to extract data directly in the component argument list.
- **Forwarded Props (...props):** Implemented in `Section` and `TabButton` to pass standard HTML attributes automatically to the underlying elements.

### 2. State Management (`useState`)

The `useState` hook allows the application to "remember" user interactions and re-render the UI dynamically.

### 3. Dynamic Components & Slots

- **Dynamic Wrapper Tags:** The `Tabs` component accepts a `ButtonsContainer` prop to dynamically define which HTML element (e.g., `menu`, `div`) should wrap the buttons.
- **Multiple Slots:** Using specialized props like `buttons` alongside `children` to pass multiple JSX structures to a single component.

### 4. Conditional Content

Implemented logic to display fallback messages or specific content based on the `selectedTopic` state.

## 🛠️ How to Run

1. **Install dependencies:** `npm install`
2. **Run the development server:** `npm run dev`
3. **Access:** Open the local URL (usually `http://localhost:5173`).

## 📂 Project Structure

- `App.jsx`: Main logic, state management, and layout.
- `components/`: Modular UI pieces including wrapper components like `Section.jsx` and `Tabs.jsx`.
- `data.js`: Centralized data store for concepts and examples.
