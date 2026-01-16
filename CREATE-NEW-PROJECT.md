# ParentConnect - Fresh Project Setup Guide

## Agar ZIP File Extract Nahi Ho Rahe:

Yahan se fresh project download karke run karein:

### Method 1: GitHub Clone (Best)
```bash
git clone <repository-url>
cd parentconnect
bun install
bun run db:push
bun run dev
```

### Method 2: Manual Setup
```
1. New folder banao: "parentconnect"
2. Is folder mein ye structure banao:

parentconnect/
├── src/
│   ├── app/
│   │   ├── api/
│   │   ├── components/
│   │   └── page.tsx
├── prisma/
├── package.json
└── tsconfig.json
```
```

---

## VS Code Mein Open Karne Ke Liye:

1. **VS Code kholo**
2. **File → Open Folder** click karo
3. **parentconnect folder select karo**
4. **Select Folder** click karo

Ab left sidebar mein saare files dikhenge!
```

---

## Quick Start Commands:

```bash
cd parentconnect
bun install
bun run db:push
bun run dev
```

---

## Browser Mein:
```
http://localhost:3000
```
