# المعمارية (نظرة عامة للتقييم)

```
Streamlit UI (app.py + ui/views/*)
        │  يستدعي مباشرة (نفس العملية)
        ▼
Services (lead_service, outreach_service, export_service, ai_service)
        │
        ├── Pipeline (cleaner → deduplicator → scorer)
        ├── Database (repository → SQLite/WAL)
        └── Integrations (maps / overpass / wikidata / whatsapp / instagram / facebook / email)

FastAPI (api/main.py) ── نفس الخدمات والـ Repository ── JWT + RBAC + WebSocket
```

لا توجد طبقة شبكة بين الواجهة والمنطق: الواجهة تستدعي الخدمات في نفس العملية. الـ API طبقة رقيقة ثانية فوق نفس الطبقات (للأتمتة الخارجية)، مربوطة بـ localhost افتراضيًا.

## الوحدات

| المجلد | المسؤولية |
|---|---|
| `config/` | إعدادات + ثوابت (حالات، قوالب، أوزان تقييم، بيانات دول) |
| `core/` | أمان (Argon2id / JWT / Fernet / RBAC)، إدارة مستخدمين، مهام خلفية قابلة للإلغاء |
| `database/` | SQLite بوضع WAL، معاملات ذرية، نسخ احتياطي عبر Online Backup API، ترحيلات آمنة |
| `pipeline/` | تنظيف وتطبيع هواتف، كشف تكرار خماسي المستويات + دمج، تقييم 0–100 |
| `services/` | حفظ/دمج/تصنيف العملاء، إدارة التواصل وقوالب الرسائل، تصدير، تصنيف TF-IDF محلي |
| `integrations/` | خرائط جوجل الحي، Overpass، Wikidata، واتساب، إنستجرام، Facebook (Meta OAuth الرسمي)، بريد SMTP/IMAP |
| `api/` | REST + WebSocket: مصادقة، عملاء، اكتشاف، مهام، بريد، مقاييس، إشعارات، نسخ احتياطي |

## قرارات تصميمية

- **SQLite + WAL**: مناسبة لجهاز واحد، معاملات قوية، نسخ متسقة بلا قفل. غير مناسبة متعددة المستأجرين (لا فصل بيانات) — انظر KNOWN_LIMITATIONS.
- **لا مفاتيح مدفوعة**: الاكتشاف المجاني (خرائط عبر المتصفح، OSM، Wikidata)، وتصنيف محلي TF-IDF بدل LLM خارجي.
- **التواصل مُشرَف عليه**: منع DO_NOT_CONTACT وNOT_VERIFIED على مستوى الخدمة، تسجيل كل تفاعل، فواصل زمنية بشرية وحدود يومية.

## الأمان (ملخص)

Argon2id لكلمات المرور، JWT ‏24 ساعة مع RBAC، Fernet لكلمات SMTP، حدود معدل على الدخول، أسرار مولّدة محليًا في مجلد البيانات فقط (لا في الكود)، والـ API على localhost افتراضيًا. لا توجد أي كلمات مرور افتراضية.
