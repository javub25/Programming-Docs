# FEATURE DRIVEN ARCHITECTURE

<br/>

# 1) **Folders by Responsibility**

<br/>

## 1.1) Assets

Stores multimedia content like images and fonts.

1. **svg** folder for icons.
2. **font** folder for downloaded fonts (e.g., **woff** format).

<br/>

## 1.2) Components vs Layouts

1. **Components** are reusable functions that render JSX code.
2. **Layouts** are structures of your app, like `Header`, `Navbar`, or `Footer`.

<br/>

## 1.3) Contexts

The main directory where we store global state, such as:

1. **Context API**
2. **Zustand**
3. **Redux Toolkit**

<br/>

## 1.4) Data

The directory where we store static models or data that we want to reuse throughout the app.

1. **Lists of objects**
2. **JSON files**
3. **Constants**

<br/>

## 1.5) Hooks

Allows us to create custom hooks that share logic between multiple components, following the **use** nomenclature.

What’s the difference between a **global state** and a **custom hook**? 🤔


1️⃣ **Global State:**  Shares the same state across multiple components. <br/>
2️⃣ **Custom hooks:**  Each component creates a new state with the same logic.


![image.png](image.png)

<br/>

## 1.6) Services

Stores functions that handle **asynchronous tasks.**

• One of the most common use cases is calling APIs, which are often used with the `useEffect` hook.

<br/>

## 1.7) Styles

The place where we centralize global styles, such as **CSS** or frameworks like **TailwindCSS.**

<br/>

## 1.8) Utils

A folder for creating reusable utility functions.

<br/>

## 1.9) Routes

 The place where we manage each route of our application using **react-router**.

<br/>

## 2) Pages

This is where we store all the views that are displayed based on the routes.

![image.png](image%201.png)

<br/>

# 2) **Feature-based Architecture**

```tsx
features /
    feat_1/
       components/
       hooks/
       utils
     feat_2/
       components/
       hooks/
       utils/
```
<br/>

✅ **Advantages**:

- Making each feature self-contained and easier to maintain.
- Promotes scalability as your app grows.