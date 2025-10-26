# Bangla Year Utilities

This module provides utilities for calculating and converting **Bangla (Bengali) years** based on the Gregorian calendar.  
The Bangla New Year starts on **April 14** every year.

---

## Functions

### `getBanglaYear()`

Returns the **current Bangla year** based on today’s Gregorian date.

```ts
import { getBanglaYear } from 'banglakit';

console.log(getBanglaYear());
// Output: ১৪৩২
```

**Explanation:**  
The Bangla New Year starts on April 14.  
If the date is before April 14, the Bangla year = `Gregorian year - 594`, otherwise `Gregorian year - 593`.

---

### `getEnglishToBanglaYear(englishYear, month?, date?)`

Converts a given **Gregorian year** (with optional month and date) into **Bangla year**.

```ts
import { getEnglishToBanglaYear } from 'banglakit';

console.log(getEnglishToBanglaYear(2025));
// Output: ১৪৩২

console.log(getEnglishToBanglaYear(2025, 3, 10)); 
// Output: ১৪৩১ (since before April 14)
```

**Parameters**

| Parameter | Type | Default | Description |
|------------|------|----------|-------------|
| `englishYear` | `number` | — | The Gregorian year. |
| `month` | `number` | `4` | Month (1–12). |
| `date` | `number` | `14` | Date (1–31). |

---

### `getBanglaToEnglishYear(banglaYear)`

Converts a **Bangla year** into its **Gregorian equivalent**.

```ts
import { getBanglaToEnglishYear } from 'banglakit';

console.log(getBanglaToEnglishYear(1432));
// Output: "2025"
```

---

### `getBanglaNewYearDate(englishYear?)`

Returns the **Bangla New Year date (April 14)** for a given or current English year.

```ts
import { getBanglaNewYearDate } from 'banglakit';

console.log(getBanglaNewYearDate());
// Output: "Mon Apr 14 2025"

console.log(getBanglaNewYearDate(2023));
// Output: "Fri Apr 14 2023"
```

---

### `isBanglaLeapYear(banglaYear?)`

Checks whether a given (or current) **Bangla year** corresponds to a **leap year** in the Gregorian calendar.

```ts
import { isBanglaLeapYear } from 'banglakit';

console.log(isBanglaLeapYear(1431)); // false
console.log(isBanglaLeapYear(1432)); // true or false (depends on equivalent English year)
```

---

### `getBanglaYearInfo()`

Returns an **object** containing detailed info about the current Bangla year.

```ts
import { getBanglaYearInfo } from 'banglakit';

console.log(getBanglaYearInfo());
/* Output:
{
  englishYear: 2025,
  banglaYear: '১৪৩২',
  newYearDate: '১৪ এপ্রিল, ২০২৫',
  isLeapYear: false
}
*/
```

---

## Internally Uses

- `convertToBanglaNumber()` — converts English digits to Bangla.  
- `convertToEnglishNumber()` — converts Bangla digits to English.  
- JavaScript `Date` object — for current system date.

---

## Notes

- The Bangla New Year is always considered to start on **April 14**.  
- Functions return **Bangla digits** as strings.  
- Leap year check is based on the equivalent Gregorian year.
