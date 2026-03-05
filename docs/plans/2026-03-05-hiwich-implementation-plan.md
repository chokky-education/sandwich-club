# เว็บร้าน "หิววิช" Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** สร้างเว็บร้านแซนวิช single page แสดงเมนู + ราคา + รูปภาพ + ปุ่มสั่ง LINE

**Architecture:** Next.js 14 App Router ใช้ Tailwind CSS สำหรับ styling เป็น static site

**Tech Stack:** Next.js 14, Tailwind CSS, TypeScript

---

## Task 1: สร้าง Next.js Project

**Files:**
- Create: `package.json`
- Create: `next.config.js`
- Create: `tsconfig.json`
- Create: `tailwind.config.ts`
- Create: `postcss.config.js`
- Create: `app/layout.tsx`
- Create: `app/page.tsx`
- Create: `app/globals.css`

**Step 1: สร้าง Next.js project**

```bash
cd "/Users/chokkyeiei/Desktop/Projects-Dev/Build with Minimax"
npx create-next-app@latest hiwich --typescript --tailwind --eslint --app --src-dir=false --import-alias="@/*" --use-npm --no-turbopack
```

**Step 2: ตรวจสอบ project structure**

Run: `ls -la hiwich/`
Expected: เห็น folder app/, public/, package.json

**Step 3: Commit**

```bash
cd hiwich
git init
git add .
git commit -m "feat: scaffold Next.js project with Tailwind"
```

---

## Task 2: สร้าง Data และ Types

**Files:**
- Create: `app/data/menu.ts`

**Step 1: สร้างไฟล์ menu data**

```typescript
export interface MenuItem {
  id: string;
  name: string;
  nameEn: string;
  price: number;
  description: string;
}

export const menuItems: MenuItem[] = [
  {
    id: '1',
    name: 'ไข่มายอน',
    nameEn: 'Egg Mayonnaise',
    price: 45,
    description: 'ไข่ดาว + มายอนเนส สดใหม่',
  },
  {
    id: '2',
    name: 'แฮมชีส',
    nameEn: 'Ham & Cheese',
    price: 50,
    description: 'แฮมหมูย่าง + ชีสชี้',
  },
  {
    id: '3',
    name: 'ไก่ย่าง',
    nameEn: 'Grilled Chicken',
    price: 55,
    description: 'ไก่ย่างสไตล์ญี่ปุ่น',
  },
];

export const shopInfo = {
  name: 'หิววิช',
  tagline: 'แซนวิชหน้ามหาลัย',
  description: 'สด อร่อย ตรงเวลา',
  location: 'หน้ามหาวิทยาลัย',
  openTime: '11:00 - 14:00 น.',
  lineUrl: 'https://line.me/th/',
};
```

**Step 2: Commit**

```bash
git add app/data/menu.ts
git commit -m "feat: add menu data and types"
```

---

## Task 3: สร้าง Components

**Files:**
- Create: `app/components/Header.tsx`
- Create: `app/components/Hero.tsx`
- Create: `app/components/MenuCard.tsx`
- Create: `app/components/MenuList.tsx`
- Create: `app/components/Gallery.tsx`
- Create: `app/components/Contact.tsx`
- Create: `app/components/Footer.tsx`

**Step 1: สร้าง Header Component**

```tsx
export default function Header() {
  return (
    <header className="bg-white shadow-sm sticky top-0 z-50">
      <div className="max-w-4xl mx-auto px-4 py-4 flex items-center justify-between">
        <div className="flex items-center gap-2">
          <span className="text-2xl">🥪</span>
          <div>
            <h1 className="text-xl font-bold text-gray-800">หิววิช</h1>
            <p className="text-xs text-gray-500">Sandwich</p>
          </div>
        </div>
      </div>
    </header>
  );
}
```

**Step 2: สร้าง Hero Component**

```tsx
export default function Hero() {
  return (
    <section className="bg-gradient-to-br from-green-50 to-orange-50 py-12">
      <div className="max-w-4xl mx-auto px-4 text-center">
        <div className="text-6xl mb-4">🥪</div>
        <h2 className="text-3xl font-bold text-gray-800 mb-2">แซนวิชสดใหม่</h2>
        <p className="text-lg text-gray-600">สด อร่อย ตรงเวลา</p>
      </div>
    </section>
  );
}
```

**Step 3: สร้าง MenuCard Component**

```tsx
import { MenuItem } from '../data/menu';

interface MenuCardProps {
  item: MenuItem;
}

export default function MenuCard({ item }: MenuCardProps) {
  return (
    <div className="bg-white rounded-xl shadow-md overflow-hidden hover:shadow-lg transition-shadow">
      <div className="h-32 bg-green-100 flex items-center justify-center">
        <span className="text-5xl">🥪</span>
      </div>
      <div className="p-4">
        <div className="flex justify-between items-start mb-2">
          <h3 className="font-bold text-gray-800">{item.name}</h3>
          <span className="text-green-600 font-bold">{item.price}฿</span>
        </div>
        <p className="text-sm text-gray-500">{item.nameEn}</p>
        <p className="text-sm text-gray-600 mt-1">{item.description}</p>
      </div>
    </div>
  );
}
```

**Step 4: สร้าง MenuList Component**

```tsx
import { menuItems } from '../data/menu';
import MenuCard from './MenuCard';

export default function MenuList() {
  return (
    <section className="py-8 bg-gray-50">
      <div className="max-w-4xl mx-auto px-4">
        <h2 className="text-2xl font-bold text-gray-800 mb-6 text-center">📋 เมนูและราคา</h2>
        <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-4">
          {menuItems.map((item) => (
            <MenuCard key={item.id} item={item} />
          ))}
        </div>
      </div>
    </section>
  );
}
```

**Step 5: สร้าง Gallery Component**

```tsx
export default function Gallery() {
  const images = [1, 2, 3];
  return (
    <section className="py-8">
      <div className="max-w-4xl mx-auto px-4">
        <h2 className="text-2xl font-bold text-gray-800 mb-6 text-center">📸 รูปภาพ</h2>
        <div className="grid grid-cols-3 gap-2">
          {images.map((i) => (
            <div key={i} className="aspect-square bg-green-100 rounded-lg flex items-center justify-center">
              <span className="text-4xl">🥪</span>
            </div>
          ))}
        </div>
      </div>
    </section>
  );
}
```

**Step 6: สร้าง Contact Component**

```tsx
import { shopInfo } from '../data/menu';

export default function Contact() {
  return (
    <section className="py-8 bg-green-600 text-white">
      <div className="max-w-4xl mx-auto px-4 text-center">
        <h2 className="text-2xl font-bold mb-6">📱 สั่งซื้อ</h2>
        <div className="mb-6 space-y-2">
          <p className="text-lg">📍 {shopInfo.location}</p>
          <p className="text-lg">🕐 {shopInfo.openTime}</p>
        </div>
        <a
          href={shopInfo.lineUrl}
          target="_blank"
          rel="noopener noreferrer"
          className="inline-block bg-white text-green-600 font-bold py-3 px-8 rounded-full hover:bg-green-50 transition-colors"
        >
          📱 สั่งผ่าน LINE
        </a>
      </div>
    </section>
  );
}
```

**Step 7: สร้าง Footer Component**

```tsx
export default function Footer() {
  const year = new Date().getFullYear();
  return (
    <footer className="bg-gray-800 text-white py-6">
      <div className="max-w-4xl mx-auto px-4 text-center">
        <p>© {year} หิววิช Sandwich</p>
        <p className="text-sm text-gray-400 mt-1">แซนวิชหน้ามหาลัย</p>
      </div>
    </footer>
  );
}
```

**Step 8: Commit**

```bash
git add app/components/
git commit -m "feat: add all components"
```

---

## Task 4: ประกอบหน้าเว็บ

**Files:**
- Modify: `app/page.tsx`

**Step 1: แก้ไข page.tsx**

```tsx
import Header from './components/Header';
import Hero from './components/Hero';
import MenuList from './components/MenuList';
import Gallery from './components/Gallery';
import Contact from './components/Contact';
import Footer from './components/Footer';

export default function Home() {
  return (
    <main className="min-h-screen bg-white">
      <Header />
      <Hero />
      <MenuList />
      <Gallery />
      <Contact />
      <Footer />
    </main>
  );
}
```

**Step 2: Commit**

```bash
git add app/page.tsx
git commit -m "feat: assemble page with all components"
```

---

## Task 5: ทดสอบ Local Server

**Step 1: รัน dev server**

```bash
npm run dev
```

**Step 2: เปิด browser ตรวจสอบ**

Open: http://localhost:3000

**Step 3: ตรวจสอบว่า:**
- [ ] แสดงชื่อ "หิววิช"
- [ ] แสดงเมนู 3 รายการ + ราคา
- [ ] มีปุ่ม LINE
- [ ] Responsive บน mobile

**Step 4: Commit**

```bash
git add .
git commit -m "feat: complete website with all features"
```

---

## Task 6: Cleanup และ Final Commit

**Step 1: ปิด dev server**

Press: `Ctrl + C`

**Step 2: Final commit**

```bash
git status
git log --oneline
```

**Step 3: เสร็จสิ้น!**

---

## Summary

| Task | Description | Files |
|------|-------------|-------|
| 1 | Scaffold Next.js | package.json, app/*, config files |
| 2 | Menu Data | app/data/menu.ts |
| 3 | Components | 7 components in app/components/ |
| 4 | Assemble Page | app/page.tsx |
| 5 | Test | Run dev server, verify |
| 6 | Finalize | Git commit |
