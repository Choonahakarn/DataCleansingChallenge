# THackle Data Storytelling — ความรุนแรงในครอบครัว 🏠

วิเคราะห์ข้อมูลการแจ้งเหตุความรุนแรงในครอบครัวจาก THackle Open Data  
ผ่านกระบวนการ Data Cleansing → EDA → Feature Engineering → Insight Discovery

---

## 📊 ภาพรวม

| ขั้นตอน | รายละเอียด |
|---|---|
| Data Cleaning | ลบ duplicate, rename columns, จัดการ null values |
| EDA | Distribution overview, KPI summary |
| Feature Engineering | สร้าง `relation_group` จาก 40+ relation types |
| Advanced EDA | 3 ข้อหลัก + 3 Bonus insights |

---

## 📁 โครงสร้างไฟล์

```
DataCleansingChallenge/
├── notebooks/
│   └── DataCleansingChallenge_600372.ipynb   # main notebook
├── data/
│   └── (วางไฟล์ CSV จาก Kaggle ที่นี่)
│       ├── uploads1.csv   ← df_event
│       ├── uploads2.csv   ← df_perp
│       └── uploads3.csv   ← df_vic
├── requirements.txt
└── .gitignore
```

---

## 🚀 วิธีรัน

```bash
pip install -r requirements.txt
```

แล้วเปิด `notebooks/DataCleansingChallenge_600372.ipynb` ใน Jupyter หรือ Colab

> **หมายเหตุ:** ต้องดาวน์โหลดไฟล์ข้อมูลจาก Kaggle competition แล้ววางในโฟลเดอร์ `data/`

---

## 🔍 Insights หลัก

- **ข้อ 1 — ใครเสี่ยง?** วิเคราะห์โครงสร้างอายุ-เพศผ่าน Population Pyramid Chart
- **ข้อ 2 — ที่ไหน เมื่อไหร่?** Hotspot เชิงพื้นที่และช่วงเวลา (4-panel layout)
- **ข้อ 3 — สัญญาณเตือน?** ลำดับความสำคัญปัจจัยเสี่ยง (Lollipop Chart)
- **Bonus 1** — Victim Relationship Profile
- **Bonus 2** — Gender × Risk Profile
- **Bonus 3** — Reporting Channel Gap

---

## 🛠️ Libraries

`pandas` · `numpy` · `matplotlib` · `seaborn`

---

*Super AI Engineer Season 6 — THackle Data Storytelling Competition*
