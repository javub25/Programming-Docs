# ZUSTAND - GLOBAL STATE

Here are my steps to use Zustand global state with React 💥

# 📕 Installation

```jsx
npm install zustand
```

# 📕 Imports

```jsx
import { create } from "zustand";
import { persist } from "zustand/middleware";
import { useShallow } from "zustand/react/shallow";
```

- **create** —> This is how you **build** your Zustand Store.

- **persist** —> it allows to **syncronize your store data** into **localStorage** or **sessionStorage.**
    
    By default it uses ***localStorage.*** 💥
    

- **useShallow** —> **prevents** unnecesary re-renders. It makes sure your components only updates if the specific data **has changed.**

# 📕 How to create our store

## 📕 Directory

Let’s create a **store folder** in our project and then a file called **useStore.ts**

**Zustand** creates a **custom hook** to use it’s store in your **components.**

```jsx
src
  store
     useStore.ts
```

## 📕 Store file

```tsx
import { create } from 'zustand'

const useStore = create<BearState>((set) => (
 {
    bears: 0,
  
     increasePopulation: () => {
       set((state) => ({ bears: state.bears + 1 }));
     },
       
     removeAllBears: () => {
      set({ bears: 0 });
     },   
   }
));
```

Our **Zustand store** will contain a **dynamic variable** named **bears** with **two functions.**

- increasePopulation

Will increase the current **bears value** **to 1 each time.** ✅

- removeAllBears

Will initialize **bears value to 0.** ✅

## 📕 Store Methods

```tsx
const useStore = create<BearState>((set, get) => ()
```

### 👉🏻 SET

Allows to update our Zustand store.

If we look back at the previous example: 👆🏻

- **set** help us to **update bears value**, **increase it or delete it.**  ✅
- **state argument** is used **to get access** to the **store’s current property** **before you modify it**. ✅

```jsx
set((state) => ({ bears: state.bears + 1 }))
```

### 👉🏻 GET

Unlikely set, it allows to get the current variable value

```jsx
decreaseIfTen: () => 
{
   const currentBears = get().bears;
   
    if (currentBears === 10) 
    {
        set({ bears: currentBears - 1 });
    }
 },
```

In this example, **currentBears** **gets** the current value of bears to **decrease it once it reaches 10.**

## 📕 Persist Data into LocalStorage

```tsx
const useStore = create<BearState>()(
  **persist(**
       (set, get) => (
           {
             bears: 0,
      
             increasePopulation: () => {
                set((state) => ({ bears: state.bears + 1 }));
             },
           
             removeAllBears: () => {
               set({ bears: 0 });
             },
         }),
      
        **{
          name: 'bears-storage',
        }**
     )
  );
```

- Let's wrap our store with **persist** and, finally, think of a **storage name** to save all our data in **localStorage.**

## 📕 Store TypeScript Types

```tsx
type BearState 
{
  bears: number;
  increasePopulation: () => void;
  removeAllBears: () => void;
}
```

- `bears` value will always be a **number.**
- **increasePopulation and removeAllBears** don’t need any argument and return a value.
    
    Because their purpose is to update `bears` property.
    

If we need to pass an argument number to `increasePopulation` would be:

```tsx

increasePopulation: (populationNumber: number) => void;

```

# 📕 How to use our store into components

### 👉🏻 Show bears value

Let’s imagine we have a  `BearCounter` component that displays  `bears` value.

```tsx
const BearCounter = () => 
{
  const bears = useStore((state) => state.bears)
  
  return <h1>{bears} bears around here...</h1>
}
```

Once **useStore** is imported to **our file, state** is defined to **get access to the bears** property into our store.

### 👉🏻 Update bears value

```tsx
const increaseBears = () => 
{
  const increasePopulation = useStore((state) => state.increasePopulation);
  
  return <button onClick={increasePopulation}> Increase Bear </button>
}
```