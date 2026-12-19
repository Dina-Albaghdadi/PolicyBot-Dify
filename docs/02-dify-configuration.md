# Part 2 — Dify Configuration

## 1. Knowledge Base

**Name:** _(اسم الـ Knowledge في Dify)_
**Files uploaded:** `westminster-it-password-policy-v1.4.txt` (23 chunks) و `westminster-it-acceptable-use-policy-v4.4.txt` (~88 chunks). شكل الملفات وسبب اختياره في [01-knowledge-sources.md](01-knowledge-sources.md) §4.

| Setting | Value | Why |
|---|---|---|
| Chunk mode | General | البنود قصيرة ومستقلة، وكل بند يحمل سياقه (اسم الوثيقة + رقم البند + القسم)، فلا حاجة إلى Parent-child لاسترجاع سياق أكبر |
| Delimiter | `\n\n` | الملف مكتوب بحيث يفصل سطر فارغ بين كل بند والآخر، فيقع التقسيم عند حدود البنود |
| Maximum chunk length | 1000 | الـ Preview أظهر أن Dify لا يدمج الفقرات، فحدود المقطع يحددها شكل الملف (بند واحد = مقطع واحد). القيمة حدّ أعلى فقط حتى لا يُقطع أطول بند (~750 حرفًا، S1 §2.24.14) |
| Chunk overlap | 50 | يؤثر فقط إذا قُطع بند، وهذا لا يحدث مع الإعداد الحالي |
| Replace consecutive spaces, newlines and tabs | ✅ | تنظيف |
| Delete all URLs and email addresses | ❌ | رابط Service Desk (S1 §2.9، §9.4) وإيميل `GenAI@westminster.ac.uk` (S1 §3.5) جزء من الإجابة الصحيحة |
| Index method | Economical (Inverted Index) | بتوجيه المهندسة في المحاضرة: حساب Sandbox (180 credits)، وHigh Quality يستهلك توكنز للـ embedding |
| Top K | 4 | كل مقطع بند واحد قصير، فـ4 مقاطع سياق صغير. بعض الأسئلة تحتاج أكثر من بند (S1 §2.10 + عناصر S2 §2.1)، و4 تعطي هامشًا لضجيج البحث بالكلمات. القيمة تُراجَع بالأدلة في Part 3 |

### Implications of Economical indexing
- الاسترجاع يعتمد على **تطابق الكلمات الحرفي** (10 كلمات مفتاحية لكل مقطع)، وليس على المعنى.
- **المرادفات ستفشل على الأرجح:** سؤال بكلمة "change" عن قاعدة مكتوبة بـ "expire".
- **الأسئلة بالعربية لن تطابق** وثائق إنجليزية. لذلك أسئلة الاختبار بالإنجليزية، مع سؤال عربي واحد لإثبات هذا القيد.
- هذا سبب إضافي لجعل كل بند مقطعًا مستقلًا: كل بند يحصل على كلماته المفتاحية الخاصة.

### Chunking iterations
| Version | Result in Preview | Decision |
|---|---|---|
| v1 (`.md`) | 30 chunks لسياسة كلمات المرور، عناوين كمقاطع مستقلة، بنود بلا اسم وثيقة، `**` ظاهرة | مرفوض (Q10) |
| v2 (`.txt`) | 23 chunks، كل مقطع = بند كامل يبدأ بـ `IT Password Policy §x.y (Section …)` | معتمد |

Evidence: [chunking-v1-problem](../screenshots/chunking-v1-problem.png) و [chunking-v2-fixed](../screenshots/chunking-v2-fixed.png)

### Final configuration (after the evaluation, Part 5)
| Setting | Start | Final | Reason |
|---|---|---|---|
| Index method | Economical | **High Quality** | I5: keyword matching failed on case, plurals, synonyms and Arabic |
| Embedding model | — | **gemini-embedding-001** (own Gemini key) | `text-embedding-3-small` could not be built: hosted OpenAI credits ran out |
| Retrieval | Inverted index | **Hybrid Search**, Weighted Score 0.7 semantic / 0.3 keyword, no rerank, threshold off | I5 |
| Top K | 4 | **8** | I4 |
| Password Policy chunks | 23 | **19** | I6: §2.1 lead-in merged with its four requirement items into one chunk |

## 2. Application
- App type:
- LLM:
- Citations:

### System Prompt
```
```
