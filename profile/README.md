# repository-prodi-si

---

## Team GGS/4KA01

| No  | Nama                            | NPM      | Role                     |
| --- | ------------------------------- | ---------| ------------------------ |
| 1   | Ariel Davis Suntoro             | 10123176 | Project Manager          |
| 2   | Abiyyu Rasyiq Muhadzzib         | 10123021 | Programmer               |
| 3   | Liana Liman                     | 10123609 | System Designer          |
| 4   | Aninda Puspita Wandari          | 10123159 | System Analyst           |
| 5   | Laurensita Augustine            | 10123606 | Tester                   |
| 6   | Alysia Shafa Naura              | 10123130 | Technical Writer         |
| 7   | Muhammad Rakan Abiyyu Nasrulloh | 10123880 | Programmer               |


---

## Technical Components

Monorepo dengan arsitektur **Feature-Driven** yang memisahkan `backend/` (Express + TypeScript + PostgreSQL) dan `frontend/` (Next.js App Router + TypeScript + Tailwind CSS).

### Frontend
```text
frontend/
├── public/
│   └── images/
│       ├── logo-gunadarma.png             
│       └── hero-editorial-riso.jpg         
│
├── src/
│   ├── proxy.ts                            
│   ├── app/                                
│   │   ├── (public)/                       
│   │   ├── admin/                          
│   │   ├── api/
│   │   │   ├── admin/[...path]/route.ts    
│   │   │   └── session/                    
│   │   ├── login/                          
│   │   ├── globals.css                     
│   │   └── layout.tsx                      
│   ├── features/                           
│   │   ├── landing/                        
│   │   ├── catalog/                        
│   │   ├── dashboard/                      
│   │   ├── title-check/                    
│   │   ├── e-catalog/                      
│   │   ├── auth/                           
│   │   ├── admin-karya/                    
│   │   ├── admin-label/                    
│   │   └── admin-poster/                   
│   └── shared/                             
│       ├── components/
│       │   ├── chart/                      
│       │   ├── layout/                     
│       │   └── ui/                         
│       ├── config/                         
│       ├── lib/                            
│       └── types/                          
```
---

### Backend
```text
backend/
├── scripts/
│   └── convert-poster-pdf.py             
├── src/
│   ├── config/
│   │   ├── db.ts                         
│   │   └── env.ts                        
│   ├── db/
│   │   ├── migrations/
│   │   │   ├── 001_schema.sql            
│   │   │   └── 002_hybrid_poster_skripsi.sql 
│   │   ├── migrate.ts                    
│   │   ├── seed-master.ts                
│   │   ├── seed-admin.ts                 
│   │   ├── seed-demo-posters.ts          
│   │   ├── migrate-posters-to-supabase.ts 
│   │   └── import-dataset.ts             
│   ├── features/
│   │   ├── admin-dashboard/              
│   │   ├── admin-karya/                  
│   │   ├── admin-label/                  
│   │   ├── admin-poster/                 
│   │   ├── auth/                         
│   │   ├── catalog/                      
│   │   ├── dashboard/                    
│   │   ├── e-catalog/                    
│   │   └── title-check/                  
│   ├── middlewares/
│   │   ├── auth.middleware.ts            
│   │   ├── error.middleware.ts           
│   │   ├── rate-limit.middleware.ts      
│   │   └── upload.middleware.ts          
│   ├── utils/
│   │   ├── app-error.ts                  
│   │   ├── image-optimizer.ts            
│   │   ├── memory-cache.ts               
│   │   ├── poster-storage.ts             
│   │   └── query-validation.ts           
│   └── server.ts                         
├── uploads/
│   └── posters/                          
├── .env.example                          
├── package.json                          
└── tsconfig.json                         
```
---

### Testing

---
