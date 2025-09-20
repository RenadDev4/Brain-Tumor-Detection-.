MRI-based Brain Tumor Detection and Classification using Deep Learning

About the Project
مشروع تخرّج تطبيقي يهدف إلى الكشف والتصنيف عن أورام الدماغ باستخدام صور الرنين المغناطيسي (MRI) بالاعتماد على تقنيات التعلّم العميق  
الهدف هو بناء نموذج يساعد في أتمتة عملية التشخيص الطبي لرفع الدقة، وتقليل الاعتماد على التحليل اليدوي للأطباء .


My Contribution
- تنفيذ خط المعالجة الخاص بـ MobileNetV2:  
- المعالجة المسبقة للبيانات (Preprocessing + Augmentation).  
- تدريب النموذج باستخدام PyTorch في Google Colab.  
- تقييم الأداء بمقاييس (Accuracy, Precision, Recall, F1-Score).  
- مقارنة نتائج MobileNetV2 مع باقي النماذج التي عمل عليها الفريق.  
- التوصية باعتمادMobileNetV2 كنموذج أساسي للمشروع نظرًا لتفوقه في الأداء.  

> ملاحظة: النماذج الأخرى (VGG-16, ResNet-50, Faster R-CNN, YOLOv9) تم تنفيذها بواسطة زميلاتي ضمن العمل الجماعي. عملي الأساسي كان على MobileNetV2 فقط.  


Dataset
- المصدر: [Kaggle – Brain Tumor Detection Dataset](https://www.kaggle.com/)  
- عدد الصور: 3,903 صورة  
- التصنيفات:  
  No Tumor  
  Glioma  
  Meningioma  
  Pituitary  
-تقسيم البيانات:  
- 70% تدريب  
- 20% تحقق (Validation)  
- 10% اختبار (Testing)  
- زيادة البيانات (Data Augmentation): قلب، تدوير، تغيير الحجم، تعديل الألوان  



Methodology

1. Preprocessing
    تغيير حجم الصور إلى (224×224).  
    تطبيق تقنيات Augmentation لتحسين التعميم.  

2. Model Training
    نموذج: MobileNetV2 
    عدد الطبقات: 53 تقريبًا  
   - Batch Size = 32  
   - Epochs = 20  
 
3. Evaluation Metrics**  
   - Accuracy  
   - Precision  
   - Recall  
   - F1-Score  



 Results (MobileNetV2)
| Model       | Accuracy | Precision | Recall | F1-Score |
|-------------|----------|-----------|--------|----------|
| MobileNetV2 | 97.38% | 0.99      | 0.99   | 0.99     |

الخلاصة:  
- MobileNetV2 حقق أفضل أداء بين جميع النماذج المستخدمة في المشروع.  
- النموذج يتميز بخفة وزنه وسرعته، مما يجعله مناسبًا للتطبيقات الطبية العملية وبيئات محدودة الموارد.  



Deployment
تم نشر نموذج MobileNetV2 كتجربة عملية عبر الإنترنت لتمكين الاستخدام الفعلي في تصنيف صور MRI.  



Future Work
- تحسين النموذج عبر التدريب على بيانات سريرية أكبر وأكثر تنوعًا.  
- تجربة MobileNetV2 على أمراض أخرى مثل سرطان الجلد أو الرئة.  
- إضافة صور MRI معززة بالتباين لزيادة القدرة على التمييز بين الأنسجة.  


👩‍💻 Renad Saud Alotaibi 

Personal Contribution: MobileNetV2
