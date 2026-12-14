# دليل التأسيس الشامل لمنصة مدفوعات رقمية وبطاقات كربتو في الإمارات: البنية التحتية، الترخيص (RAK DAO و CBUAE)، والتكاليف التشغيلية (مشروع <span dir="ltr">ZID</span>)

تُمثّل منصات المدفوعات الهجينة حلقة الوصل المحورية بين نظام <span dir="ltr">FinTech</span> التقليدي ونظام <span dir="ltr">Web3</span> المالي. تعتمد هذه المنصات على تقديم حلول متكاملة تشمل بوابات التحويل بين العملات التقليدية والرمزية <span dir="ltr">(On/Off Ramps)</span>، وإصدار بطاقات الدفع الرقمية والمادية <span dir="ltr">(Crypto Debit Cards)</span>، وإتاحة تسوية مدفوعات التجار <span dir="ltr">(Merchant Acquiring)</span> باستخدام العملات المستقرة. يتطلب بناء هذا المشروع وانطلاقه داخل دولة الإمارات العربية المتحدة فهماً عميقاً للهندسة التقنية، وشبكة الشراكات المالية، والاستراتيجية التنظيمية التي تجمع بين التأسيس في واحة رأس الخيمة للأصول الرقمية <span dir="ltr">(RAK DAO)</span>، والتوافق التام مع متطلبات المصرف المركزي لدولة الإمارات العربية المتحدة <span dir="ltr">(CBUAE)</span>.

---

## 1. التحليل الهيكلي لنموذج الأعمال والتسوية بالعملات المستقرة

يتأسس نموذج عمل المنصات الرائدة في مجال مدفوعات الأصول الافتراضية ومنظومة <span dir="ltr">`ZID SYSTEM`</span> على الربط اللحظي بين السيولة المشفرة وشبكات الدفع النقدية التقليدية. تبدأ التدفقات التشغيلية عندما يحتفظ المستخدم بأصوله الرقمية مثل <span dir="ltr">USDT</span> أو <span dir="ltr">USDC</span> أو <span dir="ltr">BTC</span> أو عملة <span dir="ltr">ZID</span> داخل محفظته. وعند إجراء عملية دفع لدى نقطة بيع، تتدفق المعاملة برمجيا إلى بوابة المنصة التي تتولى التحقق من الرصيد وتمرير طلب التفويض إلى البنك الراعي لرمز تعريف المصدر <span dir="ltr">(BIN Sponsor)</span>. يقوم البنك بدوره بطلب التفويض من شبكة البطاقات (<span dir="ltr">Visa</span> أو <span dir="ltr">Mastercard</span>)، والتي تُحيطه علما بالموافقة بعد تأمين تصفية الأصول المشفرة إلى عملة نقدية <span dir="ltr">(Fiat)</span> في كواليس المنصة. تكتمل المعاملة بتسوية رصيد التاجر بالعملة المحلية الفائقة الاستقرار كالدرهم الإماراتي أو الدولار الأمريكي.

### أ. الركائز الأساسية وقنوات الدفع اللحظي
تتكامل المنظومة عبر أربعة أنشطة رئيسية مدعومة بمسارات الدفع العالمية:
1. **بوابات الشراء والبيع والتحويل اللحظي <span dir="ltr">(On & Off Ramps)</span>:** تدعم عمليات الإيداع عبر معاملات تمويل الحسابات <span dir="ltr">(Account Funding Transactions - AFT)</span> والسحب الفوري المباشر إلى البطاقات والحسابات البنكية عبر قنوات الدفع اللحظي <span dir="ltr">(Original Credit Transactions - OCT / Visa Direct & Mastercard Send)</span>.
2. **برامج بطاقات الكريبتو <span dir="ltr">(Crypto Card Issuance)</span>:** تمنح المنصة القدرة على إصدار بطاقات افتراضية ومادية مسبقة الدفع ومدعومة برصيد العملات المستقرة والأصول المشفرة مع تسوية لحظية عند نقاط البيع <span dir="ltr">(POS)</span> عبر شبكتي <span dir="ltr">Visa</span> و <span dir="ltr">Mastercard</span> في أكثر من 100 مليون متجر عالميا.
3. **حلول قبول مدفوعات التجار <span dir="ltr">(Merchant Checkout Solutions)</span>:** تمكين المتاجر من قبول الأصول الرقمية مع تحويلها الفوري وتسويتها بنسبة 100% بالعملات المستقرة <span dir="ltr">(USDT/USDC)</span> أو بالدرهم لحماية هوامش الربح من التذبذب السعري.
4. **التسوية المباشرة عبر البلوكشين <span dir="ltr">(On-Chain Direct Settlement)</span>:** استخدام التسوية المباشرة بالعملات المستقرة <span dir="ltr">(USDC / USDT)</span> بين الحسابات المصرفية الاستحواذية على شبكات البلوكشين السريعة لتقليص تكلفة ووقت الحوالات البنكية التقليدية.

### ب. آلية التسوية المالية وهياكل الإيرادات
تعتمد كفاءة التسوية المالية لبطاقات الكريبتو على معمارية مبتكرة؛ فبدلا من تحويل العملات النقدية عبر سلسلة طويلة من البنوك المراسلة، تظل الأصول مرتهنة في شكل عملات مستقرة أو رموز مشفرة حتى لحظة الشراء الفعلية. يرسل البنك الراعي طلب التفويض عبر الشبكة بناء على التقييم السعري اللحظي، وتتحمل المنصة تصفية القيمة المعادلة وإرسال النقد للبنك المستحوذ ليدفعه للتاجر.

تحقق المنصة دخلها التشغيلي الرئيسي من خلال:
* رسوم معالجة بوابات التحويل المباشر (0.5% إلى 1.5%).
* رسوم التبادل الفوري للبروتوكول (0.1% إلى 0.3%).
* رسوم إصدار وتفعيل البطاقات الأولية.
* الاشتراكات المؤسسية لواجهات <span dir="ltr">API</span> وبوابات الأعمال <span dir="ltr">B2B</span>.
* حصص من رسوم التبادل <span dir="ltr">(Interchange Fees)</span> بالمشاركة مع البنوك الراعية.

| المكون المعماري <span dir="ltr">(Stack Layer)</span> | الوظيفة التشغيلية | الشركاء والحلول المتاحة في السوق |
| :--- | :--- | :--- |
| <span dir="ltr">**BIN Sponsorship Layer**</span> | توفير أرقام التعريف البنكية للبطاقات والارتباط بشبكات <span dir="ltr">Visa</span> و <span dir="ltr">Mastercard</span> | <span dir="ltr">`Nium`</span>, <span dir="ltr">`Rain`</span>, <span dir="ltr">`Kulipa`</span>, <span dir="ltr">`NymCard`</span> |
| <span dir="ltr">**Custody & Wallet Infrastructure**</span> | إدارة المحافظ وتأمين المفاتيح الخاصة بالعملاء عبر تقنيات <span dir="ltr">MPC</span> | <span dir="ltr">`Fireblocks`</span>, <span dir="ltr">`BitGo`</span>, <span dir="ltr">`Anchorage`</span> |
| <span dir="ltr">**On/Off Ramp Liquidity Providers**</span> | توفير سيولة التحويل بين <span dir="ltr">Fiat</span> والكريبتو وعمليات <span dir="ltr">AFT/OCT</span> | <span dir="ltr">`Transak`</span>, <span dir="ltr">`MoonPay`</span>, <span dir="ltr">`Banxa`</span> |
| <span dir="ltr">**AML & Transaction Monitoring**</span> | الفحص اللحظي للعمليات المباشرة والسلسلة <span dir="ltr">(On-chain & Off-chain)</span> | <span dir="ltr">`Chainalysis`</span>, <span dir="ltr">`Elliptic`</span>, <span dir="ltr">`Sumsub`</span> |
| <span dir="ltr">**Cardholder Data Security**</span> | الامتثال لمعايير <span dir="ltr">PCI DSS v4.0</span> والترميز الشبكي <span dir="ltr">(Network Tokenization)</span> | <span dir="ltr">`PCI SSC`</span>, <span dir="ltr">`Token Vault Providers`</span> |

---

## 2. الاستراتيجية التنظيمية في دولة الإمارات: ترخيص RAK DAO والتوافق مع CBUAE

تتيح البيئة التشريعية في دولة الإمارات العربية المتحدة خيارات متقدمة ومتعددة لتأسيس وترخيص شركات التكنولوجيا المالية والويب 3. ولتحقيق أعلى درجات الكفاءة التشغيلية والسرعة في النزول للأسواق، تعتمد منظومة `ZID SYSTEM` **استراتيجية تنظيمية محكمة**: ترتكز على نيل التأسيس والترخيص القانوني من **واحة رأس الخيمة للأصول الرقمية (RAK DAO)** كقاعدة تشغيلية وتقنية متخصصة، مع التوافق المستمر مع أنظمة **المصرف المركزي لدولة الإمارات (CBUAE)**.

### أ. التأسيس والترخيص عبر واحة رأس الخيمة للأصول الرقمية (RAK DAO)
تُعد واحة رأس الخيمة للأصول الرقمية <span dir="ltr">(RAK DAO)</span> المنطقة الحرة التشريعية الأولى والوحيدة عالمياً المكرسة حصرياً لشركات الأصول الرقمية والافتراضية والويب 3 وتطبيقات التمويل اللامركزي:
1. **الكيان القانوني المعتمد والسرعة التشغيلية:** توفر <span dir="ltr">RAK DAO</span> إطاراً قانونياً مرناً يتيح تأسيس الشركة واستخراج الرخص التجارية والتقنية وفتح الحسابات المصرفية التجارية خلال أسابيع معدودة، مما يمنح المنظومة كياناً قانونياً معترفاً به داخل الدولة.
2. **ترخيص تطوير تقنيات Web3 والبرمجيات:** يغطي الترخيص الأولي تطوير ونشر بوابات الدفع اللامركزية غير الحفظية <span dir="ltr">(ZID Gateway)</span>، والعقود الذكية، وبروتوكولات التجميد <span dir="ltr">(Staking)</span>، وتطوير منصات التداول اللامركزية <span dir="ltr">(DEX)</span>.
3. **هيكلة إصدار العملة والبيع المسبق:** يوفر الإطار وضوحاً تشريعياً شاملاً لتوليد رموز الخدمات والحوكمة <span dir="ltr">(Token Generation Event - TGE)</span>، وجداول الاستحقاق، وعمليات المساهمة في البيع المسبق عبر العقود الذكية المشفرة بدون الدخول في فترات الانتظار الطويلة المطلوبة للرخص التداولية للأفراد في البر الرئيسي.
4. **شراكات الامتثال والربط المصرفي:** تمكين التعاقدات المؤسسية مع مزودي أدوات فحص وتتبع المعاملات ومكافحة غسل الأموال <span dir="ltr">(Sumsub, Chainalysis)</span>، مع الحصول على الإقامة الضريبية المؤسسية داخل الإمارات.

### ب. أنظمة رموز الدفع الصادرة عن المصرف المركزي الإماراتي <span dir="ltr">(CBUAE - PTSR 2024)</span>
يخضع مسار تسوية العملات النقدية بالدرهم الإماراتي لنظام خدمات رموز الدفع بموجب التعميم رقم <span dir="ltr">2/2024 (PTSR)</span> الصادر عن المصرف المركزي:
1. **إصدار رموز الدفع بالدرهم:** حصر إصدارها في البنوك والكيانات المرخصة من المصرف المركزي بتغطية احتياطي 100% بأصول عالية الجودة <span dir="ltr">(HQLA)</span>.
2. **تسوية مدفوعات التجار بالدرهم:** ربط بوابة <span dir="ltr">ZID</span> مع شركاء الدفع والاستحواذ البنكي المرخصين لتحويل الكريبتو إلى درهم نقدي فوري لحسابات التجار المصرفية.
3. **استثناء مزود الخدمات التقنية (Exclusion #6):** تشغيل بوابة <span dir="ltr">ZID Gateway</span> كطبقة تمرير برمجية لا تستلم ولا تحتفظ بأموال العملاء النقدية مباشرة، بل تعتمد على شركاء الدفع المرخصين مصرفياً.

| المعيار التنظيمي | واحة رأس الخيمة للأصول الرقمية <span dir="ltr">(RAK DAO)</span> | المصرف المركزي الإماراتي <span dir="ltr">(CBUAE - PTSR)</span> |
| :--- | :--- | :--- |
| **الدور في خارطة ZID** | **التأسيس والترخيص الأساسي وإطلاق المنظومة** | **المسار المستمر: تسوية المدفوعات والبطاقات** |
| **النطاق الجغرافي** | إمارة رأس الخيمة (منطقة حرة مخصصة للويب 3) | كافة أرجاء دولة الإمارات العربية المتحدة |
| **نطاق الإشراف** | الأصول الرقمية، برمجيات البلوكشين، المنظمات اللامركزية <span dir="ltr">DAOs</span> | نظم الدفع الوطنية، العملات المستقرة، استحواذ التجار |
| **الأنشطة المعتمدة** | تطوير البروتوكول، إطلاق العملة، البوابة غير الحفظية | تسوية الدرهم الإماراتي، رعاية أرقام البطاقات <span dir="ltr">BIN</span> |
| **الجدول الزمني للترخيص** | سريع وميسر (2 إلى 4 أسابيع) | تكامل تعاقدي مع بنوك ومستحوذين مرخصين |
| **متطلبات رأس المال** | رأس مال تأسيسي مرن للشركات التقنية | اشتراطات بنكية كبرى (مستوفاة عبر البنوك الشريكة) |

---

## 3. متطلبات التأسيس والتكاليف التشغيلية للسنة الأولى

يوفر التأسيس والتشغيل عبر واحة رأس الخيمة للأصول الرقمية <span dir="ltr">(RAK DAO)</span> كفاءة رأسمالية عالية مقارنةً بمتطلبات تراخيص التجزئة في البر الرئيسي، مع الحفاظ على ميزانية مخصصة لأنظمة الامتثال والاستشارات القانونية والربط المصرفي.

### أ. ميزانية السنة الأولى التشغيلية <span dir="ltr">(Year 1 Operational Budget Breakdown)</span>

| عنصر التكلفة التشغيلية | التكلفة التقديرية (بالدولار / الدرهم الإماراتي) | النطاق والاشتراطات التنظيمية |
| :--- | :--- | :--- |
| **التأسيس والترخيص في <span dir="ltr">RAK DAO</span>** | <span dir="ltr">15,000$ - 35,000$</span> (55,000 - 128,500 درهم) | تأسيس الكيان القانوني ورخصة تقنيات الويب 3 والتسجيل |
| **أنظمة الامتثال والتحقق <span dir="ltr">(Compliance & AML Stack)</span>** | 125,000 - 350,000 درهم | برامج فحص السلسلة ومراقبة العمليات (<span dir="ltr">Sumsub, Chainalysis</span>) |
| **الاستشارات القانونية والتنظيمية** | 150,000 - 400,000 درهم | صياغة سياسات المدفوعات والويب 3 والمراجعات القانونية |
| **إعداد الحسابات المصرفية والربط التقني** | 30,000 - 100,000 درهم | فتح الحسابات المصرفية والربط مع البنوك الراعية <span dir="ltr">BIN</span> |

---

## 4. الهندسة التقنية والشراكات التشغيلية <span dir="ltr">(Technical Architecture & Partnerships)</span>

تتأسس البنية البرمجية على الربط الفوري بين الأنظمة المفتوحة للبلوكشين والأنظمة البنكية لشبكات الدفع العالمية.

يعتمد خط الدفاع التقني الأول على معمارية إدارة المحافظ والحفظ الأمين القائمة على تقنية الحسابات متعددة الأطراف <span dir="ltr">(Multi-Party Computation - MPC)</span>، والتي تضمن توزيع المفاتيح الخاصة تشفيريا لتلافي وجود نقطة اختراق واحدة، مع الالتزام بالمعايير المؤسسية لاستخدام المحافظ الباردة بنسبة 80%+ <span dir="ltr">(Cold Storage)</span> والبروتوكولات متعددة التوقيع لحماية أصول العملاء.

يتصل ببرمجيات المحافظ محرك التصفية والسيولة اللحظي، والذي يُجري عمليات التبادل بين الكريبتو والعملات النقدية في أجزاء من الثانية أثناء طلب التمرير على نقاط البيع. يرتبط المحرك بمزودي سيولة مركزية ومكاتب التداول المباشر <span dir="ltr">(OTC Desks)</span> لضمان تنفيذ عمليات التحويل بالحد الأدنى من الانزلاق السعري.

### أ. معمارية التحقق من الهوية ومكافحة غسل الأموال <span dir="ltr">(KYC, KYB & AML Pipeline)</span>
تلتزم المنظومة بإطار صارم للامتثال المؤسسي لمكافحة غسل الأموال وتمويل الإرهاب <span dir="ltr">(AML/CFT)</span> يجمع بين التحقق الرقمي المالي ومراقبة السلسلة المشفرة:

1. **مستويات التحقق للأفراد <span dir="ltr">(Tiered Individual KYC)</span>:**
   * **المستوى الأول <span dir="ltr">(Tier 1 - Basic)</span>:** التحقق من وثيقة الهوية الرسمية (جواز السفر / بطاقة الهوية الوطنية) مع المسح البيومتري ثلاثي الأبعاد والتحقق من الحيوية <span dir="ltr">(3D Liveness Detection)</span> لتمرير معاملات يومية محدودة (حتى 7,500 درهم).
   * **المستوى الثاني <span dir="ltr">(Tier 2 - Enhanced Due Diligence)</span>:** التحقق من إثبات العنوان السكني <span dir="ltr">(Proof of Address)</span> ومصدر الأموال والثروة <span dir="ltr">(Proof of Source of Wealth / Funds)</span> عبر كشوفات الحساب البنكية لرفع الحدود المالية وتفعيل إصدار البطاقات الرقمية والمادية.
   * **المستوى الثالث <span dir="ltr">(Tier 3 - VIP / High Net Worth)</span>:** مراجعة وتدقيق مالي مخصص للمستثمرين وكبار العملاء عبر مسؤول الامتثال المعتمد <span dir="ltr">(MLRO)</span>.

2. **التحقق من الشركات والمتاجر <span dir="ltr">(Corporate KYB)</span>:**
   * التحقق من السجل التجاري ورخصة النشاط المعتمدة <span dir="ltr">(Trade License / Commercial Registration)</span>.
   * مراجعة عقد التأسيس والنظام الأساسي للشركة <span dir="ltr">(MOA / Articles of Association)</span>.
   * التحديد الإلزامي لهيكل المستفيدين الحقيقيين النهائيين <span dir="ltr">(Ultimate Beneficial Owners - UBOs)</span> لأي مساهم يمتلك 25% أو أكثر من الحصص (وتنخفض إلى 10% في الأنشطة عالية المخاطر).
   * فحص الحسابات البنكية المؤسسية للشركة وتطابق الاسم التجاري القانوني.

3. **المراقبة اللحظية وفحص العقوبات وقاعدة السفر <span dir="ltr">(AML, PEP & Travel Rule)</span>:**
   * **فحص العقوبات:** الفحص الفوري والمستمر لقوائم العقوبات الدولية والمحلية (<span dir="ltr">OFAC</span>, <span dir="ltr">UN</span>, <span dir="ltr">EU</span>, <span dir="ltr">UK HMT</span> وقوائم الإرهاب المحلية بدولة الإمارات والمملكة العربية السعودية) ومطابقة الشخصيات السياسية البارزة <span dir="ltr">(PEP Screening)</span> وسجلات الأخبار السلبية <span dir="ltr">(Adverse Media)</span> عبر مزود <span dir="ltr">`Sumsub`</span>.
   * **التحليل الجنائي للسلسلة:** التحليل الجنائي اللحظي لعناوين المحافظ على السلسلة <span dir="ltr">(On-Chain Forensics & Wallet Scoring)</span> عبر <span dir="ltr">`Chainalysis KYT`</span> لحظر التعامل مع محافظ المنصات غير المرخصة، مجمعات الخلط التشفيري <span dir="ltr">(Mixers / Tornado Cash)</span>، ومصادر الأموال غير المشروعة.
   * **تطبيق قاعدة السفر <span dir="ltr">(FATF Travel Rule)</span>:** التقاط وتبادل بيانات المرسل والمستقبل المشفرة بمعيار <span dir="ltr">`IVMS101`</span> لكافة التحويلات التي تتجاوز السقف التنظيمي (3,500 درهم / 1,000 دولار) مع مزودي خدمات الأصول الافتراضية المرخصين الآخرين.
   * **نظام الإبلاغ عن المعاملات المشبوهة <span dir="ltr">(STR / SAR)</span>:** ربط مسؤول الامتثال والإبلاغ عن غسل الأموال <span dir="ltr">(MLRO)</span> بنظام وحدة المعلومات المالية <span dir="ltr">(UAE FIU)</span> عبر بوابة <span dir="ltr">`goAML`</span> لرفع تقارير الأنشطة المشبوهة تلقائيا وفوريا.

### ب. معايير أمان بيانات بطاقات الدفع <span dir="ltr">(PCI Security Standards Council - PCI DSS v4.0)</span>
يفرض إصدار بطاقات الدفع الرقمية والمادية ومعالجة مدفوعات البطاقات التوافق الصارم مع معايير مجلس معايير أمان بطاقات الدفع <span dir="ltr">(PCI SSC)</span>.
تعتمد المنظومة متطلبات الإصدار الأحدث <span dir="ltr">PCI DSS v4.0</span> والتي تركز على:
1. **تقليص نطاق بيئة بيانات حاملي البطاقات <span dir="ltr">(CDE Scope Reduction)</span>:** عزل خوادم المنظومة عن معالجة أرقام البطاقات الصريحة <span dir="ltr">(PAN / CVV)</span> والاعتماد على تقنية الترميز الآمن <span dir="ltr">(Network Tokenization)</span> المشفرة عبر البنوك الراعية <span dir="ltr">(BIN Sponsors)</span>.
2. **معايير المصادقة الثلاثية الأبعاد <span dir="ltr">(PCI 3DS Core Security)</span>:** تطبيق بروتوكول <span dir="ltr">3-D Secure</span> لعمليات الشراء الإلكتروني لتقليل مخاطر الاحتيال وعمليات رد المدفوعات <span dir="ltr">(Chargebacks)</span>.
3. **التقييم والتدقيق الدوري:** إجراء فحوصات الاختراق والثغرات الربع سنوية عبر مزود فحص معتمد <span dir="ltr">(Approved Scanning Vendor - ASV)</span> وإصدار تقرير الامتثال السنوي <span dir="ltr">(Report on Compliance - RoC)</span> عبر مقيم أمني معتمد <span dir="ltr">(Qualified Security Assessor - QSA)</span>.

### ج. بروتوكولات التحقق وإثبات الاحتياطي المالي <span dir="ltr">(Mastercard Credential & Chainlink PoR)</span>
1. **معيار الاعتماد المالي للأصول الرقمية <span dir="ltr">(Mastercard Crypto Credential)</span>:** توفير معرفات سهلة القراءة للمستخدمين بدلا من عناوين البلوكشين المعقدة، مع تضمين بيانات التحقق من الامتثال والتحقق المسبق من أهلية المستلم قبل إرسال الأصول عبر الحدود لضمان التوافق التام مع قاعدة السفر.
2. **إثبات الاحتياطي البرمجي اللحظي <span dir="ltr">(Chainlink Proof of Reserve - PoR)</span>:** ربط العقود الذكية للبروتوكول ببيانات احتياطيات الحسابات المصرفية ومحافظ الحفظ المؤمّنة لتفعيل قواطع الدائرة البرمجية <span dir="ltr">(Circuit Breakers)</span> التي تمنع تلقائيا صك أو تحرير أي أصول في حال وجود أي نقص في التغطية المالية.

---

## 5. استراتيجية الامتثال والتنفيذ ومراحل الحصول على الترخيص

تمتد عملية التأسيس تحت مظلة <span dir="ltr">RAK DAO</span> والتكامل مع قنوات الدفع المرخصة عبر مرحلتين متسارعتين:

### المرحلة الأولى: التأسيس والترخيص في واحة رأس الخيمة للأصول الرقمية (2 إلى 4 أسابيع)
* تقديم ملف التسجيل المؤسسي، وإقرارات المستفيدين الحقيقيين <span dir="ltr">(UBOs)</span>، وخطة عمل الويب 3 إلى <span dir="ltr">RAK DAO</span>.
* إصدار الرخصة التجارية لتغطية هندسة البروتوكولات غير الحفظية، وحوكمة رموز الخدمات، وتطوير برمجيات الويب 3.
* فتح الحسابات المصرفية للشركة والتعاقد مع مزودي أنظمة الامتثال المؤسسية (<span dir="ltr">Sumsub, Chainalysis</span>).

### المرحلة الثانية: جاهزية قنوات الدفع والامتثال التشغيلي
* اعتماد السياسات التشغيلية الشاملة: إدارة المخاطر، دليل مكافحة غسل الأموال وتمويل الإرهاب، قاعدة السفر <span dir="ltr">(FATF Travel Rule - IVMS101)</span>، والأمن السيبراني وحفظ المفاتيح.
* التكامل مع البنوك الراعية لرمز تعريف المصدر <span dir="ltr">(BIN Sponsors)</span> ومستحوذي المدفوعات المرخصين من المصرف المركزي الإماراتي <span dir="ltr">(CBUAE)</span> تحت مظلة استثناء مقدمي الخدمات التقنية <span dir="ltr">(TSP Exclusion #6)</span>.
* استيفاء متطلبات <span dir="ltr">PCI DSS v4.0</span> وتقنية الترميز الشبكي عبر المعالج، وإصدار شهادة الامتثال <span dir="ltr">(AOC)</span> عبر مدقق <span dir="ltr">QSA</span>.

---

## 6. التحليل المقارن لتراخيص تحويل الأموال والأصول الافتراضية الدولية <span dir="ltr">(International MSB & VASP Benchmarks)</span>

تستدعي خطط التوسع العابر للحدود لمنظومة <span dir="ltr">`ZID SYSTEM`</span> دراسة مقارنة للبيئات التنظيمية وتكاليف التأسيس والامتثال في الأسواق الدولية الرئيسية لخدمات تحويل الأموال <span dir="ltr">(Money Services Business - MSB)</span> ومزودي خدمات الأصول الافتراضية <span dir="ltr">(Virtual Asset Service Providers - VASP)</span>:

### أ. كندا <span dir="ltr">(FINTRAC - Money Services Business Registration)</span>
* **الرسوم الحكومية المباشرة:** 0 دولار (لا توجد رسوم حكومية لتسجيل <span dir="ltr">MSB</span> لدى <span dir="ltr">FINTRAC</span>).
* **تكاليف التأسيس والامتثال القانوني:** تتراوح التكلفة الإجمالية بين 9,500 إلى 12,000 دولار أمريكي (9,900 إلى 11,900 يورو) لتأسيس الكيان الجديد وصياغة سياسات الامتثال، وتصل إلى 30,000 إلى 40,000 دولار أمريكي/يورو للشركات الجاهزة المسبقة الترخيص <span dir="ltr">(Turnkey Entities)</span>.
* **المتطلبات الهيكلية:** تعيين ضابط امتثال معتمد <span dir="ltr">(Compliance Officer)</span>، صياغة برامج مكافحة غسل الأموال <span dir="ltr">(AML Compliance Policies)</span>، واجتياز الفحص المالي الدوري.

### ب. الأرجنتين <span dir="ltr">(CNV - Comisión Nacional de Valores VASP / PSAV)</span>
* **رسوم تقديم الطلب الحكومية:** 0 بيزو أرجنتيني (لا تفرض هيئة الأوراق المالية <span dir="ltr">CNV</span> رسوم تسجيل مبدئية).
* **رسوم الإشراف والرقابة السنوية (وفق قرار وزارة الاقتصاد رقم <span dir="ltr">1/2026</span>):**
  * الكيانات القانونية والشركات <span dir="ltr">(Legal Entities)</span>: 13,360,000 بيزو أرجنتيني سنويا <span dir="ltr">(ARS 13,360,000)</span>.
  * المشغلون الأفراد <span dir="ltr">(Individual Operators)</span>: 5,344,000 بيزو أرجنتيني سنويا <span dir="ltr">(ARS 5,344,000)</span>.
* **المتطلبات التشغيلية الإلزامية (وفق قراري <span dir="ltr">CNV</span> رقم <span dir="ltr">1058/2025</span> والقرار العام رقم <span dir="ltr">1139/2026</span>):**
  * الحد الأدنى لصافي القيمة المالية <span dir="ltr">(Net Worth)</span>: ما بين 35,000 إلى 150,000 دولار أمريكي بحسب فئة النشاط الممارس (الحفظ التشفيري مقابل خدمات التداول والتبادل الأساسية).
  * تأسيس الكيان المحلي <span dir="ltr">(Local Incorporation)</span>: تأسيس شركة محلية (<span dir="ltr">SRL</span> أو <span dir="ltr">SA</span>) بتكلفة تتراوح بين 1,500 إلى 3,500 دولار أمريكي تشمل الرسوم القانونية والتوثيق.
  * الكوادر المحلية: اشتراط تعيين مدير محلي مقيم / ضابط امتثال رسمي مقيم في الأرجنتين.

### ج. الولايات المتحدة الأمريكية <span dir="ltr">(FinCEN Federal MSB & State MTLs)</span>
* **التسجيل الفيدرالي لدى <span dir="ltr">FinCEN</span> <span dir="ltr">(Form 107)</span>:** 0 دولار رسوم حكومية فيدرالية (يُجدد التسجيل كل عامين).
* **بناء البنية التحتية لمكافحة غسل الأموال <span dir="ltr">(AML Program)</span>:** من 15,000 إلى 75,000 دولار أمريكي للاستشارات القانونية، تقييم المخاطر، وصياغة السياسات.
* **تراخيص تحويل الأموال على مستوى الولايات <span dir="ltr">(State Money Transmitter Licenses - MTLs)</span>:** رسوم تقديم تتراوح بين 500 إلى 5,000 دولار لكل ولاية، بالإضافة إلى متطلبات السندات المالية والضمانات <span dir="ltr">(Surety Bonds & Net Worth)</span> التي تتراوح بين 25,000 إلى أكثر من 500,000 دولار لكل ولاية بحسب حجم العمليات.
* **الكوادر وتقنيات الامتثال المستمرة:** من 40,000 إلى أكثر من 130,000 دولار سنويا لأنظمة مراقبة المعاملات اللحظية والكوادر البشرية المعتمدة.
* **إجمالي التكلفة التأسيسية:** تتراوح التكلفة الكلية للتشغيل الأمريكي بين 5,000 دولار للتسجيل الفيدرالي المبدئي وتتجاوز 250,000 دولار للتشغيل متعدد الولايات مع تغطية الضمانات البنكية.

### د. جدول المقارنة الشامل للتراخيص والبيئات التنظيمية الدولية:

| الاختصاص القضائي | الجهة الرقابية | رسوم التقديم الحكومية | متطلبات رأس المال / الملاءة | التكلفة التأسيسية التشغيلية (السنة الأولى) | المزايا الاستراتيجية |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **الإمارات (RAK DAO)** | <span dir="ltr">RAK DAO & CBUAE (TSP)</span> | <span dir="ltr">15,000$ - 35,000$</span> (تأسيس وترخيص) | رأس مال تأسيسي مرن للمنطقة الحرة | ميزانية تأسيس مرنة + أنظمة الامتثال | مركز عالمي للويب 3 مع تكامل مؤسسي للمدفوعات |
| **كندا** | <span dir="ltr">FINTRAC</span> | <span dir="ltr">0$</span> | لا يوجد حد أدنى محدد لصافي القيمة | <span dir="ltr">9,500$ - 12,000$</span> (أو <span dir="ltr">40,000$</span> للجاهز) | سهولة وسرعة التأسيس كبوابة للشركات الكندية والدولية |
| **الأرجنتين** | <span dir="ltr">CNV (PSAV)</span> | <span dir="ltr">0$</span> | <span dir="ltr">35,000$ - 150,000$</span> (بحسب الفئة) | <span dir="ltr">15,000$ - 45,000$</span> (+ رسوم الإشراف <span dir="ltr">13.36M ARS</span>) | بوابة رئيسية لأسواق أمريكا اللاتينية والتبادل بالبيزو |
| **الولايات المتحدة** | <span dir="ltr">FinCEN & State Regulators</span> | <span dir="ltr">0$</span> فيدراليا (<span dir="ltr">500$ - 5,000$</span> للولاية) | سندات وضمانات <span dir="ltr">25,000$ - 500,000$</span> | <span dir="ltr">50,000$ - 250,000$+</span> | الولوج المباشر لأكبر سوق سيولة دولار ومعالجة عالمية |

---

## 7. الخاتمة والتوصيات التنفيذية

يتطلب التأسيس الناجح لمنصة مدفوعات وبطاقات رقمية في دولة الإمارات التوفيق الدقيق بين المرونة البرمجية والالتزام بالتشريعات المزدوجة. تتبلور الرؤية التنفيذية لمنظومة <span dir="ltr">`ZID SYSTEM`</span> في مجموعة من التوصيات الحاكمة:

1. **النموذج التشغيلي (RAK DAO والتوافق مع CBUAE):** إطلاق العمليات، والبنية التحتية غير الحفظية للبروتوكول، وتوليد وتوزيع الرموز تحت مظلة رخصة الأصول الرقمية من واحة رأس الخيمة للأصول الرقمية (RAK DAO). أما بالنسبة لمعالجة مدفوعات التجار داخل الدولة وقنوات تسوية الدرهم، فيتم الاعتماد على شراكات مع مؤسسات مالية مرخصة من المصرف المركزي (CBUAE) تحت مظلة استثناء مقدمي الخدمات التقنية (TSP Exclusion #6) التزاماً بنظام خدمات رموز الدفع (تعميم 2/2024).
2. **التخطيط المالي ذو الكفاءة الرأسمالية:** اعتماد ميزانية تأسيسية مرنة ومنخفضة في RAK DAO (بين 15,000 إلى 35,000 دولار أمريكي)، مع تخصيص الميزانيات التشغيلية لأدوات الامتثال ومكافحة غسل الأموال والاستشارات القانونية والتكامل مع البنوك الراعية للبطاقات.
3. **انتقاء شركاء البطاقات <span dir="ltr">(BIN Sponsors)</span>:** اختيار رفقاء رعاية أرقام التعريف البنكية يملكون بنية مرنة تدعم التسوية المباشرة بالعملات المستقرة وتسهل التوسع الميداني وإصدار بطاقات Visa و Mastercard غير الحفظية.
4. **معمارية الامتثال أولاً:** تنفيذ التأسيس الفوري في RAK DAO لتحقيق الجاهزية التشغيلية في اليوم الأول، مع صياغة ومطابقة كافة سياسات الامتثال الداخلي (مكافحة غسل الأموال، قاعدة السفر، الحفظ السيبراني) وفق معايير <span dir="ltr">FATF</span> و <span dir="ltr">PCI DSS v4.0</span> الدولية منذ اللحظة الأولى.

---

## 8. المراجع والمصادر

* <span dir="ltr">**Ras Al Khaimah Digital Assets Oasis (RAK DAO):** Digital Assets Oasis Framework & Regulations, https://rakdao.com</span>
* <span dir="ltr">**PCI Security Standards Council (PCI SSC):** Payment Card Industry Data Security Standards (PCI DSS v4.0 & 3DS), https://www.pcisecuritystandards.org/</span>
* <span dir="ltr">**Central Bank of the UAE (CBUAE):** Payment Token Services Regulation (PTSR 2024), https://rulebook.centralbank.ae/en/rulebook/payment-token-services-regulation</span>
* <span dir="ltr">**Financial Crimes Enforcement Network (FinCEN):** Money Services Business (MSB) Regulations and Registration (Form 107), https://www.fincen.gov/money-services-business-definition</span>
* <span dir="ltr">**Financial Transactions and Reports Analysis Centre of Canada (FINTRAC):** Money Services Business Guidance and Registration, https://fintrac-canafe.canada.ca</span>
* <span dir="ltr">**Comisión Nacional de Valores (CNV - Argentina):** Virtual Asset Service Providers (PSAV / VASP) Registry and Resolution No. 1058/2025 & General Resolution No. 1139/2026, https://www.argentina.gob.ar/cnv</span>
* <span dir="ltr">**Ministry of Economy of Argentina:** Resolution No. 1/2026 on Annual VASP Supervision Fees, https://www.boletinoficial.gob.ar</span>
* <span dir="ltr">**Financial Action Task Force (FATF):** Guidance for a Risk-Based Approach to Virtual Assets and VASPs, https://www.fatf-gafi.org</span>
* <span dir="ltr">**Visa Inc.:** Digital Currency Settlement Solutions & Acquirer Network, https://usa.visa.com/solutions/crypto.html</span>
* <span dir="ltr">**Mastercard Inc.:** Crypto Credential and Payment Rails Framework, https://www.mastercard.com</span>
* <span dir="ltr">**OpenZeppelin Contracts:** OpenZeppelin Contracts v5.x Standard Library and ERC20Permit.sol, https://github.com/OpenZeppelin/openzeppelin-contracts</span>
* <span dir="ltr">**Ethereum Improvement Proposals:** ERC-2612: Permit Extension for EIP-20 Signed Approvals, https://eips.ethereum.org/EIPS/eip-2612</span>
* <span dir="ltr">**Ethereum Improvement Proposals:** EIP-712: Typed Structured Data Hashing and Signing, https://eips.ethereum.org/EIPS/eip-712</span>
* <span dir="ltr">**BNB Chain Evolution Proposals (BEPs):** BEP-20 Token Standard Specification, https://github.com/bnb-chain/BEPs/blob/master/BEPs/BEP20.md</span>
* <span dir="ltr">**Gate Learn:** Web3 Payment Infrastructure Sector Analysis, https://www.gate.com/learn/articles/web3-payment-explained-global-payments-future/3518</span>
* <span dir="ltr">**Fintechspecs:** Stablecoin Card Platforms and Infrastructure, https://fintechspecs.com/blog/best-stablecoin-card-platforms/</span>
* <span dir="ltr">**Gnosis Pay:** Decentralized Payment Network & Self-Custodial Visa Debit, https://gnosispay.com</span>
* <span dir="ltr">**Stripe Crypto:** Onramp & Fiat Payout Architecture, https://stripe.com/crypto</span>
* <span dir="ltr">**Chainlink:** Cross-Chain Interoperability Protocol (CCIP) & Proof of Reserve, https://chain.link/proof-of-reserve</span>
