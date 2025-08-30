# DESSIGN PATTERNS

They are solutions a common software issues.

<br/>

## STRATEGY PATTERN

**❌ Problem: Long `if/else` or `switch` statements**

Hard to extend when adding new types.

```jsx
const calculateDiscount(type, amount) 
{
  if (type === "premium") 
  {
    return amount * 0.2;
  }
   
  else if (type === "vip") 
  {
    return amount * 0.3;
  } 
  
  else 
  {
    return 0;
  }
}
```

<br/>

### **✅ Solution: Strategy Pattern with JavaScript**

**1️⃣ Create a discountStrategies with our types**

```jsx
const discountStrategies = 
{
   premium: (amount) => 
   {
     return amount * 0.2;   
   },
      
   vip: (amount) => 
   {
     return amount * 0.3;   
   },
   
   default: (amount) => 
   {
     return amount * 0.2;   
   },
}
```

**2️⃣ Let’s get our discount name**

```jsx
const getDiscountName = () => 
{
    return "vip";
}
```

**3️⃣ Let’s get our discount strategy**

```jsx
const getDiscountStrategy = () => 
{
   const discountName = getDiscountName();

   return discountStrategies[discountName];
}

```

**4️⃣ Let’s calculate our discount.** 

```jsx
 const calculateDiscount = (basePrice, discountStrategy) => 
 {
    return discountStrategy(basePrice);
 }
 
 /*If basePrice it's 100 and our discrountStrategy is vip, then calculateDiscount 
 function will return 30*/
```