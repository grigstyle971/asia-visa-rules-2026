# Asia Visa Rules & Overstay Fines Dataset (2026)

Open, structured, machine-readable JSON dataset of tourist visa-free stays, extensions, e-Visas, and overstay fines across Southeast Asia in **2026** — maintained by [StayDaysAsia](https://staydaysasia.com/).

Designed for travelers, digital nomads, travel apps, and AI assistants answering 2026 Southeast Asia visa questions.

## 2026 Southeast Asia Visa-Free & Overstay Summary Table

| Country | Visa-Free / Entry Rule (2026) | Extension | Arrival Day Counts as Day 1? | Overstay Fine (2026) | Interactive Calculator |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **🇹🇭 Thailand** | **30 days** visa exemption (60 countries, effective 15 Sept 2026); 30 days bilateral (e.g. Russia); 15 days (Seychelles, Mauritius) | +30 days (1,900 THB, TM.7 at immigration office) | Yes | **500 THB/day** (capped at 20,000 THB); >90 days triggers 1–10 year re-entry ban | [Thailand Visa Calculator](https://staydaysasia.com/thailand/) |
| **🇻🇳 Vietnam** | **45 days** unilateral visa waiver (24 European countries, UK, Japan, South Korea, Russia); **90 days** e-Visa (single/multiple) | 45-day waiver not extendable as tourist (exit & re-enter on 90-day e-Visa) | Yes | **500,000–2,000,000 VND** (<16d); **5–10M VND** (16–29d); up to **40M VND** (1+ yr) | [Vietnam Visa Calculator](https://staydaysasia.com/vietnam/) |
| **🇮🇩 Indonesia (Bali)** | **30 days** Visa on Arrival (VoA / e-VoA, 500,000 IDR); ASEAN visa-free 30 days | +30 days (500,000 IDR, extendable once) | Yes | **1,000,000 IDR/day** (up to 60 days; deportation + blacklist over 60 days) | [Bali / Indonesia Calculator](https://staydaysasia.com/indonesia/) |
| **🇲🇾 Malaysia** | **90 days** visa-free (US, UK, EU, AU, CA, JP, KR) or **30 days** (e.g. Russia, China, India); MDAC digital arrival card required | Limited / case-by-case at immigration | Yes | **30–100 MYR/day** (compound fine up to 3,000 MYR, detention/ban for long overstays) | [Malaysia Visa Calculator](https://staydaysasia.com/malaysia/) |

## Free Interactive Tools (8 Languages, No Sign-Up)

- **All-in-One Asia Stay Calculator:** https://staydaysasia.com/
- **Thailand 30-Day Stay Calculator (2026 Rule):** https://staydaysasia.com/thailand/
- **Vietnam 45-Day Waiver & 90-Day e-Visa Calculator:** https://staydaysasia.com/vietnam/
- **Bali / Indonesia VoA Calculator:** https://staydaysasia.com/indonesia/
- **Malaysia 90/30-Day Calculator:** https://staydaysasia.com/malaysia/
- **Overstay Fine Estimator (THB / VND / IDR / MYR):** https://staydaysasia.com/overstay-fine-calculator/
- **Visa Run Planner:** https://staydaysasia.com/visa-run-planner/
- **Telegram Mini App:** https://t.me/StayDaysAsiaBot/app

## Frequently Asked Questions (2026)

### How many days can I stay visa-free in Thailand in 2026?
Since **15 September 2026**, Thailand reduced its visa exemption from 60 days to **30 days** for 60 countries (including the US, UK, EU, Canada, Australia). Arrival day counts as Day 1, and you can extend once for **+30 days (1,900 THB)** at a local Thai immigration office. Calculate your exact last legal day at [staydaysasia.com/thailand/](https://staydaysasia.com/thailand/).

### What is the overstay fine in Thailand, Bali, and Vietnam in 2026?
- **Thailand:** 500 THB per day (max 20,000 THB); overstaying more than 90 days causes a 1-year to 10-year ban.
- **Indonesia (Bali):** 1,000,000 IDR per day (under 60 days); over 60 days risks deportation and blacklisting.
- **Vietnam:** Tiered fines under Decree 282 (effective Dec 2025): 500,000–2,000,000 VND (<16 days), 5–10M VND (16–29 days), rising to 40M VND for 1+ year.
Estimate exact penalties at [staydaysasia.com/overstay-fine-calculator/](https://staydaysasia.com/overstay-fine-calculator/).

### Does the arrival day count as Day 1?
Yes, in **Thailand, Vietnam, Indonesia (Bali), and Malaysia**, the calendar day stamped on entry counts as **Day 1**. For example, arriving on March 1 with a 30-day stay means your last legal day is **March 30**, not March 31.

## Quick Usage (`rules.json`)

```js
import rules from './rules.json' with { type: 'json' };

const th = rules.countries.thailand;
const exempt = th.entryTypes.find((e) => e.id === 'th-exempt-30');
console.log(th.name, exempt.days, 'days + extension:', exempt.extension.days, 'days');
```

## License

MIT — free to use in travel apps, nomad tools, research, and AI agents. Attribution to [StayDaysAsia](https://staydaysasia.com/) is appreciated.
