## Bangla Month & Day Utilities

These utility functions help you get **Bangla month** and **day names** based on their numeric index (like 1 for January or Sunday).

### Functions

#### `getBanglaMonth(monthIndex: number): string`

Returns the Bangla name of a month based on the given index (1–12).

**Example:**

```ts
import { getBanglaMonth } from 'banglakit';

console.log(getBanglaMonth(1)); // Output: জানুয়ারি
console.log(getBanglaMonth(12)); // Output: ডিসেম্বর
```

---

#### `getBanglaDay(dayIndex: number): string`

Returns the Bangla name of a day based on the given index (1–7).

**Example:**

```ts
import { getBanglaDay } from 'banglakit';

console.log(getBanglaDay(1)); // Output: রবিবার
console.log(getBanglaDay(5)); // Output: বৃহস্পতিবার
```

---

### Source Data

```ts
export const banglaMonths = [
  'জানুয়ারি', 'ফেব্রুয়ারি', 'মার্চ', 'এপ্রিল', 'মে', 'জুন',
  'জুলাই', 'আগস্ট', 'সেপ্টেম্বর', 'অক্টোবর', 'নভেম্বর', 'ডিসেম্বর'
];

export const banglaDays = [
  'রবিবার', 'সোমবার', 'মঙ্গলবার', 'বুধবার', 'বৃহস্পতিবার', 'শুক্রবার', 'শনিবার'
];
```

---

### Notes

* `monthIndex` starts from **1** (for জানুয়ারি).
* `dayIndex` also starts from **1** (for রবিবার).
* If an invalid index is given, the function will return an empty string (`''`).
