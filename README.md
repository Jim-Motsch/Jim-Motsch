# Jimmy Motsch

**Computer Science at Illinois State University** · Graduating May 2027

I’m looking for new grad software engineering and forward deployed engineering roles in the Chicago area. I’m especially interested in backend systems and applied AI.

## Two ways to search a school’s device inventory

While supporting a school district’s IT team, I saw how a slow device lookup could interrupt a repair. I built one tool to look up a single device by tag and another to find groups of devices using plain English.

### [AI Inventory Search](https://github.com/Jim-Motsch/ai-inventory-search)

> Which iPads did Lincoln Elementary buy from 2022 through 2024?

Claude extracts the model, location and year range. Zod checks the structure of those filters, and my TypeScript code builds the PostgreSQL query with Prisma. In the sample inventory, this search returns one device, a 10th-generation iPad purchased in 2024.

[Search logic](https://github.com/Jim-Motsch/ai-inventory-search/blob/main/app/api/ai-search/route.ts) · [Sample inventory](https://github.com/Jim-Motsch/ai-inventory-search/blob/main/prisma/seed.ts)

### [Asset Lookup](https://github.com/Jim-Motsch/asset-lookup)

> I have the asset tag. Which device is this?

I built a Next.js app that uses the asset tag as the PostgreSQL primary key. A technician can enter the tag and see the device model, purchase year and assigned name. I demonstrated the app to IT management as a faster alternative to the existing Google Apps Script workflow.

[Next.js app](https://github.com/Jim-Motsch/asset-lookup/tree/main/asset-lookup-next) · [Lookup API](https://github.com/Jim-Motsch/asset-lookup/blob/main/asset-lookup-next/app/api/lookup/route.ts) · [Database schema](https://github.com/Jim-Motsch/asset-lookup/blob/main/asset-lookup-next/prisma/schema.prisma)
