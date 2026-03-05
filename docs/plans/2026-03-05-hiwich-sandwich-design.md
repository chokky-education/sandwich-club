# Design: เว็บร้าน "หิววิช" (Hiuwich Sandwich)

## 1. Project Overview

**Project Name:** เว็บร้านแซนวิช "หิววิช"
**Type:** Static Website (Single Page)
**Core Functionality:** แสดงเมนูแซนวิช + ราคา + รูปภาพ + ข้อมูลติดต่อ และปุ่มสั่งผ่าน LINE
**Target Users:** นักศึกษา/คนที่ทำงานแถวมหาวิทยาลัย ที่ต้องการสั่งแซนวิชสดใหม่

---

## 2. UI/UX Design

### Layout Structure (Single Page)

```
┌─────────────────────────────┐
│        Header               │
│   🏪 หิววิช Sandwich       │
│      "แซนวิชหน้ามหาลัย"     │
├─────────────────────────────┤
│        Hero Section         │
│   [รูปแซนวิชสวยๆ]          │
│   "สด อร่อย ตรงเวลา"        │
├─────────────────────────────┤
│        เมนู & ราคา          │
│   🥪 ไข่มายอน (45฿)        │
│   🥪 แฮมชีส (50฿)          │
│   🥪 ไก่ย่าง (55฿)         │
├─────────────────────────────┤
│        รูปภาพเมนู           │
│   [รูป1] [รูป2] [รูป3]      │
├─────────────────────────────┤
│        ข้อมูลติดต่อ         │
│   📍 หน้ามหาวิทยาลัย        │
│   🕐 11:00-14:00 น.        │
│   📱 [ปุ่มสั่งผ่าน LINE]    │
├─────────────────────────────┤
│        Footer               │
│   © 2024 หิววิช             │
└─────────────────────────────┘
```

### Visual Design

- **Color Palette:**
  - Primary: เขียวสดใส (Fresh green) - `#22C55E`
  - Secondary: ขาวนม (Cream) - `#FFFBF5`
  - Accent: ส้ม (Orange) - `#F97316`
  - Text: เทาเข้ม - `#1F2937`

- **Typography:**
  - Headings: Prompt (Thai-friendly)
  - Body: Kanit

- **Responsive Breakpoints:**
  - Mobile: < 640px (1 column)
  - Tablet: 640px - 1024px (2 columns)
  - Desktop: > 1024px (3 columns for menu)

---

## 3. Technical Specification

### Tech Stack
- **Framework:** Next.js 14 (App Router)
- **Styling:** Tailwind CSS
- **Deployment:** Local → Vercel (future)

### Component Structure

| Component | Description |
|-----------|-------------|
| `Header` | Logo + ชื่อร้าน |
| `Hero` | รูปbanner + slogan |
| `MenuList` | รายการเมนู + ราคา |
| `MenuCard` | Card แซนวิชแต่ละชิ้น |
| `Gallery` | รูปภาพเมนู |
| `Contact` | ที่ตั้ง + เวลา + ปุ่ม LINE |
| `Footer` | Copyright |

### Key Features

1. **แสดงเมนู + ราคา** - รายการแซนวิชพร้อมราคา
2. **แสดงรูปภาพ** - ใช้ Next.js Image optimization
3. **LINE Button** - ลิงก์ไป LINE Official Account
4. **Responsive** - รองรับมือถือ/แท็บเล็ต/คอม
5. **SEO Ready** - Meta tags พร้อม

---

## 4. Data Structure

```typescript
interface MenuItem {
  id: string;
  name: string;
  nameEn: string;
  price: number;
  description: string;
  image: string;
}

interface ShopInfo {
  name: string;
  tagline: string;
  location: string;
  openTime: string;
  lineUrl: string;
}
```

---

## 5. Acceptance Criteria

- [ ] แสดงชื่อร้าน "หิววิช" ชัดเจน
- [ ] แสดงเมนูอย่างน้อย 3 รายการพร้อมราคา
- [ ] แสดงรูปภาพแซนวิช
- [ ] ปุ่ม LINE คลิกแล้วเปิด LINE
- [ ] แสดงที่ตั้ง + เวลาเปิด-ปิด
- [ ] เปิดบนมือถือได้สวย
- [ ] โหลดเร็ว (ใช้ static generation)
