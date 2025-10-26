# getBanglaDateObject()

The `getBanglaDateObject` function returns a **Bangla date object** containing the localized **day, month, weekday, and year** in Bangla format.

If no date is provided, it automatically returns the **current Bangla date** based on the system time.

---

## Function Definition

```ts
export const getBanglaDateObject = (dateInput?: Date) => {
    const today = dateInput ?? new Date();

    const day = today.getDate();
    const month = today.getMonth();
    const weekday = today.getDay();
    const year = today.getFullYear();

    // Bangla year starts from 14 April
    const isBeforeBoishakh = month < 3 || (month === 3 && day < 14);
    const banglaYear = year - (isBeforeBoishakh ? 594 : 593);

    return {
        day: convertToBanglaNumber(day),
        month: banglaMonths[month],
        weekday: banglaDays[weekday],
        year: convertToBanglaNumber(banglaYear)
    };
};
```

---

## Example Usage

```ts
import { getBanglaDateObject } from 'banglakit';

console.log(getBanglaDateObject());
/* Output (example):
{
  day: "২৬",
  month: "অক্টোবর",
  weekday: "রবিবার",
  year: "১৪৩২"
}
*/

console.log(getBanglaDateObject(new Date("2025-05-12")));
/* Output:
{
  day: "১২",
  month: "মে",
  weekday: "সোমবার",
  year: "১৪৩২"
}
*/
```

---

## Internally Uses

- `convertToBanglaNumber()` — converts English digits to Bangla.  
- `banglaMonths[]` — provides localized month names.  
- `banglaDays[]` — provides localized weekday names.

---

## Notes

- The Bangla year starts on **April 14 (Pohela Boishakh)**.  
- Returns an **object** with all values in **Bangla script**.  
- You can pass any JavaScript `Date` object to get the Bangla equivalent date.
