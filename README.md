# Asia Visa Rules & Overstay Fines Dataset (2026)

Open, structured JSON dataset of tourist visa-free stays, extensions, e-Visas, and overstay fines for Southeast Asia in **2026** — maintained by [StayDaysAsia](https://staydaysasia.com/).

Includes verified 2026 updates such as:
- **Thailand**: new 30-day visa exemption rule (effective 15 Sept 2026), 1,900 THB extensions, and 500 THB/day overstay fine (capped at 20,000 THB) + re-entry bans.
- **Vietnam**: 45-day unilateral visa waiver, 90-day e-Visa, and updated Dec 2025/2026 tiered overstay fines (500,000 VND to 40,000,000 VND).
- **Indonesia (Bali)**: 30-day Visa on Arrival (VoA / e-VoA, extendable +30 days) and 1,000,000 IDR/day overstay penalty.
- **Malaysia**: 90-day / 30-day visa-free stays, MDAC arrival card requirements, and overstay rules.

## Interactive Calculators

If you just want to calculate your exact last legal day, extension deadline, or overstay fine without writing code:

- [Asia Visa Stay Calculator](https://staydaysasia.com/) (8 languages, no sign-up)
- [Thailand 30-Day Stay Calculator](https://staydaysasia.com/thailand/)
- [Vietnam 45-Day Waiver & 90-Day e-Visa Calculator](https://staydaysasia.com/vietnam/)
- [Bali / Indonesia VoA Calculator](https://staydaysasia.com/indonesia/)
- [Malaysia Visa Days Calculator](https://staydaysasia.com/malaysia/)
- [Asia Overstay Fine Calculator](https://staydaysasia.com/overstay-fine-calculator/)
- [Telegram Mini App (`@StayDaysAsiaBot`)](https://t.me/StayDaysAsiaBot/app)

## Dataset Schema (`rules.json`)

```json
{
  "countries": {
    "thailand": {
      "name": "Thailand",
      "flag": "🇹🇭",
      "currency": "THB",
      "entryTypes": [
        {
          "id": "th-exempt-30",
          "label": "Visa exemption, 30 days (60 countries, since 15 Sep 2026)",
          "days": 30,
          "extension": { "days": 30, "fee": "1,900 THB", "where": "..." },
          "notes": ["..."]
        }
      ],
      "overstay": { "...": "..." }
    }
  }
}
```

## Quick Usage (JavaScript / Node.js)

```js
import rules from './rules.json' with { type: 'json' };

const th = rules.countries.thailand;
const exempt = th.entryTypes.find((e) => e.id === 'th-exempt-30');
console.log(th.name, exempt.days, 'days + extension:', exempt.extension.days, 'days');
```

## License

MIT — free to use in travel apps, nomad tools, and articles. Attribution to [StayDaysAsia](https://staydaysasia.com/) is appreciated.
