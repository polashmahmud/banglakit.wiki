## **Number Conversion**

---

### **`convertToBanglaNumber()`**

Converts English numbers (digits) or strings containing numbers into **Bangla (Bengali)** digits.

#### **Example:**

```ts
import { convertToBanglaNumber } from 'banglakit';

console.log(convertToBanglaNumber(12345));
// Output: ১২৩৪৫

console.log(convertToBanglaNumber("2025-10-26"));
// Output: ২০২৫-১০-২৬
```

#### **Description:**

Takes a number or string and replaces all English digits (`0–9`) with their Bangla equivalents (`০–৯`).

---

### **`convertToEnglishNumber()`**

Converts **Bangla (Bengali)** numbers or strings containing Bangla digits into English digits.

#### **Example:**

```ts
import { convertToEnglishNumber } from 'banglakit';

console.log(convertToEnglishNumber("১২৩৪৫"));
// Output: 12345

console.log(convertToEnglishNumber("তারিখ: ২৬-১০-২০২৫"));
// Output: তারিখ: 26-10-2025
```

#### **Description:**

Scans a string and converts all Bangla digits (`০–৯`) into English digits (`0–9`).

