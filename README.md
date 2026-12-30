# Dolphin 3.0 R1 Mistral 24B

يضم هذا المستودع مثالًا لتشغيل نموذج **Dolphin 3.0 R1 Mistral 24B** عبر Transformers، مع سكربتات تجريبية لوكيل Python. النموذج نفسه منشور من فريق [Cognitive Computations على Hugging Face](https://huggingface.co/dphn/Dolphin3.0-R1-Mistral-24B)؛ هذا المستودع ليس المستودع الرسمي للأوزان.

## ما الذي يحتويه المستودع؟

- `inference.py`: يحمّل النموذج من Hugging Face ويشغّل مطالبة تجريبية باستخدام قالب ChatML.
- `config.json`: اسم النموذج ومعرّفه وإعدادات مقترحة.
- `agent.py` و`executive_engine.py`: نماذج أولية توضيحية، وليسا وكيلًا موصولًا بالنموذج.
- `tools.py`: دوال تجريبية للبحث والملفات وتنفيذ Python؛ بعض الدوال تعيد نتائج تمثيلية.

## تشغيل النموذج عبر Transformers

يتطلب هذا المسار اتصالًا بالإنترنت لتنزيل النموذج، وذاكرة كبيرة لأن السكربت الحالي يحمّل نسخة BF16 من نموذج ذي 24 مليار معامل. السكربت لا يطبّق تكميم 4-bit.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python inference.py
```

في Windows فعّل البيئة الافتراضية باستخدام `.venv\Scripts\activate`.

يستخدم `inference.py` المعرّف الرسمي `dphn/Dolphin3.0-R1-Mistral-24B`، ويطبع إجابة لمطالبة تجريبية محددة داخل الملف. غيّر قائمة `messages` لتجربة مطالبة أخرى.

## التشغيل عبر Ollama

توضح بطاقة النموذج الرسمية طريقة استخدام ملف `Modelfile` المنشور من الناشر:

```bash
wget https://huggingface.co/cognitivecomputations/Dolphin3.0-R1-Mistral-24B/resolve/main/Modelfile
ollama create dolphin3-r1
ollama run dolphin3-r1
```

راجع [بطاقة النموذج](https://huggingface.co/dphn/Dolphin3.0-R1-Mistral-24B) لمتطلبات التشغيل والتحديثات. توصي البطاقة بدرجة حرارة بين `0.05` و`0.1`، وتذكر أن قالب المحادثة هو ChatML.

## ملاحظة عن ملفات GGUF المجزأة

الأجزاء الموجودة في Git LFS تحمل أسماء `Dolphin3.0-Llama3.1-8B-Q4_K_M.gguf.part_*`. الاسم يشير إلى نموذج Llama 3.1 بحجم 8B، وليس إلى نموذج Mistral 24B المعرّف في `inference.py`. لا تدمج هذه الأجزاء على أنها أوزان Dolphin 24B. تنزيل ملفات LFS يتطلب تثبيت Git LFS ثم تشغيل `git lfs pull`.

## حالة الوكيل التجريبي

`agent.py` يستدعي `mock_model_call()`، وهي دالة تجريبية ترجع ردودًا ثابتة ولا تتصل بنموذج Dolphin. و`executive_engine.py` ينشئ خطة ثابتة بدل طلب خطة من نموذج. لذلك لا تمثل هذه الملفات وكيلًا ذاتيًا مكتملًا.

تحتوي `tools.py` على دوال لقراءة الملفات وكتابتها وتنفيذ Python. راجع الكود قبل تشغيل الأدوات، ولا تستخدمه مع مدخلات غير موثوقة.

## الترخيص والنسب

كود المشروع ووثائقه الأصلية مرخصة بموجب **Apache-2.0**؛ راجع `LICENSE` و`NOTICE`.
أوزان Dolphin وملفات النماذج الخارجية ليست مشمولة بترخيص كود المشروع، وتظل خاضعة لشروط ناشريها. راجع [صفحة النموذج الرسمية](https://huggingface.co/dphn/Dolphin3.0-R1-Mistral-24B) قبل تنزيل النموذج أو إعادة توزيعه.
