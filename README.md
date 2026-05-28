# 💧 पाणीपुरवठा तक्रार Tool — वाशी, पेण, रायगड

A one-click complaint emailer for the water supply crisis in **Washi village, Pen Taluka, Raigad, Maharashtra (PIN: 402107)**.

## 🚀 Live Demo

👉 **[Open Tool → GitHub Pages URL]**
*(Enable GitHub Pages: Settings → Pages → Branch: main → `/root`)*

---

## 🔥 Problem

- Water supply comes **once every 5 days**
- Only **2 hours** of supply at a time
- Arrives at **2–4 AM midnight** — disrupting sleep for elderly, children, and working people

---

## ✅ What This Tool Does

| Feature | Details |
|---|---|
| 📧 One-click Gmail | Opens Gmail compose with **To, Subject, Body pre-filled** |
| 🏛️ Collector email | `collector.raigad@maharashtra.gov.in` |
| 🏢 CEO ZP email | `ceo.raigad@maharashtra.gov.in` |
| 🐦 Twitter/X draft | Pre-written Marathi tweet with @CollectorRaigad @CMOMaharashtra |
| 📋 Copy to clipboard | One-click copy of the tweet |
| 🔗 Portal links | Direct link to `grievances.maharashtra.gov.in` |

---

## 📂 Files

```
water-complaint-emailer/
├── index.html      ← Main tool (single file, no dependencies)
└── README.md
```

---

## 🛠 How to Use

### Option 1: GitHub Pages (Recommended)
1. Fork or clone this repo
2. Go to **Settings → Pages**
3. Source: **Branch: main**, Folder: **/ (root)**
4. Share the generated URL with all villagers

### Option 2: Open Locally
Just double-click `index.html` — works offline, no server needed.

---

## ✏️ Customize

To change the email body or add recipients, edit these lines in `index.html`:

```javascript
const recipients = {
  collector: 'collector.raigad@maharashtra.gov.in',
  ceo: 'ceo.raigad@maharashtra.gov.in'
};
```

---

## 📣 Authorities to Contact

| Authority | Contact |
|---|---|
| जिल्हाधिकारी (Collector), Raigad | collector.raigad@maharashtra.gov.in |
| CEO, Zilla Parishad Raigad | ceo.raigad@maharashtra.gov.in |
| CM Helpline | 1800-120-8040 (Toll Free) |
| Online Portal | [grievances.maharashtra.gov.in](https://grievances.maharashtra.gov.in) |
| Twitter | @CollectorRaigad @InfoRaigad @CMOMaharashtra |

---

## 💡 Tips for More Impact

- Share the tool link with **10+ villagers** — multiple complaints = more pressure
- File on `grievances.maharashtra.gov.in` AND email — dual-track approach
- Screenshot and post on X tagging officials
- Ask local Sarpanch to co-sign the email

---

*Built for the residents of Washi, Pen Taluka, Raigad to access their right to clean water supply.*
