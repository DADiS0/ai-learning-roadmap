# خريطة التعلم الكاملة (Roadmap)

هذه الخريطة تحتوي على المراحل من 0 إلى 4.  
كل مرحلة فيها قائمة منسدلة، وداخلها مهام تفصيلية (أيضًا بقوائم منسدلة).

---

<details>
  <summary><strong>المرحلة 0 – الأساس (رياضيات + Python + أدوات)</strong></summary>

  ### نظرة عامة
  - **المدة التقريبية:** 4 أسابيع
  - **الهدف:** تثبيت الجبر، التفاضل والتكامل، الاحتمالات، Python، NumPy، Pandas، Git.
  - **معيار الانتقال:** نشر ≥ 2 Notebooks + اجتياز self-test ≥ 70% + Repo منظم على GitHub.

  #### المهام الرئيسية

  <details>
    <summary>🧩 مهمة 0.1 – مراجعة الجبر الأساسي</summary>

  - [ ] إكمال المحتوى النظري الأساسي للمهمة.
  - [ ] حل مجموعة تمارين عملية من كل مصدر أساسي.
  - **الوصف:** مراجعة المعادلات، المتباينات، الدوال، مع تمارين تطبيقية.
  - **المهارات:** التعامل مع الرموز، فهم الدوال، حل مسائل.
  - **الزمن المقدر:** 12 ساعة (موزعة على عدة أيام).
  - **المصادر (عربي – مجاني):**
    - [دورة الجبر الخطي – منصة معارف](https://www.m3aarf.com/certificate/15679/علم-الجبر-video) – شروحات عربية للجبر الخطي والأساسيات.
  - **المصادر (إنجليزي – مجاني):**
    - [Khan Academy – Algebra](https://www.khanacademy.org/math/algebra)
  - **خيارات مدفوعة (اختياري):**
    - [Foundational Mathematics for Data Science (Arabic) – Udemy](https://www.udemy.com/course/mathematics-for-machine-learning-arabic/) – دورة مدفوعة شاملة للجبر والاحصاء لمن يريد مسارًا أكثر تنظيمًا وشهادات.
  - **مخرجات متوقعة:**
    - حل ≥ 50 مسألة متنوعة.
  - **معيار النجاح:**
    - القدرة على حل مسائل جديدة بدون الرجوع للحلول.

  </details>

  <details>
    <summary>🧩 مهمة 0.2 – تفاضل وتكامل أساسي</summary>

  - [ ] إنهاء وحدات المشتقات والتكامل الأساسية من مصدر واحد على الأقل.
  - [ ] حل مجموعة مسائل تطبيقية وربطها بأمثلة من ML (مثل منحنى الخطأ).
  - **الوصف:** مشتقات أساسية، تكاملات بسيطة، قواعد مشتقة وجمع وضرب.
  - **الزمن المقدر:** 25 ساعة.
  - **المصادر (عربي – مجاني):**
    - [تفاضل وتكامل 1 – منصة شغوف](https://shaguf.com/subject/4736) – شرح عربي لمادة التفاضل والتكامل 1.
  - **المصادر (إنجليزي – مجاني):**
    - [Khan Academy – Calculus 1](https://www.khanacademy.org/math/calculus-1)
  - **خيارات مدفوعة (اختياري):**
    - نفس دورة Udemy في الرياضيات أعلاه يمكن استخدامها لمراجعة التفاضل والتكامل بشكل منظم.
  - **مخرجات متوقعة:**
    - حل 20–30 مسألة على الأقل.
  - **معيار النجاح:**
    - اجتياز اختبار ذاتي بنسبة ≥ 80%.

  </details>

  <details>
    <summary>🧩 مهمة 0.3 – احتمالات وإحصاء أساسي</summary>

  - [ ] دراسة المفاهيم الأساسية (المتوسط، الوسيط، الانحراف المعياري، الاحتمال).
  - [ ] تطبيق هذه المفاهيم على بيانات حقيقية في Notebook.
  - **الوصف:** المتوسط، الوسيط، الانحراف المعياري، مفاهيم احتمال بسيطة.
  - **الزمن المقدر:** 15 ساعة.
  - **المصادر (عربي – مجاني):**
    - [دورة الاحتمالات والاحصاء – منصة معارف](https://www.m3aarf.com/certificate/15761/الاحتمالات-والاحصاء-video)
  - **المصادر (إنجليزي – مجاني):**
    - [Khan Academy – Probability & Statistics](https://www.khanacademy.org/math/statistics-probability)
  - **خيارات مدفوعة (اختياري):**
    - [مبادئ علم الإحصاء – Udemy](https://www.udemy.com/course/bmwqjwxb/) – دورة مدفوعة تغطي الإحصاء التطبيقي لمن يفضّل منهجًا أكاديميًا منظمًا.
  - **مخرجات متوقعة:**
    - Notebook يحسب mean/median/std لـ dataset حقيقي مع شرح بسيط.
  - **معيار النجاح:**
    - القدرة على تفسير هذه القيم لأي بيانات واقعية.

  </details>

  <details>
    <summary>💻 مهمة 0.4 – Python + NumPy + Pandas عملي</summary>

  - [ ] إنهاء مسار Python الأساسي.
  - [ ] إنهاء مسار Pandas الأساسي.
  - [ ] إنشاء 10 سكربتات + Notebook تحليل بيانات بسيط.
  - **الوصف:** كتابة سكربتات بسيطة، التعامل مع المصفوفات والجداول.
  - **المصادر (عربي – مجاني):**
    - [دورة تعلم بايثون من الصفر كاملة – يوتيوب](https://www.youtube.com/playlist?list=PLuXY3ddo_8nzrO74UeZQVZOb5-wIS6krJ)
  - **المصادر (إنجليزي – مجاني):**
    - [Kaggle Learn – Python](https://www.kaggle.com/learn/python)
    - [Kaggle Learn – Pandas](https://www.kaggle.com/learn/pandas)
    - [NumPy Documentation](https://numpy.org/doc/) (للمرجع).
  - **خيارات مدفوعة (اختياري):**
    - أي مسار Python مدفوع عالي التقييم على Udemy أو Coursera لمن يفضّل أسلوب المحاضرات الطويلة مع واجبات واختبارات.
  - **مخرجات متوقعة:**
    - 10 سكربتات قصيرة.
    - Notebook لتنظيف Dataset ونشره على GitHub.
  - **معيار النجاح:**
    - تنفيذ مهام تنظيف وتحليل بيانات بدون نسخ مباشر للكود.

  </details>

  <details>
    <summary>📂 مهمة 0.5 – Git/GitHub + مشروع تحليل بيانات بسيط</summary>

  - [ ] تعلم أوامر Git الأساسية (init, add, commit, branch, merge, push).
  - [ ] إنشاء أول Repo ورفع مشروع تحليل بيانات بسيط.
  - **الوصف:** تعلم Git الأساسي وإنشاء Repo، ورفع أول مشروع تحليل بيانات.
  - **المصادر (عربي – مجاني):**
    - سلسلة مقالات Git على [أكاديمية حسوب](https://academy.hsoub.com/programming/git/)
  - **المصادر (إنجليزي – مجاني):**
    - [GitHub Skills](https://skills.github.com/)
    - [Learn Git Branching](https://learngitbranching.js.org/)
  - **خيارات مدفوعة (اختياري):**
    - دورات Git المتقدمة على منصات مثل Udemy أو Pluralsight لمن يرغب بتعمق أكبر في workflows المعقدة.
  - **مخرجات متوقعة:**
    - Repo على GitHub فيه Notebook تحليل بيانات + README.
  - **معيار النجاح:**
    - تنفيذ workflow كامل: clone → commit → push → تعديل → push.

  </details>

</details>

---

<details>
  <summary><strong>المرحلة 1 – الجبر الخطي والتفاضل متعدد المتغيرات</strong></summary>

  ### نظرة عامة
  - **المدة التقريبية:** 4 أسابيع (الأسابيع 5–8).
  - **الهدف:** فهم المتجهات والمصفوفات، eigenvalues/eigenvectors، SVD/PCA، والمشتقات المتعددة والـ gradient وربطها بالتعلم الآلي.
  - **معيار الانتقال:** تنفيذ PCA وLinear Regression (Normal Equation & Gradient Descent) وشرح eigenvectors والـ gradient بوضوح في Notebook أو تقرير.

  #### المهام الرئيسية

  <details>
    <summary>🧩 مهمة 1.1 – مقدمة الجبر الخطي (Vectors, Matrices)</summary>

  - [ ] مشاهدة/قراءة مصدر عربي أو إنجليزي واحد على الأقل بالكامل.
  - [ ] حل تمارين على المتجهات والمصفوفات.
  - **الوصف:** التعرف على الفضاءات المتجهية، المتجهات، المصفوفات، والعمليات الأساسية عليها.
  - **الزمن المقدر:** 20 ساعة.
  - **المصادر (عربي – مجاني):**
    - [دورة الجبر الخطي – منصة معارف](https://www.m3aarf.com/certificate/15679/علم-الجبر-video)
  - **المصادر (إنجليزي – مجاني):**
    - [MIT OCW – Linear Algebra (18.06)](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/)
    - [3Blue1Brown – Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr)
  - **خيارات مدفوعة (اختياري):**
    - نفس دورة Udemy في الرياضيات (Foundational Mathematics for Data Science) لمن يريد مراجعة سريعة مكثفة.
  - **مخرجات متوقعة:**
    - Notebook يطبق عمليات أساسية على المصفوفات (جمع، ضرب، معكوس) باستخدام NumPy.
  - **معيار النجاح:**
    - القدرة على حل مسائل جديدة على المصفوفات بدون العودة للحلول.

  </details>

  <details>
    <summary>🧩 مهمة 1.2 – Eigenvalues & Eigenvectors</summary>

  - [ ] حساب eigenvalues/eigenvectors يدويًا لمصفوفة 2×2.
  - [ ] استخدام NumPy/Scipy لحسابها لبيانات حقيقية.
  - **الوصف:** فهم المعنى الهندسي لـ eigenvector وارتباطه بالاتجاهات الرئيسية في البيانات.
  - **الزمن المقدر:** 15 ساعة.
  - **المصادر (عربي – مجاني):**
    - الأجزاء المتعلقة بـ eigenvalues/eigenvectors في دورات الجبر الخطي العربية السابقة.
  - **المصادر (إنجليزي – مجاني):**
    - محاضرات MIT OCW ذات الصلة (من مساق 18.06).
    - فيديوهات من 3Blue1Brown حول eigenvectors.
  - **مخرجات متوقعة:**
    - Notebook يطبق حساب eigenvalues/eigenvectors ويشرح النتائج على مثال بسيط.
  - **معيار النجاح:**
    - القدرة على شرح الفكرة بكلماتك وربطها بـ PCA.

  </details>

  <details>
    <summary>🧩 مهمة 1.3 – SVD و PCA عمليًا</summary>

  - [ ] قراءة أو مشاهدة مادة تشرح SVD وPCA.
  - [ ] تطبيق PCA على Dataset حقيقي باستخدام scikit-learn.
  - **الوصف:** فهم كيف يستخدم PCA لتقليل الأبعاد وتحليل variance.
  - **الزمن المقدر:** 20 ساعة.
  - **المصادر (عربي – مجاني):**
    - شروحات PCA باللغة العربية (مقالات أو فيديوهات عامة – ابحث باسم "تحليل المكونات الرئيسية PCA بالعربي").
  - **المصادر (إنجليزي – مجاني):**
    - [scikit-learn – PCA Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html)
    - مقالات/شروحات PCA من مدونات مثل machinelearningmastery.com.
  - **مخرجات متوقعة:**
    - Notebook يطبق PCA مع رسم `explained_variance_ratio_` وتفسيره.
  - **معيار النجاح:**
    - القدرة على اختيار عدد المكونات بناءً على الـ variance.

  </details>

  <details>
    <summary>🧩 مهمة 1.4 – مشتقات جزئية و Gradient</summary>

  - [ ] مراجعة المشتقات الجزئية لـ دوال بعدة متغيرات.
  - [ ] تطبيق Gradient Descent على دالة بسيطة (مثل دالة تربيعية).
  - **الوصف:** فهم مفهوم الـ gradient كاتجاه أعلى زيادة/نقصان، وربطه بالتنقيح في ML.
  - **الزمن المقدر:** 18 ساعة.
  - **المصادر (عربي – مجاني):**
    - شروحات التفاضل متعدد المتغيرات بالعربية في منصات مثل شغوف أو يوتيوب.
  - **المصادر (إنجليزي – مجاني):**
    - [Khan Academy – Multivariable Calculus](https://www.khanacademy.org/math/multivariable-calculus)
  - **مخرجات متوقعة:**
    - Notebook يطبّق Gradient Descent على دالة ثنائية المتغير.
  - **معيار النجاح:**
    - توضيح كيف يختلف اتجاه الـ gradient عند نقاط مختلفة من الدالة.

  </details>

  <details>
    <summary>📂 مهمة 1.5 – مشروع Linear Regression (Normal Equation vs Gradient Descent)</summary>

  - [ ] تنفيذ Linear Regression بالمعادلة المغلقة.
  - [ ] تنفيذ نفس النموذج بـ Gradient Descent.
  - [ ] مقارنة الأداء والسرعة والحساسية لحجم البيانات.
  - **الوصف:** مشروع تطبيقي يربط الجبر الخطي والتفاضل بنموذج ML بسيط.
  - **الزمن المقدر:** 25 ساعة.
  - **المصادر (عربي – مجاني):**
    - أجزاء الانحدار الخطي من دورات تعلم الآلة بالعربية مثل: [تعلم الآلة بالعربي – مع الجوهري](https://www.stjegypt.com/course/n/707_تعلم-الآلة-بالعربي-مع-الجوهري)
  - **المصادر (إنجليزي – مجاني):**
    - [Andrew Ng – Machine Learning (Coursera, audit)](https://www.coursera.org/learn/machine-learning)
  - **خيارات مدفوعة (اختياري):**
    - مسار تعلم الآلة في [أكاديمية حسوب](https://academy.hsoub.com/learn/artificial-intelligence/) – مدفوع، لكنه مسار منظم بالعربية يربط بايثون بنماذج ML حقيقية.
  - **مخرجات متوقعة:**
    - Notebook/Repo يحتوي على النموذجين ورسوم منحنيات الخطأ.
  - **معيار النجاح:**
    - القدرة على شرح متى يفضل كل طريقة (معادلة مغلقة vs GD).

  </details>

</details>

---

<details>
  <summary><strong>المرحلة 2 – أساسيات تعلم الآلة (ML)</strong></summary>

  ### نظرة عامة
  - **المدة التقريبية:** 4 أسابيع (الأسابيع 9–12).
  - **الهدف:** فهم مفاهيم الانحدار والتصنيف، loss functions، optimization، metrics، cross-validation، والـ regularization.
  - **معيار الانتقال:** بناء نموذج تصنيف بسيط (مثل MNIST أو Dataset تبويبي) مع توثيق الـ pipeline والـ metrics وhyperparameter tuning.

  #### المهام الرئيسية

  <details>
    <summary>🧩 مهمة 2.1 – مقدمة لتعلم الآلة (مفاهيم أساسية)</summary>

  - [ ] مشاهدة مقدمة كاملة لتعلم الآلة (عربي أو إنجليزي).
  - [ ] كتابة ملاحظات تلخّص الأنواع الرئيسية للنماذج (انحدار/تصنيف/عنقدة).
  - **الوصف:** فهم تعريف ML، الفرق بين الانحدار والتصنيف، train/test، overfitting/underfitting.
  - **الزمن المقدر:** 12 ساعة.
  - **المصادر (عربي – مجاني):**
    - [دورة مقدمة إلى الذكاء الاصطناعي – إدراك](https://www.edraak.org/programs/course/arin-vt3_2018/)
    - أو أي Playlist عربية موثوقة بعنوان "تعلم الآلة بالعربي".
  - **المصادر (إنجليزي – مجاني):**
    - [Andrew Ng – Machine Learning (Coursera, audit)](https://www.coursera.org/learn/machine-learning)
  - **خيارات مدفوعة (اختياري):**
    - مسار تعلم الآلة في أكاديمية حسوب المذكور أعلاه.
  - **مخرجات متوقعة:**
    - صفحة ملاحظات (Markdown/Notebook) تلخّص المفاهيم الأساسية.
  - **معيار النجاح:**
    - القدرة على شرح هذه المفاهيم لشخص آخر بكلماتك.

  </details>

  <details>
    <summary>🧩 مهمة 2.2 – Optimization: Gradient Descent variants</summary>

  - [ ] دراسة الفروقات بين Batch وStochastic وMini-batch GD.
  - [ ] تطبيق نموذج بسيط باستخدام أكثر من نوع واحد.
  - **الوصف:** فهم تأثير حجم الـ batch ومعدل التعلم على سرعة وجودة التدريب.
  - **الزمن المقدر:** 15 ساعة.
  - **المصادر (عربي – مجاني):**
    - أجزاء optimization في دورات ML العربية (مثل الجوهري أو حسوب).
  - **المصادر (إنجليزي – مجاني):**
    - مقالات/شروحات optimization في مدونات مثل machinelearningmastery.com.
  - **مخرجات متوقعة:**
    - Notebook يقارن بين الأنواع الثلاثة على Dataset بسيط.
  - **معيار النجاح:**
    - القدرة على قراءة منحنيات التدريب وتفسيرها.

  </details>

  <details>
    <summary>🧩 مهمة 2.3 – Metrics & Cross-validation</summary>

  - [ ] دراسة Accuracy, Precision, Recall, F1, ROC AUC.
  - [ ] تطبيق K-Fold cross-validation في scikit-learn.
  - **الوصف:** فهم كيف نقيّم النموذج بطريقة عادلة وكيف نختار المقياس الصحيح.
  - **الزمن المقدر:** 12 ساعة.
  - **المصادر (عربي – مجاني):**
    - مقالات عربية حول مقاييس التقييم (يمكن استخدام مواقع مثل AIArabic أو مقالات أكاديمية حسوب).
  - **المصادر (إنجليزي – مجاني):**
    - [scikit-learn – Model Evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html)
  - **مخرجات متوقعة:**
    - Notebook يطبّق عدة مقاييس على نموذج تصنيف تجريبي.
  - **معيار النجاح:**
    - القدرة على اختيار المقياس الأنسب لمشكلة حقيقية (مثل بيانات غير متوازنة).

  </details>

  <details>
    <summary>🧩 مهمة 2.4 – Regularization techniques</summary>

  - [ ] تطبيق L1/L2 على نموذج انحدار أو تصنيف.
  - [ ] ملاحظة تأثير الـ regularization على overfitting.
  - **الوصف:** فهم كيف تقلل تقنيات مثل L1/L2 من تعقيد النموذج.
  - **الزمن المقدر:** 10 ساعات.
  - **المصادر (إنجليزي – مجاني):**
    - توثيق scikit-learn لـ Ridge, Lasso, Logistic Regression مع penalty.
  - **المصادر (عربي – مجاني):**
    - شروحات عربية حول الـ regularization ضمن دورات ML.
  - **مخرجات متوقعة:**
    - Notebook يقارن بين نموذج مع/بدون regularization.
  - **معيار النجاح:**
    - تفسير سبب تحسن أداء النموذج على البيانات غير المرئية.

  </details>

  <details>
    <summary>📂 مهمة 2.5 – مشروع: نموذج تصنيف بسيط (مثال: MNIST أو Dataset تبويبي)</summary>

  - [ ] اختيار Dataset مناسب (صور بسيطة أو بيانات جدولة).
  - [ ] بناء pipeline: تنظيف → تقسيم → تدريب → تقييم.
  - [ ] تنفيذ Hyperparameter tuning بسيط (GridSearchCV/RandomizedSearchCV).
  - **الوصف:** مشروع تطبيقي يجمع كل ما سبق في نموذج واحد واضح.
  - **الزمن المقدر:** 30 ساعة.
  - **المصادر (إنجليزي – مجاني):**
    - أمثلة التصنيف في توثيق scikit-learn.
  - **المصادر (عربي – مجاني):**
    - تطبيقات عملية في دورات ML العربية.
  - **مخرجات متوقعة:**
    - Notebook/Repo يحتوي على نموذج التصنيف مع تقرير metrics.
  - **معيار النجاح:**
    - القدرة على شرح الاختيارات التصميمية (المزايا، النموذج، المقاييس، الـ tuning).

  </details>

  <details>
    <summary>🧩 مهمة 2.6 (اختيارية لكن موصى بها) – تجربة LLM جاهز مبكرًا</summary>

  - [ ] استدعاء نموذج لغوي جاهز (API أو Hugging Face Inference) لبناء سكربت بسيط (Chatbot صغير أو Text Classifier).
  - **الوصف:** إعطاء لمحة مبكرة عن كيفية استهلاك نماذج LLM في التطبيقات قبل التعمق في المرحلة 4.
  - **المصادر (إنجليزي – مجاني):**
    - [Hugging Face – Inference API docs](https://huggingface.co/docs/api-inference/index)
  - **مخرجات متوقعة:**
    - سكربت Python بسيط يستدعي نموذج جاهز.
  - **معيار النجاح:**
    - فهم أساسي لفكرة prompt → model → response.

  </details>

</details>

---

<details>
  <summary><strong>المرحلة 3 – التعلم العميق (DL)</strong></summary>

  ### نظرة عامة
  - **المدة التقريبية:** 12 أسبوعًا تقريبًا (يمكن تقسيمها لعدة أشهر حسب الوقت المتاح).
  - **الهدف:** فهم الشبكات العصبية، Backpropagation، CNN/RNN، وTransfer Learning، وبناء نموذج DL قابل للنشر.
  - **معيار الانتقال:** بناء نموذج DL (مثل CNN للصور) أو نموذج NLP بسيط، ونشره كـ API أو demo.

  #### المهام الرئيسية

  <details>
    <summary>🧩 مهمة 3.1 – أساسيات الشبكات العصبية و Backpropagation</summary>

  - [ ] دراسة بنية الشبكات العصبية (Layers, Activations, Loss).
  - [ ] فهم فكرة Backpropagation رياضيًا أو على الأقل على المستوى المفاهيمي.
  - **الوصف:** التعرف على كيفية تمرير الإشارة للأمام وللخلف وتحديث الأوزان.
  - **المصادر (إنجليزي – مجاني):**
    - [Neural Networks: Zero to Hero – Andrej Karpathy](https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ)
  - **المصادر (إنجليزي/مختلط – مجاني):**
    - [fast.ai – Practical Deep Learning for Coders](https://course.fast.ai/)
  - **المصادر (عربي – مدفوع غالبًا):**
    - دورات الذكاء الاصطناعي/التعلم العميق على أكاديمية حسوب أو منصات عربية مشابهة.
  - **مخرجات متوقعة:**
    - Notebook يطبّق شبكة عصبية بسيطة على بيانات مثل MNIST باستخدام PyTorch أو TensorFlow.

  </details>

  <details>
    <summary>🧩 مهمة 3.2 – CNN (نماذج الرؤية الحاسوبية)</summary>

  - [ ] دراسة بنية CNN (Conv, Pooling, Fully Connected).
  - [ ] تدريب CNN بسيطة على Dataset صور صغيرة.
  - **المصادر (إنجليزي – مجاني):**
    - دورات الرؤية الحاسوبية في fast.ai أو TensorFlow Tutorials.
  - **مخرجات متوقعة:**
    - Notebook لتمييز صور (مثل CIFAR-10 subset) باستخدام CNN.

  </details>

  <details>
    <summary>🧩 مهمة 3.3 – RNN/LSTM أو نماذج تسلسلية</summary>

  - [ ] فهم فكرة معالجة التسلسلات (نصوص/سلاسل زمنية).
  - [ ] بناء نموذج بسيط لتوقع سلسلة أو تصنيف نص قصير باستخدام RNN/LSTM (أو GRU).
  - **المصادر (إنجليزي – مجاني):**
    - وثائق PyTorch/TensorFlow الخاصة بالـ RNN.
  - **مخرجات متوقعة:**
    - Notebook يطبق نموذج تسلسلي بسيط.

  </details>

  <details>
    <summary>🧩 مهمة 3.4 – Transfer Learning & Fine-tuning (للرؤية أو النص)</summary>

  - [ ] استخدام نموذج مسبق التدريب (مثل ResNet أو BERT صغير) وتخصيصه لمهمة جديدة.
  - **المصادر (إنجليزي – مجاني):**
    - أمثلة Transfer Learning في PyTorch/TensorFlow.
  - **مخرجات متوقعة:**
    - Notebook يظهر فرق الأداء بين التدريب من الصفر وFine-tuning.

  </details>

  <details>
    <summary>📂 مهمة 3.5 – مشروع نشر نموذج كـ API</summary>

  - [ ] تغليف نموذج DL في سكربت Python مرتب.
  - [ ] إنشاء API باستخدام FastAPI أو Flask.
  - [ ] تشغيل النموذج محليًا أو نشره على خدمة مجانية/رخيصة.
  - **المصادر (إنجليزي – مجاني):**
    - توثيق [FastAPI](https://fastapi.tiangolo.com/)
    - توثيق Flask.
  - **المخرجات المتوقعة:**
    - Repo يحتوي على نموذج DL + كود API + تعليمات تشغيل.
  - **معيار النجاح:**
    - استجابة API يمكن اختبارها بـ curl أو Postman.

  </details>

</details>

---

<details>
  <summary><strong>المرحلة 4 – Transformers و LLMs والبحث</strong></summary>

  ### نظرة عامة
  - **المدة التقريبية:** مستمرة (يمكن أن تمتد لعدة أشهر/سنة حسب عمق التخصص).
  - **الهدف:** فهم بنية Transformer، العمل مع نماذج لغوية كبيرة (LLMs)، تنفيذ مشاريع RAG/Fine-tuning، والبدء في القراءة والبحث العلمي.
  - **معيار الانتقال:** تنفيذ مشروع LLM عملي (مثل Chatbot متخصص أو نظام استرجاع معرفي RAG) + تقرير/تدوينة تقنية أو مساهمة مفتوحة المصدر.

  #### المهام الرئيسية

  <details>
    <summary>🧩 مهمة 4.1 – فهم بنية Transformer والمفاهيم الأساسية للـ LLMs</summary>

  - [ ] قراءة/مشاهدة شرح مبسّط لـ Transformer وSelf-Attention.
  - [ ] تلخيص الفكرة في صفحة واحدة.
  - **المصادر (عربي – مجاني):**
    - [المُحوّل Transformer – الذكاء الاصطناعي بالعربي](https://aiinarabic.com/transformer/)
    - مقال/شرح: [Transformer Models Explained in Arabic](https://medium.com/@philipnakhleh/transformer-models-explained-in-arabic-b85953c1938d)
  - **المصادر (إنجليزي – مجاني):**
    - مقالات تعريفية من مواقع مثل AWS أو Hugging Face حول LLMs.
  - **مخرجات متوقعة:**
    - ملاحظات تلخّص مكوّنات Transformer (Encoder/Decoder, Attention, Feedforward...).

  </details>

  <details>
    <summary>🧩 مهمة 4.2 – كورس Hugging Face Transformers</summary>

  - [ ] إنهاء أجزاء أساسية من كورس Hugging Face (NLP tasks الرئيسية).
  - **المصادر (إنجليزي – مجاني):**
    - [Hugging Face – Transformers Course](https://github.com/huggingface/course)
    - [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/en/chapter1/1)
  - **مخرجات متوقعة:**
    - Notebooks تطبق Text Classification, Question Answering, Summarization.

  </details>

  <details>
    <summary>🧩 مهمة 4.3 – Fine-tuning و RAG (نماذج لغوية كبيرة)</summary>

  - [ ] تنفيذ Fine-tuning بسيط لنموذج صغير (مثل DistilBERT) على Dataset خاص.
  - [ ] تنفيذ مشروع RAG صغير باستخدام Vector Database (مثل FAISS أو Chroma).
  - **المصادر (إنجليزي – مجاني):**
    - شروحات Hugging Face لـ Fine-tuning وRAG.
    - مقالات ومشاريع على [Papers with Code](https://paperswithcode.com/).
  - **المصادر (عربي – مجاني/مدفوع):**
    - محتوى عربي عن RAG وLLMs (مقالات/دورات حديثة، يمكن البحث دورياً).
  - **مخرجات متوقعة:**
    - مشروع عملي (Repo) يستخدم RAG أو Fine-tuning لحل مشكلة حقيقية (مثل FAQ Bot لمجال معين).

  </details>

  <details>
    <summary>🧩 مهمة 4.4 – Reproducibility Projects وOpen Source</summary>

  - [ ] اختيار ورقة بحثية حديثة من مجال تهتم به (NLP, Vision, RL...).
  - [ ] محاولة إعادة تنفيذ النتائج (حتى لو على نطاق أصغر).
  - [ ] فتح Repo عام بالمحاولات.
  - **المصادر:**
    - [Papers with Code](https://paperswithcode.com/)
    - [arXiv](https://arxiv.org/)
  - **مخرجات متوقعة:**
    - Repo + تقرير يشرح ما نجح وما لم ينجح.

  </details>

  <details>
    <summary>📂 مهمة 4.5 – كتابة تقرير/ورقة ومساهمة مجتمعية</summary>

  - [ ] كتابة تقرير تقني أو ورقة قصيرة تلخّص مشروع LLM أو Repro.
  - [ ] نشر التقرير على GitHub/Medium/LinkedIn.
  - [ ] المساهمة في مشروع مفتوح المصدر (حتى لو بإصلاح بسيط أو توثيق).
  - **المخرجات المتوقعة:**
    - مستند مكتوب + روابط لمساهماتك.

  </details>

</details>

