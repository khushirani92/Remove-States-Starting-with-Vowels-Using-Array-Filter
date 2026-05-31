# Remove States Starting with Vowels Using Array Filter

## 📌 Project Description
This project demonstrates how to use JavaScript `array.filter()` to remove all Indian states whose names start with a vowel.

---

## 🧠 Problem Statement
Given an array of states in India, filter out all states whose names start with a vowel (A, E, I, O, U).

---

## 🚀 Approach
- Create an array of states.
- Use `filter()` method.
- Check the first letter of each state.
- Remove states starting with vowels.

---

## 💻 JavaScript Code

```javascript
const states = [
    "Andhra Pradesh",
    "Bihar",
    "Uttar Pradesh",
    "Kerala",
    "Odisha",
    "Punjab",
    "Assam",
    "Karnataka",
    "Maharashtra",
    "Uttarakhand"
];

const result = states.filter(state => {
    const firstChar = state[0].toLowerCase();
    return !("aeiou".includes(firstChar));
});

console.log(result);
