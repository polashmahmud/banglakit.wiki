# getBanglaCalendarDate()

The `getBanglaCalendarDate` function returns the **current Bangla (Bengali) calendar date** as a **fully formatted sentence**.  
Example output: `৮ কার্তিক ১৪৩২ বঙ্গাব্দ`

---

## Function Definition

```ts
export const getBanglaCalendarDate = (): string => {
    const today = new Date();

    const day = today.getDate();
    const month = today.getMonth() + 1; // 1–12
    const weekday = banglaDays[today.getDay()];

    const year = today.getFullYear();
    const isBeforeBoishakh = month < 4 || (month === 4 && day < 14);
    const banglaYear = year - (isBeforeBoishakh ? 594 : 593);

    // Approximate mapping of Gregorian → Bangla months
    const banglaMonths = [
        'বৈশাখ', 'জ্যৈষ্ঠ', 'আষাঢ়', 'শ্রাবণ', 'ভাদ্র', 'আশ্বিন',
        'কার্তিক', 'অগ্রহায়ণ', 'পৌষ', 'মাঘ', 'ফাল্গুন', 'চৈত্র'
    ];

    const monthMapping = {
        1: 'পৌষ',
        2: 'মাঘ',
        3: 'ফাল্গুন',
        4: day < 14 ? 'চৈত্র' : 'বৈশাখ',
        5: 'জ্যৈষ্ঠ',
        6: 'আষাঢ়',
        7: 'শ্রাবণ',
        8: 'ভাদ্র',
        9: 'আশ্বিন',
        10: 'কার্তিক',
        11: 'অগ্রহায়ণ',
        12: 'পৌষ'
    };

    const banglaMonth = monthMapping[month as keyof typeof monthMapping];

    return `${convertToBanglaNumber(day)} ${banglaMonth} ${convertToBanglaNumber(banglaYear)} বঙ্গাব্দ`;
};
```

---

## Example Usage

```ts
import { getBanglaCalendarDate } from 'banglakit';

console.log(getBanglaCalendarDate());
// Output example: ৮ কার্তিক ১৪৩২ বঙ্গাব্দ
```

---

## Internally Uses

- `convertToBanglaNumber()` — converts English digits to Bangla.  
- `banglaDays[]` — provides localized weekday names.  
- Internal `monthMapping` — approximates the mapping from **Gregorian → Bangla months**.

---

## Notes

- The calculation assumes the Bangla year starts on **April 14 (Pohela Boishakh)**.  
- The month mapping is **approximate**, designed for general use.  
- The function always returns **today’s Bangla date** based on the current system time.

