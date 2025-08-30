# TYPESCRIPT

<br/>

# **1) What is TypeScript?**

It is a set of tools that allows us to define the type of our variables, functions, or objects.

<br/>

# **2) How does it benefit us?**

- It improves the readability of our code in the long term because we will always know the type of the data.

- It quickly alerts us when we assign a value to a variable that doesn't match the defined type.

For example: when we try to assign a string instead of a number.

<br/>

# **3) Interfaces vs Types**

Both allow us to create object structures, but they have differences:

- **Interfaces:** Used when we want to extend an object structure. **(extends)**
- **Types:** Used when we need multiple types **(union)** or combine multiple objects. **(intersection)**

<br/>

## **3.1) Extends**

Imagine we have an interface where we want to define each Person in a school.

```jsx
interface Person {
  name: string;
  lastName: string;
  age: number;
  hobbies: string[];
}
```

<br/>

Now, we create another interface for a teacher who is teaching at the school.

We’ll get all the information from **Person** and add what courses the teacher teaches.

To do this, we’ll use **extends**, which allows us to reuse data from **Person** and add a property that wasn’t present.

```jsx
interface Teacher extends Person {
  courses: string[ ];
} 
```

<br/>

## 3.2) Union

Allows us to create a structure that can have multiple values.

For example, if we want to manage the status of the application, we know that a feature can either **succeed or fail.**

In TypeScript, we write it as follows, using `|` (pipe) to indicate it can be one value or the other.

```jsx
export type Status = "Success" | "Failure"
```

<br/>

## 3.3) Intersection

It’s the way we can group multiple structures together.

We use the `&` operator.

```jsx
type Employee = {
  id: string;
  name: string;
}

type Remote = {
  status: boolean;
}

type RemoteEmployee = Employee & Remote
```

<br/>

# **4) Best Practices**

## 4.1) Pick

This allows us to select one or more properties we want from a structure.

Let’s imagine we want to know about a Student’s:

- Name
- Hobbies

Since these properties already exist in **Person**, we do the following:

1. Specify the structure’s name —> (Person)
2. Specify the properties we want to **pick —>** (name and hobbies)

```tsx
type Student = Pick<Person, "name" | "hobbies">
```

<br/>

## 4.2) Omit

This allows us to exclude a property we don’t want.

Let’s say, we don’t want to know the **last name** of the student, but we do want everything else.

```tsx
type Student = Omit<Person, "lastName">
```

<br/>

## 4.3) Required

This makes all properties of a structure required.

For example, if we want to request all the information of a Person, and by default the marital status was optional:

- `status` was optional with the chaining operator (**?**) and its values were "married" or "single".
- **PersonRequired** will make all properties required.

```tsx
type Person = {
  name: string;
  lastName: string;
  hobbies: string[ ];
  status?: "married" | "single";
}

type PersonRequired = Required<Person>
```

<br/>

# **5) How to pass props?**

<br/>

## 5.1) **First Way**

1. We create our structure **(UserProps)**.
2. We send the props to the **User** component and **use destructuring** to access them.

```tsx
export type UserProps = {
  name: string;
  lastName: string;
}

const User = (props: UserProps) => 
{
   const {name, lastName} = props;

  return <>
    <p>{name}: {lastName}</p>  
  </>
}
```

<br/>

## 5.2) Second way

1. We don’t create an object for the props.
2. We directly access the properties being passed.

 

```tsx
export type UserProps = {
  name: string;
  lastName: string;
}

const User = ({name, lastName}: UserProps) => 
{
  return 
   <>
      <p>{name}: {lastName}</p>  
   </>
 }
```

<br/>

# **6) Hooks**

In React, to create typed hooks, we need to follow this pattern:

```tsx
use**HookName<Type>(initialValue)**
```

## 6.1) useState

We can use **primitive data** types, like **boolean**, or more complex types like **objects or arrays.**

- Let’s say, we want to create a list of courses that the user can add new ones:

```tsx
//1) 
type Course = {
  id: string;
  name: string;
}

//2) 
type Courses = Course[ ];

//3) 
const [courses, setCourses] = useState<Courses>([])

```

1. **Define the content** of a **course.**
2. **Define the structure** for the **course list.**
3. **Create the state** with the **course list type, initializing** it as an **empty array.**

<br/>

### 6.1.1) **Updater function in TypeScript**

When you need to update the state **based on its previous value**, you need to use an **updater** function.

- Let’s imagine we have a counter and we want to increment or decrement the value from the `setCounter` function.

We’ll need to focus on the **previous number.**

```tsx
export type CounterType = {
    setCounter: (updater: (oldCounter: number) => number) => void;
}
```

<br/>

### 6.1.2) **🧩 What does setCounter do?**

- **setCounter** is a function that receives an **updater** function as a parameter.

**updater**

- Receives the current counter value (`oldCounter: number`).
- Returns the new counter value (`number`).

**setCounter**

- Does not return anything `void`, because its purpose is to update the state.
****

<br/>

### 6.1.3) **🧩 How to use setCounter?**

```tsx
//Increment and decrement utilities

export const increment = ({setCounter}: CounterType) => 
		setCounter(oldCounter => oldCounter + 1)
		
		
export const decrement = ({setCounter}: CounterType) => 
	setCounter(oldCounter => oldCounter - 1)

```

```tsx
//Counter Component

export const Counter = () => 
{
    const { counter, setCounter } = useCounter();

    return (
        <>
            <h1>Counter: {counter}</h1>
            <button onClick={() => increment({setCounter})}>Increment</button>
            <button onClick={() => decrement({setCounter})}>Decrement</button>
        </>
    );
}
```

<br/>

## 6.2) useRef

Imagine we want to focus on a text input element when the user clicks a button.

1. Create our `useRef` hook.
2. Point the reference to the input element we want to access.

```tsx
 
1) 
const inputRef = useRef<HTMLInputElement>(null)

// Type: It will be an Input element from the DOM
// Value: null (since by default, it won’t have a value).
```

```tsx
2) 
const handleClick = ( ) => inputRef.current.focus();

<input ref={inputRef} type="text"/>
<button onClick={handleClick}>Focus Input</button>
```

<br/>

## 6.3) useContext

We create a small global state to add fans to a soccer stadium.
****

<br/>

### 6.3.1) Types

- **StadiumType**: Contains the number of fans in the stadium.
- **StadiumProviderProps**: Contains the components that will be rendered by the provider.
- **StadiumContextType**: Contains the values that the context will return.

```tsx
type StadiumType = {
  people: number;
}

type StadiumProviderProps = {
  children: React.ReactElement;
}

type StadiumContextType = {
  stadium: StadiumType,
  addPeople: () => void
}
```

**Note:** `children` is a special property that allows rendering child components within the provider.

There are two types:

- **React.Element** → Typed components with the `.tsx` extension.
- **React.Node** → Anything React can render (strings, numbers, null, undefined, arrays, etc.).

<br/>

### 6.3.2) Context

- **StadiumContext**: Creates the context with an initial value of `null`.
- **StadiumProvider**: The provider that shares the `stadium` state and the `addPeople` function between components.
- **useStadium**: Custom hook that allows using the context within components.

```tsx
const StadiumContext = createContext<StadiumContextType>(null);

const StadiumProvider = ({children}: StadiumProviderProps) => 
{
 const [stadium, setStadium] = useState<StadiumType>({
     people: 0
  });
    
  const addPeople = () => setStadium(oldValue => ({ people: oldValue.people + 1 }));
 
  
  return (
    <StadiumContext.Provider value={{stadium, addPeople}}>
       {children}
    </StadiumContext.Provider>
  ) 
}

const useStadium = () => {
  const context = useContext(StadiumContext);
 
  if (!context) {
    throw new Error("useStadium should be used within StadiumProvider");
  }
  
  return context;
};

```

<br/>

### 6.3.3) How to use it within a component

```tsx
const StadiumPeople = ( ) => 
{
  const { stadium, addPeople } = useStadium();
  
  return (
    <>
      <h2>Personas en el estadio: {stadium.people}</h2>
      <button onClick={addPeople}>Añadir persona</button>
    </>
  );
}
```

<br/>

# 7) Events

- React.ChangeEvent
- React.MouseEvent

<br/>

## 7.1) React.ChangeEvent

It will trigger an event every time the user types a new letter.

```tsx
const handleChange = (e: React.ChangeEvent<HTMLInputElement>)

<input onChange={(e) => handleChange(e)}></input>
```

<br/>

## 7.2) React.MouseEvent

It will trigger an event when the user clicks buttons or performs mouse movements such as MouseOver, MouseOut, etc.

```tsx
const handleClick = (e: React.MouseEvent<HTMLButtonElement>);

<button onClick={(e) => handleClick(e)}>Clica en el botón</button>
```