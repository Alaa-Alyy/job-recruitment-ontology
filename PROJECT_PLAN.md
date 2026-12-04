# Job Recruitment Ontology - خطة عمل الفريق

مشروع Knowledge Base Management النهائي (Project 16: Job Recruitment Ontology).
الفريق: 4 أشخاص. الأداة: Protégé Desktop مع HermiT Reasoner.

---

## 1. المطلوب تسليمه

| التسليم | الوصف |
|---|---|
| `recruitment.owl` | ملف واحد بصيغة RDF/XML |
| `report.pdf` | تقرير من 3 إلى 5 صفحات: class hierarchy، قائمة الـ properties، الـ individuals، الـ restrictions، صور DL Query، استعلامات SPARQL ونتايجها، والـ visualization |

---

## 2. الـ Rubric (10 درجات)

| # | المكوّن | الحد الأدنى المطلوب | الدليل في التقرير | الدرجة |
|---|---|---|---|---|
| 1 | Classes | 7 classes على الأقل مع subclasses، وhierarchy منطقي، وdisjointness | Screenshot للـ class hierarchy | 1 |
| 2 | Object Properties | 5 على الأقل، لكل واحدة domain و range، وinverse pair واحد على الأقل | Property tree + list | 1 |
| 3 | Data Properties | 10 على الأقل، لكل واحدة domain و datatype range | Property list بالـ ranges | 1 |
| 4 | Individuals | 10 على الأقل، كل واحد ليه type و property assertions | Individuals list | 1 |
| 5 | Restrictions | 3 على الأقل (some / only / min / max / exactly) أو defined classes | Class descriptions | 1 |
| 6 | Reasoner + DL Query | HermiT يدي consistent، و2 DL Queries على الأقل، واحدة منهم نتيجتها inferred | Screenshots | 1 |
| 7 | SPARQL | 2 queries على الأقل بيرجعوا نتايج، واحدة منهم فيها FILTER أو aggregate | نص الـ query + النتايج | 2 |
| 8 | Property Characteristics | واحدة Functional، وواحدة Transitive، وواحدة Symmetric على الأقل، وكل واحدة متوضح استخدامها | Characteristics + مثال | 1 |
| 9 | Visualization | OntoGraf أو VOWL بيظهر classes و properties و individuals | Screenshot | 1 |

أخطاء شائعة (من ملف المشروع):
- لازم تحطوا domain و range لكل property.
- الـ Transitive property ماينفعش تبقى Functional، وماينفعش تتحط في cardinality restriction (min / max / exactly).
- كل individual لازم يبقى ليه class و property assertions.
- لازم تشغلوا الـ reasoner وتورّوا النتيجة الـ inferred، مش بس تعلّموا على الـ characteristic.
- استخدموا datatypes صح (`xsd:integer`، `xsd:decimal`، `xsd:date`)، لأن الـ FILTER بيعتمد عليها.

---

## 3. تصميم الـ Ontology (عقد الأسماء)

الجزء ده هو المرجع اللي الكل بيلتزم بيه. الأسماء لازم تتكتب بالظبط زي ما هي هنا عشان شغل كل واحد يركب على شغل اللي قبله.

**Ontology IRI:** `http://www.semanticweb.org/recruitment`
(لو Protégé حط IRI تاني، اعتمدوه وعدّلوا الـ PREFIX في كل استعلامات SPARQL.)

### 3.1 Classes

```
Thing
├── Person
│   ├── Candidate
│   └── Recruiter
├── Company
├── Job
├── Skill
│   ├── TechnicalSkill
│   └── SoftSkill
├── Application
├── Interview
├── ExperiencedCandidate   (defined class)
└── HighPayingJob          (defined class)
```

Disjoint classes:
- `Candidate` و `Recruiter`
- `TechnicalSkill` و `SoftSkill`
- `Person`، `Company`، `Job`، `Skill`، `Application`، `Interview` (كلهم disjoint مع بعض)

### 3.2 Object Properties

| Property | Domain | Range | Inverse | Characteristics |
|---|---|---|---|---|
| `hasSkill` | Candidate | Skill | `isSkillOf` | فيها property chain (شوف تحت) |
| `requiresSkill` | Job | Skill | - | - |
| `postedBy` | Job | Company | `hasPosted` | Functional |
| `submitted` | Candidate | Application | `submittedBy` | - |
| `forJob` | Application | Job | - | Functional |
| `hasInterview` | Application | Interview | - | - |
| `conductedBy` | Interview | Recruiter | - | - |
| `worksFor` | Recruiter | Company | - | - |
| `isSubSkillOf` | Skill | Skill | - | **Transitive** |
| `isColleagueOf` | Person | Person | - | **Symmetric** |

**Property chain (أهم حاجة في المشروع):**
على `hasSkill` تحت SubProperty Of (Chains) اكتبوا:

```
hasSkill o isSubSkillOf
```

يعني: لو Candidate عنده Skill، والـ Skill دي sub-skill من Skill تانية، يبقى الـ Candidate عنده الـ Skill التانية كمان.
`isSubSkillOf` كـ Transitive لوحدها **مش كفاية** إن الـ reasoner يستنتج إن Ahmed بيعرف Programming. الـ chain هي اللي بتربط الاتنين.

تنبيه: بسبب الـ chain والـ Transitive، الـ properties `hasSkill` و `isSkillOf` و `isSubSkillOf` بقت non-simple، يعني **ممنوع** تتحط في min أو max أو exactly. استخدموا `some` معاها بس.

### 3.3 Data Properties

| Property | Domain | Range | Characteristics |
|---|---|---|---|
| `fullName` | Person | xsd:string | - |
| `email` | Person | xsd:string | - |
| `nationalID` | Person | xsd:string | **Functional** |
| `age` | Person | xsd:integer | Functional |
| `yearsOfExperience` | Candidate | xsd:integer | Functional |
| `companyName` | Company | xsd:string | - |
| `industry` | Company | xsd:string | - |
| `jobTitle` | Job | xsd:string | - |
| `salary` | Job | xsd:decimal | Functional |
| `city` | Job | xsd:string | - |
| `jobType` | Job | xsd:string | - |
| `postedDate` | Job | xsd:date | - |
| `skillName` | Skill | xsd:string | - |
| `applicationDate` | Application | xsd:date | - |
| `status` | Application | xsd:string | - |
| `interviewDate` | Interview | xsd:date | - |
| `score` | Interview | xsd:decimal | - |

المجموع 17 (المطلوب 10).

### 3.4 Restrictions و Defined Classes

| Class | النوع | Expression |
|---|---|---|
| Candidate | SubClass Of | `hasSkill some Skill` |
| Job | SubClass Of | `requiresSkill some Skill` |
| Job | SubClass Of | `postedBy exactly 1 Company` |
| Application | SubClass Of | `forJob exactly 1 Job` |
| Interview | SubClass Of | `conductedBy some Recruiter` |
| ExperiencedCandidate | Equivalent To | `Candidate and (yearsOfExperience some xsd:integer[>= 5])` |
| HighPayingJob | Equivalent To | `Job and (salary some xsd:decimal[>= 30000])` |

### 3.5 Individuals (26 individual)

**Skills**

| Individual | Type | Assertions |
|---|---|---|
| Programming | TechnicalSkill | skillName "Programming" |
| Python | TechnicalSkill | skillName "Python"، isSubSkillOf Programming |
| Django | TechnicalSkill | skillName "Django"، isSubSkillOf Python |
| Java | TechnicalSkill | skillName "Java"، isSubSkillOf Programming |
| MachineLearning | TechnicalSkill | skillName "Machine Learning" |
| Communication | SoftSkill | skillName "Communication" |
| Leadership | SoftSkill | skillName "Leadership" |

**Companies**

| Individual | Type | Assertions |
|---|---|---|
| NileTech | Company | companyName "NileTech"، industry "Software" |
| DeltaSoft | Company | companyName "DeltaSoft"، industry "Software" |
| CairoData | Company | companyName "CairoData"، industry "Data Analytics" |

**Recruiters**

| Individual | Type | Assertions |
|---|---|---|
| Mona_Adel | Recruiter | fullName، email، nationalID، worksFor NileTech |
| Karim_Samir | Recruiter | fullName، email، nationalID، worksFor DeltaSoft |

**Candidates**

| Individual | Type | Assertions |
|---|---|---|
| Ahmed_Hassan | Candidate | fullName، email، nationalID، age 29، yearsOfExperience 6، hasSkill Django، hasSkill Communication، isColleagueOf Sara_Ali، submitted App_01 |
| Sara_Ali | Candidate | fullName، email، nationalID، age 25، yearsOfExperience 3، hasSkill Python، hasSkill MachineLearning، submitted App_02، submitted App_04 |
| Omar_Khaled | Candidate | fullName، email، nationalID، age 33، yearsOfExperience 8، hasSkill Java، hasSkill Leadership، submitted App_03 |
| Laila_Mostafa | Candidate | fullName، email، nationalID، age 22، yearsOfExperience 1، hasSkill Communication |

**Jobs**

| Individual | Type | Assertions |
|---|---|---|
| Job_BackendDev | Job | jobTitle "Backend Developer"، salary 35000، city "Cairo"، jobType "Full-time"، postedDate، postedBy NileTech، requiresSkill Python |
| Job_DataScientist | Job | jobTitle "Data Scientist"، salary 40000، city "Giza"، jobType "Full-time"، postedDate، postedBy CairoData، requiresSkill MachineLearning |
| Job_JavaDev | Job | jobTitle "Java Developer"، salary 28000، city "Alexandria"، jobType "Full-time"، postedDate، postedBy DeltaSoft، requiresSkill Java |
| Job_SupportAgent | Job | jobTitle "Support Agent"، salary 12000، city "Cairo"، jobType "Part-time"، postedDate، postedBy DeltaSoft، requiresSkill Communication |

**Applications**

| Individual | Type | Assertions |
|---|---|---|
| App_01 | Application | forJob Job_BackendDev، applicationDate، status "Interviewed"، hasInterview Int_01 |
| App_02 | Application | forJob Job_DataScientist، applicationDate، status "Pending" |
| App_03 | Application | forJob Job_JavaDev، applicationDate، status "Interviewed"، hasInterview Int_02 |
| App_04 | Application | forJob Job_BackendDev، applicationDate، status "Pending" |

**Interviews**

| Individual | Type | Assertions |
|---|---|---|
| Int_01 | Interview | interviewDate، score 8.5، conductedBy Mona_Adel |
| Int_02 | Interview | interviewDate، score 7.0، conductedBy Karim_Samir |

مهم: لما تدخلوا salary اختاروا النوع `xsd:decimal`، ولـ age و yearsOfExperience اختاروا `xsd:integer`، وللتواريخ `xsd:date` (بالشكل `2026-11-15`).

### 3.6 النتايج المتوقعة بعد تشغيل HermiT

| السؤال | النتيجة المتوقعة | السبب |
|---|---|---|
| `Candidate and hasSkill value Programming` | Ahmed_Hassan، Sara_Ali، Omar_Khaled | inferred من الـ chain و Transitive (Ahmed: Django ثم Python ثم Programming) |
| `isSubSkillOf value Programming` | Python، Java، Django | Django inferred بسبب Transitive |
| `ExperiencedCandidate` | Ahmed_Hassan، Omar_Khaled | defined class، الـ reasoner صنّفهم لوحده |
| `HighPayingJob` | Job_BackendDev، Job_DataScientist | defined class |
| `isColleagueOf value Ahmed_Hassan` | Sara_Ali | inferred بسبب Symmetric |

---

## 4. توزيع الأدوار

المبدأ: **كل شخص بيخلّص شغله كله مرة واحدة قبل ما يسلّم الملف للي بعده، ومش بيرجعله تاني.** يعني شغل كل شخص بيشمل الـ screenshots والفقرة بتاعته في التقرير.

الترتيب اتعمل بحيث كل شخص يلاقي كل اللي محتاجه جاهز:
- الـ restrictions محتاجة الـ object properties، فـ شخص 1 بيعمل الـ classes والـ object properties مع بعض.
- الـ defined classes محتاجة الـ data properties (`yearsOfExperience` و `salary`)، فـ شخص 2 بيعمل الـ data properties والـ restrictions مع بعض.
- الـ characteristics لازم يتوضح استخدامها بالبيانات، فـ شخص 3 بيعملها مع الـ individuals.
- الـ reasoner والـ queries والـ visualization محتاجين الملف كامل، فـ شخص 4 بيعملهم في الآخر.

| الترتيب | الشخص | الدور | الـ Rubric | شغل إضافي | الوقت التقريبي |
|---|---|---|---|---|---|
| 1 | شخص 1 | Schema Architect | #1 Classes، #2 Object Properties | GitHub repo، قالب التقرير | 4 ساعات |
| 2 | شخص 2 | Constraints Engineer | #3 Data Properties، #5 Restrictions | شيت بيانات الـ individuals | 4 ساعات |
| 3 | شخص 3 | Knowledge Engineer | #4 Individuals، #8 Characteristics، SPARQL Query 1 | - | 4.5 ساعة |
| 4 | شخص 4 | Reasoning and Delivery Lead | #6 Reasoner + DL Query، SPARQL Query 2، #9 Visualization | تجميع التقرير والتسليم | 4.5 ساعة |

درجتين الـ SPARQL (#7) متقسمين على شخص 3 وشخص 4. ده بيخلّي كل واحد عنده حوالي درجتين ونص.

---

## 5. تسلسل التسليم

```
شخص 1  ──>  شخص 2  ──>  شخص 3  ──>  شخص 4  ──>  التسليم
 v1.owl      v2.owl      v3.owl      recruitment.owl + report.pdf
```

مع كل تسليم بينتقل 3 حاجات مع بعض:
1. ملف الـ .owl بالإصدار الجديد
2. ملف التقرير (Google Doc واحد بيكمله كل واحد)
3. فولدر الـ screenshots

**شرط التسليم (Handover check):** قبل ما أي شخص يسلّم لازم يتأكد من التلات حاجات دي:
- HermiT بيقول consistent ومفيش classes حمرا.
- كل حاجة في الجزء بتاعه في القسم 3 موجودة بنفس الأسماء بالظبط.
- الـ screenshots والفقرة بتاعته في التقرير خلصانين.

لو الشخص اللي بعده لقى مشكلة في جزء قبله، يصلّحها هو بنفسه حسب القسم 3 ويكتبها في رسالة الجروب. الملف مابيرجعش لورا.

**أثناء الانتظار:** اللي لسه دوره ماجاش يسطّب Protégé، ويقرا الجزء بتاعه في القسم 3 و 6، ويتدرّب على نسخة تجريبية. مايعدّلش في ملف الفريق.

---

## 6. تفاصيل كل شخص

### شخص 1: Schema Architect

**المسؤولية:** #1 Classes، #2 Object Properties. وكمان بيجهّز الـ GitHub repo وقالب التقرير.

**Input:**
- ملف المشروع (PDF)
- القسم 3.1 و 3.2 من الخطة دي

**المهام:**
1. يعمل GitHub repository باسم `job-recruitment-ontology` بالهيكل اللي في القسم 9، ويضيف الخطة دي فيه.
2. يعمل Google Doc للتقرير بالعناوين اللي في القسم 8 ويشاركه مع الفريق.
3. يفتح Protégé ويعمل ontology جديدة بالـ IRI المتفق عليه.
4. يضيف كل الـ classes اللي في القسم 3.1 بالـ hierarchy. الـ defined classes (`ExperiencedCandidate` و `HighPayingJob`) يعملها classes فاضية بس، وشخص 2 هيكمّلها.
5. يضيف الـ disjointness اللي في القسم 3.1.
6. يضيف كل الـ Object Properties اللي في القسم 3.2، ولكل واحدة domain و range.
7. يضيف الـ inverse pairs: `hasSkill`/`isSkillOf`، `postedBy`/`hasPosted`، `submitted`/`submittedBy`.
8. يضيف الـ property chain على `hasSkill`: تحت SubProperty Of (Chains) يكتب `hasSkill o isSubSkillOf`.
9. يسيب الـ checkboxes بتاعة Transitive و Symmetric و Functional فاضية، لأن دي شغل شخص 3.
10. يشغّل HermiT ويتأكد إنه consistent.
11. يحفظ بصيغة RDF/XML باسم `recruitment_v1.owl`.
12. ياخد الـ screenshots ويكتب الفقرات بتاعته في التقرير.

**Screenshots:**
- `01_class_hierarchy.png`: تاب Classes وكل الفروع مفتوحة
- `02_disjoint.png`: الـ Description بتاعة Candidate وفيها Disjoint With
- `03_object_properties.png`: شجرة الـ Object Properties
- `04_property_detail.png`: صفحة `hasSkill` وفيها الـ domain والـ range والـ inverse والـ chain

**Output (رايح لشخص 2):**

| الملف | الوصف |
|---|---|
| `recruitment_v1.owl` | الـ classes والـ object properties |
| الـ screenshots من 01 لـ 04 | في فولدر screenshots |
| التقرير | القسم 2 (Classes) والجزء الأول من القسم 3 (Object Properties) مكتوبين |
| GitHub repo link | للفريق كله |

**Dependency:** بيبدأ أول واحد، مستناش حد.

---

### شخص 2: Constraints Engineer

**المسؤولية:** #3 Data Properties، #5 Restrictions و Defined Classes. وكمان بيجهّز شيت بيانات الـ individuals لشخص 3.

**Input (من شخص 1):**
- `recruitment_v1.owl`
- التقرير وفيه أقسام شخص 1 مكتوبة
- القسم 3.3 و 3.4 و 3.5 من الخطة

**المهام:**
1. يضيف كل الـ Data Properties اللي في القسم 3.3، ولكل واحدة domain و datatype. ماينساش `nationalID` و `age` و `yearsOfExperience` و `salary`.
2. يضيف الـ restrictions اللي في القسم 3.4 على Candidate و Job و Application و Interview (في خانة SubClass Of).
3. يكمّل الـ defined classes في خانة Equivalent To:
   - `ExperiencedCandidate`: `Candidate and (yearsOfExperience some xsd:integer[>= 5])`
   - `HighPayingJob`: `Job and (salary some xsd:decimal[>= 30000])`
4. يتأكد إن مفيش restriction فيها min أو max أو exactly على `hasSkill` أو `isSkillOf` أو `isSubSkillOf`، لأن ده هيكسر OWL 2 DL.
5. يشغّل HermiT ويتأكد إنه consistent.
6. يحفظ باسم `recruitment_v2.owl`.
7. يعمل Google Sheet فيه بيانات كل الـ individuals اللي في القسم 3.5 بالقيم الكاملة: أسماء وإيميلات و nationalID وتواريخ بالشكل `2026-11-15`. ده بيوفّر وقت على شخص 3.
8. ياخد الـ screenshots ويكتب فقراته في التقرير.

**Screenshots:**
- `05_data_properties.png`: شجرة الـ Data Properties
- `06_data_property_detail.png`: صفحة `salary` وفيها الـ domain والـ range
- `07_restrictions_candidate.png`، `07_restrictions_job.png`، `07_restrictions_application.png`: الـ Description لكل class
- `08_defined_classes.png`: الـ Equivalent To بتاعة ExperiencedCandidate و HighPayingJob

**Output (رايح لشخص 3):**

| الملف | الوصف |
|---|---|
| `recruitment_v2.owl` | الـ schema كامل: classes و properties و restrictions |
| Google Sheet للـ individuals | كل القيم جاهزة للإدخال |
| الـ screenshots من 05 لـ 08 | في فولدر screenshots |
| التقرير | الجزء التاني من القسم 3 (Data Properties) والقسم 5 (Restrictions) مكتوبين |

**Dependency:** مستني شخص 1 يخلّص.

---

### شخص 3: Knowledge Engineer

**المسؤولية:** #4 Individuals، #8 Property Characteristics، و SPARQL Query 1 (نص درجات #7).

**Input (من شخص 2):**
- `recruitment_v2.owl`
- Google Sheet بيانات الـ individuals
- التقرير وفيه أقسام شخص 1 و 2 مكتوبة

**المهام:**
1. يعلّم على الـ characteristics:
   - `isSubSkillOf`: Transitive
   - `isColleagueOf`: Symmetric
   - Functional على: `nationalID`، `age`، `yearsOfExperience`، `salary`، `postedBy`، `forJob`
2. يضيف الـ 26 individual اللي في القسم 3.5 من الشيت، لكل واحد type وكل الـ assertions.
3. يتأكد من الـ datatypes: decimal للمرتبات والدرجات، و integer للأعمار والخبرة، و date للتواريخ.
4. يشغّل HermiT ويتأكد إنه consistent.
5. يعمل الإثباتات التلاتة للـ characteristics (الجدول اللي تحت).
6. يشغّل SPARQL Query 1 (القسم 7) من تاب SPARQL Query ويتأكد إن النتيجة مطابقة للمتوقع.
7. يحفظ باسم `recruitment_v3.owl`.
8. يحفظ نص الـ query في `queries/q1_candidates_by_skill.rq`.
9. ياخد الـ screenshots ويكتب فقراته في التقرير.

**إثبات الـ characteristics (مطلوب للدرجة #8):**

| Characteristic | الإثبات | Screenshot |
|---|---|---|
| Transitive (`isSubSkillOf`) | بعد تشغيل الـ reasoner، يفتح Django: هيلاقي `isSubSkillOf Programming` بخلفية صفرا (inferred) | `10a_transitive.png` |
| Symmetric (`isColleagueOf`) | يفتح Sara_Ali: هيلاقي `isColleagueOf Ahmed_Hassan` inferred، مع إنه مكتوب على Ahmed بس | `10b_symmetric.png` |
| Functional (`nationalID`) | يضيف مؤقتاً قيمة nationalID تانية لـ Ahmed ويشغّل الـ reasoner: هيقول inconsistent. ياخد screenshot وبعدين يمسح القيمة التانية ويتأكد إنه رجع consistent | `10c_functional.png` |

**Screenshots:**
- `09_individuals.png`: قائمة الـ individuals
- `09_individual_detail.png`: صفحة Ahmed_Hassan بكل الـ assertions
- `10a`، `10b`، `10c` اللي في الجدول
- `11_sparql_q1.png`: الـ query والنتيجة

**Output (رايح لشخص 4):**

| الملف | الوصف |
|---|---|
| `recruitment_v3.owl` | الـ ontology كاملة |
| `queries/q1_candidates_by_skill.rq` | نص الـ query |
| الـ screenshots من 09 لـ 11 | في فولدر screenshots |
| التقرير | القسم 4 (Individuals) والقسم 6 (Characteristics) وجزء Query 1 في القسم 8 مكتوبين |

**Dependency:** مستني شخص 2 يخلّص.

---

### شخص 4: Reasoning and Delivery Lead

**المسؤولية:** #6 Reasoner + DL Query، SPARQL Query 2 (نص درجات #7)، #9 Visualization، والتسليم النهائي.

**Input (من شخص 3):**
- `recruitment_v3.owl`
- كل الـ screenshots وملف الـ query
- التقرير وفيه أقسام شخص 1 و 2 و 3 مكتوبة

**المهام:**
1. يشغّل HermiT: من قايمة Reasoner يختار HermiT وبعدين Start reasoner. ياخد screenshot بيوضح إنه consistent.
2. يشغّل الـ DL Queries من تاب DL Query، ويعلّم على Instances:
   - Query A (نتيجة inferred): `Candidate and hasSkill value Programming`
   - Query B (defined class): `ExperiencedCandidate`
   - Query C: `HighPayingJob`
3. يقارن النتايج بالجدول في القسم 3.6. لو فيه اختلاف يصلّحه بنفسه حسب القسم 3 ويبلّغ الجروب.
4. يشغّل SPARQL Query 2 (القسم 7) ويحفظ النص في `queries/q2_high_salary_jobs.rq`. لو عنده وقت يعمل Query 3 كمان.
5. Visualization: من Window يختار Tabs وبعدين OntoGraf. يعرض الـ classes والـ individuals والعلاقات وياخد screenshot واضح (ممكن اتنين: واحد للـ classes وواحد للـ individuals).
6. يكتب القسم 1 (Introduction) والقسم 7 والقسم 9 وجزء Query 2 في التقرير.
7. يراجع التقرير كله (من 3 لـ 5 صفحات) ويصدّره PDF.
8. يحفظ النسخة النهائية باسم `recruitment.owl`.
9. يرفع كل حاجة على GitHub، ويكتب الـ README، ويسلّم.

**Screenshots:**
- `12_reasoner_consistent.png`
- `13_dl_query_a.png`، `13_dl_query_b.png`، `13_dl_query_c.png`
- `14_sparql_q2.png`
- `15_ontograf.png`

**Output (التسليم النهائي):**

| الملف | الوصف |
|---|---|
| `ontology/recruitment.owl` | ملف التسليم |
| `report/report.pdf` | التقرير النهائي |
| `queries/q2_high_salary_jobs.rq` | نص الـ query |
| GitHub repository كامل | مع README |

**Dependency:** مستني شخص 3 يخلّص.

---

## 7. استعلامات SPARQL

غيّروا الـ PREFIX لو الـ IRI بتاعكم مختلف.

**Query 1 (شخص 3): المرشحين اللي عندهم Python أو أي sub-skill منها**

```sparql
PREFIX :    <http://www.semanticweb.org/recruitment#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>

SELECT ?name ?skillName
WHERE {
  ?c rdf:type :Candidate ;
     :fullName ?name ;
     :hasSkill ?s .
  ?s :isSubSkillOf* :Python ;
     :skillName ?skillName .
}
ORDER BY ?name
```

النتيجة المتوقعة: Ahmed_Hassan (Django)، Sara_Ali (Python).
الـ `*` معناها: امشي على `isSubSkillOf` صفر مرة أو أكتر، فبتجيب Django كمان.

**Query 2 (شخص 4): الوظايف اللي مرتبها 20000 أو أكتر، من الأعلى للأقل (FILTER)**

```sparql
PREFIX :    <http://www.semanticweb.org/recruitment#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>

SELECT ?title ?company ?salary
WHERE {
  ?job rdf:type :Job ;
       :jobTitle ?title ;
       :salary ?salary ;
       :postedBy ?c .
  ?c :companyName ?company .
  FILTER (?salary >= 20000)
}
ORDER BY DESC(?salary)
```

النتيجة المتوقعة: Data Scientist (40000)، Backend Developer (35000)، Java Developer (28000).

**Query 3 (اختياري، شخص 4): عدد المتقدمين لكل وظيفة (aggregate)**

```sparql
PREFIX :    <http://www.semanticweb.org/recruitment#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>

SELECT ?title (COUNT(?app) AS ?applicants)
WHERE {
  ?app rdf:type :Application ;
       :forJob ?job .
  ?job :jobTitle ?title .
}
GROUP BY ?title
ORDER BY DESC(?applicants)
```

النتيجة المتوقعة: Backend Developer (2)، Data Scientist (1)، Java Developer (1).

---

## 8. هيكل التقرير (من 3 لـ 5 صفحات)

التقرير Google Doc واحد بينتقل مع الملف، وكل شخص بيكتب أقسامه قبل ما يسلّم.

| القسم | المحتوى | الكاتب |
|---|---|---|
| 1. Introduction | فقرة عن الفكرة وليه الـ skill hierarchy مهمة | شخص 4 |
| 2. Classes | Screenshot الـ hierarchy + الـ disjointness | شخص 1 |
| 3. Properties | Object properties (شخص 1) و Data properties (شخص 2) | شخص 1 و 2 |
| 4. Individuals | Screenshot القائمة + جدول ملخص | شخص 3 |
| 5. Restrictions | Class descriptions + الـ defined classes | شخص 2 |
| 6. Property Characteristics | الإثباتات التلاتة | شخص 3 |
| 7. Reasoner and DL Query | Consistent + الـ queries ونتايجها | شخص 4 |
| 8. SPARQL | Query 1 (شخص 3) و Query 2 (شخص 4) | شخص 3 و 4 |
| 9. Visualization | OntoGraf | شخص 4 |

---

## 9. هيكل الـ GitHub Repository

```
job-recruitment-ontology/
├── README.md
├── PROJECT_PLAN.md
├── ontology/
│   ├── recruitment_v1.owl
│   ├── recruitment_v2.owl
│   ├── recruitment_v3.owl
│   └── recruitment.owl
├── queries/
│   ├── q1_candidates_by_skill.rq
│   ├── q2_high_salary_jobs.rq
│   └── q3_applicants_per_job.rq
├── screenshots/
│   └── (من 01 لـ 15)
└── report/
    └── report.pdf
```

كل شخص يعمل commit لشغله لما يخلّص، مثلاً `stage 1: classes and object properties`. كده هيبقى واضح في التاريخ مين عمل إيه. لو GitHub صعب على حد، Google Drive يعمل نفس الشغل.

---

## 10. البرامج والأدوات

| الأداة | الاستخدام | مين بيستخدمها | المصدر |
|---|---|---|---|
| Protégé Desktop 5.6.x | بناء الـ ontology | الكل | protege.stanford.edu (مجاني، وفيه Java جواه) |
| HermiT Reasoner | الـ reasoning والتأكد من الـ consistency | الكل قبل التسليم، وشخص 4 للـ DL Query | جوة Protégé |
| DL Query tab | الاستعلامات بعد الـ reasoning | شخص 4 | جوة Protégé |
| SPARQL Query tab | استعلامات SPARQL | شخص 3 و 4 | جوة Protégé (Window ثم Tabs) |
| OntoGraf | الـ visualization | شخص 4 | جوة Protégé (Window ثم Tabs) |
| Google Sheets | بيانات الـ individuals | شخص 2 بيعمله، وشخص 3 بيستخدمه | مجاني |
| Google Docs | التقرير، وبعدين يتصدّر PDF | الكل، وشخص 4 بيجمّعه | مجاني |
| Git + GitHub | حفظ المشروع وتبادل الملفات | الكل، وشخص 1 بيعمل الـ repo | github.com |
| Google Drive | بديل لتبادل الملفات | الكل | مجاني |

---

## 11. Checklist قبل التسليم

- [ ] HermiT بيقول consistent على الملف النهائي
- [ ] كل property ليها domain و range
- [ ] كل individual ليه type و assertions
- [ ] الـ DL Query `Candidate and hasSkill value Programming` بترجع Ahmed_Hassan (نتيجة inferred)
- [ ] الـ characteristics التلاتة ليهم screenshot بيوضح الاستخدام
- [ ] استعلامين SPARQL على الأقل بيرجعوا نتايج، وواحد منهم فيه FILTER
- [ ] OntoGraf screenshot فيه classes و properties و individuals
- [ ] الملف محفوظ بصيغة RDF/XML
- [ ] التقرير من 3 لـ 5 صفحات ومتصدّر PDF
- [ ] الكل راجع التقرير
