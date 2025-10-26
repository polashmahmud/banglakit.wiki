# Get Formatted Bangla Date

The `getFormattedBanglaDate` function returns the **current date in Bangla**, following a customizable format pattern — similar to how libraries like **Moment.js** or **Day.js** handle date formatting.  

It automatically converts English numbers and month/day names into Bangla.

---

## Function

```ts
export const getFormattedBanglaDate = (format = "D MMMM, dddd, YYYY"): string => {
    // Returns formatted Bangla date
};
```

---

## Parameters

| Parameter | Type | Default | Description |
|------------|------|----------|-------------|
| `format` | `string` | `"D MMMM, dddd, YYYY"` | The desired date format. You can customize tokens to control how the date appears. |

---

## Example Usage

```ts
import { getFormattedBanglaDate } from 'banglakit';

console.log(getFormattedBanglaDate());
// Output: ২৬ অক্টোবর, রবিবার, ২০২৫

console.log(getFormattedBanglaDate("DD/MM/YYYY"));
// Output: ২৬/১০/২০২৫

console.log(getFormattedBanglaDate("dddd, D MMMM"));
// Output: রবিবার, ২৬ অক্টোবর
```

---

## Internally Uses

This function depends on:

- `convertToBanglaNumber()` — to convert English digits to Bangla.  
- `banglaMonths[]` and `banglaDays[]` — for localized month and day names.

---

## Notes

- The function always returns **today’s date** based on the system time.  
- If you want to format any **specific date**, you can easily extend this function later.  
- Unknown or invalid **format tokens** will be left unchanged in the output.
