# Project 4: Next.js SF Migration UI

## 🎯 Objective
Build a Next.js application that displays Salesforce data for migration review.

## Skills Practiced
- Next.js 14+ (App Router)
- TypeScript
- API route integration
- SF REST API connection

## 📋 Step-by-Step Guide

### Step 1: Initialize Project
```bash
npx create-next-app@latest sf-migration-ui --typescript
cd sf-migration-ui
```

### Step 2: Create Types
```typescript
// types/salesforce.ts
export interface SFObject {
    Id: string;
    Name: string;
    [key: string]: any;
}

export interface SFCustomField {
    name: string;
    type: string;
    label: string;
    required: boolean;
}
```

### Step 3: Fetch SF Objects (API Route)
```typescript
// app/api/sf/objects/route.ts
import { NextResponse } from 'next/server';

export async function GET() {
    const response = await fetch(
        'https://your-instance.salesforce.com/services/data/v59.0/sobjects/',
        {
            headers: {
                'Authorization': `Bearer ${process.env.SF_TOKEN}`,
                'Content-Type': 'application/json'
            }
        }
    );
    
    const data = await response.json();
    return NextResponse.json(data);
}
```

### Step 4: Display Objects (Server Component)
```typescript
// app/objects/page.tsx
async function getSFObjects() {
    const res = await fetch(`${process.env.NEXT_PUBLIC_API_URL}/api/sf/objects`);
    return res.json();
}

export default async function ObjectsPage() {
    const objects = await getSFObjects();
    
    return (
        <div className="p-8">
            <h1 className="text-2xl font-bold">Salesforce Objects</h1>
            <ul>
                {objects.map((obj: any) => (
                    <li key={obj.name}>{obj.name}</li>
                ))}
            </ul>
        </div>
    );
}
```

## 🔗 Resources
- [Next.js Docs](https://nextjs.org/docs)
- [Salesforce REST API](https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/)

## ✅ Checklist
- [ ] Next.js project created
- [ ] SF connection configured
- [ ] Objects displayed
- [ ] Migration mapping UI added

---

*Priority: 🔴 High | Est. Time: 3-4 hours*