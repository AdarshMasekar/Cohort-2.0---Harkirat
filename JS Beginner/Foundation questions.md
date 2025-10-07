````markdown
# 🧠 JavaScript Practice Problems

A curated collection of **beginner to medium-level JavaScript problems** with clear solutions and explanations.  
These exercises focus on loops, strings, arrays, conditionals, and logic building — perfect for anyone starting their JS journey.

---

## 🚀 Batch 1 — Beginner Level

### 1️⃣ Print Even Numbers
**Problem:**  
Write a function that prints all even numbers from 1 to `n`.

```js
function printEvenNumbers(n) {
  for (let i = 0; i <= n; i += 2) {
    console.log(i);
  }
}

printEvenNumbers(20);
````

---

### 2️⃣ Reverse a String

**Problem:**
Reverse a given string.

```js
function reverseString(str) {
  return str.split("").reverse().join("");
}

console.log(reverseString("adarsh")); // "hsrada"
```

---

### 3️⃣ Find the Largest Number in an Array

**Problem:**
Return the largest number from an array.

```js
function findLargest(arr) {
  let max = arr[0];
  for (let i = 1; i < arr.length; i++) {
    if (arr[i] > max) {
      max = arr[i];
    }
  }
  return max;
}

console.log(findLargest([10, 25, 3, 99, 45])); // 99
```

---

### 4️⃣ Count Vowels in a String

**Problem:**
Count the number of vowels in a given string.

```js
function countVowels(str) {
  const vowels = "aeiouAEIOU";
  let count = 0;
  for (let char of str) {
    if (vowels.includes(char)) {
      count++;
    }
  }
  return count;
}

console.log(countVowels("javascript")); // 3
```

---

### 5️⃣ Sum of Numbers (1 to 100)

**Problem:**
Find the sum of all numbers from 1 to 100 using a loop.

```js
function sumToHundred() {
  let sum = 0;
  for (let i = 1; i <= 100; i++) {
    sum += i;
  }
  return sum;
}

console.log(sumToHundred()); // 5050
```

---

## ⚙️ Batch 2 — Medium Level

### 6️⃣ Check for Palindrome

**Problem:**
Check if a string reads the same backward and forward.

```js
function isPalindrome(str) {
  str = str.toLowerCase().replace(/[^a-z0-9]/g, "");
  return str === str.split("").reverse().join("");
}

console.log(isPalindrome("madam")); // true
console.log(isPalindrome("adarsh")); // false
```

---

### 7️⃣ Find the Second Largest Number

**Problem:**
Find the second largest number in an array without sorting.

```js
function secondLargest(arr) {
  if (arr.length < 2) {
    console.log("Array too small");
    return;
  }

  let max = -Infinity;
  let secmax = -Infinity;

  for (let i = 0; i < arr.length; i++) {
    const num = arr[i];
    if (num > max) {
      secmax = max;
      max = num;
    } else if (num > secmax && num < max) {
      secmax = num;
    }
  }

  if (secmax === -Infinity) {
    console.log("No second largest element");
  } else {
    console.log(secmax);
  }
}

// Tests
secondLargest([10, 10, 10]); // No second largest element
secondLargest([50, 40, 45]); // 45
secondLargest([10, 45, 40, 30, 20, 44, 50]); // 45
```

---

### 8️⃣ Count Character Frequency

**Problem:**
Return an object showing how many times each character appears in a string.

```js
function countCharacters(str) {
  const freq = {};
  for (let char of str) {
    freq[char] = (freq[char] || 0) + 1;
  }
  return freq;
}

console.log(countCharacters("hello"));
// Output: { h: 1, e: 1, l: 2, o: 1 }
```

---

### 9️⃣ Remove Duplicates from an Array

**Problem:**
Return a new array with duplicate elements removed.

```js
function removeDuplicates(arr) {
  return [...new Set(arr)];
}

console.log(removeDuplicates([1, 2, 2, 3, 4, 4, 5]));
// Output: [1, 2, 3, 4, 5]
```

---

### 🔟 Find the Missing Number

**Problem:**
You are given an array of `n-1` numbers taken from `1` to `n`.
Find the missing number.

```js
function findMissingNumber(arr, n) {
  const totalSum = (n * (n + 1)) / 2;
  const arrSum = arr.reduce((acc, num) => acc + num, 0);
  return totalSum - arrSum;
}

console.log(findMissingNumber([1, 2, 4, 5, 6], 6)); // 3
```

---

## 💡 Bonus Challenge — Most Common Word in a Sentence

**Problem:**
Find the most frequent word in a given sentence.

```js
function mostCommonWord(sentence) {
  const words = sentence.toLowerCase().split(/\W+/);
  const freq = {};
  let maxWord = "";
  let maxCount = 0;

  for (let word of words) {
    if (word) {
      freq[word] = (freq[word] || 0) + 1;
      if (freq[word] > maxCount) {
        maxCount = freq[word];
        maxWord = word;
      }
    }
  }

  return `${maxWord} → ${maxCount} times`;
}

console.log(mostCommonWord("This is a test. This test is simple."));
// Output: "this → 2 times"
```

---

## 🧾 Summary

| #     | Problem            | Concepts Covered         |
| ----- | ------------------ | ------------------------ |
| 1     | Print Even Numbers | Loops, conditionals      |
| 2     | Reverse String     | String methods           |
| 3     | Find Largest       | Array traversal          |
| 4     | Count Vowels       | Loops, conditionals      |
| 5     | Sum of Numbers     | Loops, arithmetic        |
| 6     | Palindrome         | Strings, comparison      |
| 7     | Second Largest     | Logic, conditionals      |
| 8     | Count Characters   | Objects, frequency count |
| 9     | Remove Duplicates  | Sets, arrays             |
| 10    | Missing Number     | Math, arrays             |
| Bonus | Most Common Word   | Strings, objects, regex  |

---

👨‍💻 **Author:** Adarsh
📅 **Updated:** October 2025
⭐ Perfect for JavaScript beginners & interview prep

```
Would you like me to also generate a **README.md version** (shorter, GitHub-style intro + link to this file)? That’s usually a good idea for repos that hold multiple JS files or practice sets.
```
