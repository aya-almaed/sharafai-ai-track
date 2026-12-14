##الاسم: آية المعد
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
## 1. تحسين وهيكلة كود OOP (ex1_oop_salaries.py)

النموذج المستخدم: gemini

### النسخة الضعيفة:



الأمر: حوّل هالكود لـ OOP
ملخص الرد:  عمل صنف مجرد ووراثة وتعدد الاشكال بس لم يضع دالة طباعة احترافية بل عادية ولم يرفض الساعات السالبة

```python
from abc import ABC, abstractmethod
class Employee(ABC):
    def __init__(self, name: str, hours: float):
        self.name = name
        self.hours = hours

    @abstractmethod
    def calculate_salary(self) -> float:
        pass


class FullTimeEmployee(Employee):
    HOURLY_RATE = 25
    BONUS = 500

    def calculate_salary(self) -> float:
        return self.hours * self.HOURLY_RATE + self.BONUS


class PartTimeEmployee(Employee):
    HOURLY_RATE = 20

    def calculate_salary(self) -> float:
        return self.hours * self.HOURLY_RATE


def print_salaries(employees: list[Employee]) -> None:
    for emp in employees:
        print(emp.name, emp.calculate_salary())


employees = [
    FullTimeEmployee("Ahmad", 160),
    PartTimeEmployee("Sarah", 80),
    FullTimeEmployee("Omar", 150),
]

print_salaries(employees)
``` 

### النسخة المحسّنة:

الأمر:
أنت  مهندس جودة أكواد في بايثون وانت محترف وخبير
حوّل الكود التالي إلى تصميم كائني التوجه.
استخدم مبدأ المسؤولية الواحدة واستخدم مفهوم الوراثة و مفهوم abstract class  و polymorphism لحساب الراتب .
اضف نوع موظف جديد بدون تعديل الكود القديم ابدا .
 

ملخص الرد:  فصل الطباعة بصنف خاص ورفض الساعات السالبة واضاف موظف جديد مع الحفاظ على الكود

```python
from abc import ABC, abstractmethod


# 1. Abstract Base Class: يحدد العقد المشترك لجميع أنواع الموظفين
class Employee(ABC):
    def __init__(self, name: str, hours: float) -> None:
        if hours < 0:
            raise ValueError("Hours cannot be negative.")
        self.name = name
        self.hours = hours

    @abstractmethod
    def calculate_salary(self) -> float:
        """يحسب راتب الموظف وفق قواعد نوعه."""
        pass


# 2. الكود القديم المعاد هيكلته بالوراثة وتعدد الأشكال (Polymorphism)
class FullTimeEmployee(Employee):
    HOURLY_RATE = 25.0
    FIXED_BONUS = 500.0

    def calculate_salary(self) -> float:
        return (self.hours * self.HOURLY_RATE) + self.FIXED_BONUS


class PartTimeEmployee(Employee):
    HOURLY_RATE = 20.0

    def calculate_salary(self) -> float:
        return self.hours * self.HOURLY_RATE


# 3. نوع موظف جديد مضاف بالكامل دون تعديل أي صنف سابق
class FreelancerEmployee(Employee):
    HOURLY_RATE = 35.0

    def calculate_salary(self) -> float:
        return self.hours * self.HOURLY_RATE


# 4. مسؤولية واحدة للعرض والطباعة (منفصلة عن منطق حساب الراتب)
class PayrollReport:
    @staticmethod
    def print_salaries(employees: list[Employee]) -> None:
        for emp in employees:
            print(f"{emp.name}: {emp.calculate_salary()}")


if __name__ == "__main__":
    staff: list[Employee] = [
        FullTimeEmployee("Ahmad", 160),
        PartTimeEmployee("Sarah", 80),
        FullTimeEmployee("Omar", 150),
        FreelancerEmployee("Laila", 40),  # نوع جديد بدون تعديل الكود القديم
    ]

    PayrollReport.print_salaries(staff)
``` 

### ما لاحظته وما عدّلته (Evaluate → Iterate)
- الناقص بالرد: لم يضف جدول قبل وبعد
- طلب التعديل: اضف لي مع الحفاظ على الكود المعدل جدول قبل وبعد
- النتيجة بعد التعديل: اضاف جدول تفصيلي قبل التعديل وبعده

### لماذا صار الأمر أفضل؟
لأني حددت القيود ودوره ووضعت له شرط مع توضيح، فصار الرد كما اريد واحسن واحترافي اكثر .
## 2. كفاءة الخوارزميات (ex4_two_sum.py)
النماذج المستخدمة: Gemini 

### النسخة الضعيفة
الأمر: سرّع هالكود

ملخص الرد:  عطاني كود بتعقيد o(n) لكن بدون الانتباه الى الحالات الخاصة ولم يعطي اي شي اضافي بخص التعقيد سوى شرح بسيط

```python
def two_sum(nums, target):
    seen = {}  # يخزّن: {الرقم: index}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return None

print(two_sum([2, 7, 11, 15], 9))  # [0, 1]

```

### النسخة المحسّنة
الأمر:  سرع الكود بحيث يصبح التعقيد o(n)  استخدم ميدأ dict(hash map)  وانتبه الى الحالات الخاصة : قائمة فارفة /لايوجد حل /ارقام سالبة /تكرار نفس الرقم
اعطيني  الكود اضافة الى جدول التعقيد قبل وبعد  + اختبارات assert

ملخص الرد:  حسن وسرع الكود وانتبه وعالج الحالات الخاصة حسب المطلوب واعطى جدول تعقيد واختبارات

```python
def two_sum(nums, target):
    # يخزن {الرقم: الفهرس (index)} للعناصر التي تم المرور عليها
    seen = {}

    for i, num in enumerate(nums):
        complement = target - num

        if complement in seen:
            return [seen[complement], i]

        # نخزن بعد التحقق حتى لا نستخدم نفس الفهرس مرتين
        # في حال تكرار نفس الرقم (مثل [3, 3] و target = 6):
        # عند i = 0: seen يصبح {3: 0}
        # عند i = 1: complement = 3 موجود في seen -> يُرجع [0, 1] فوراً
        seen[num] = i

    return None

```



| المقياس | قبل | بعد |
|---|---|---|
| التعقيد الزمني | O(n²) | O(n) |
| التعقيد المكاني | O(1) | O(n) |
الأمر الضعيف أعطى حل O(n)، لكن بدون اختبارات أو جدول تعقيد، لأني ما طلبتهن.
### ما لاحظته وما عدّلته
انه لم ينتبه ويعالج الحالات الخاصة ولم يعطي شيء بدول طلب 

### لماذا صار الأمر أفضل؟ تم تحديد المطلوب بالتفصيل ووضع شروط ومراجع وتحديد صيغة الطلب الاختبارات نجحت وعالج الحالات الخاصة ومرور واحد باستخدام dict
______

## 3. نظام مكتبة (من مجالي: Python و OOP)
النموذج المستخدم: Gemini

### الكود الأساسي
```python
books = ["بايثون للمبتدئين", "أساسيات الخوارزميات"]
borrowed = []

def show_books():
    print("\nالكتب المتاحة:")
    for i, book in enumerate(books, 1):
        print(f"{i}. {book}")

def add_book():
    name = input("اسم الكتاب الجديد: ")
    books.append(name)
    print("تمت الإضافة.")

def borrow_book():
    name = input("اسم الكتاب للاستعارة: ")
    if name in books:
        books.remove(name)
        borrowed.append(name)
        print("تمت الاستعارة.")
    else:
        print("الكتاب غير موجود.")

def return_book():
    name = input("اسم الكتاب للإرجاع: ")
    if name in borrowed:
        borrowed.remove(name)
        books.append(name)
        print("تم الإرجاع.")
    else:
        print("الكتاب ليس ضمن المستعار.")

while True:
    print("\n1- عرض الكتب | 2- إضافة كتاب | 3- استعارة | 4- إرجاع | 5- خروج")
    choice = input("اختر: ")

    if choice == "1":
        show_books()
    elif choice == "2":
        add_book()
    elif choice == "3":
        borrow_book()
    elif choice == "4":
        return_book()
    elif choice == "5":
        break
    else:
        print("خيار غير صحيح.")
```

### النسخة الضعيفة
الأمر: حسن الكود ورتبو

ملخص الرد: 
اصبح منظم بتمرير القوائم استخدام دوال مساعدة
```python
def display_list(title, items):
    print(f"\n--- {title} ---")
    if not items:
        print("القائمة فارغة حالياً.")
        return
    for i, item in enumerate(items, 1):
        print(f"{i}. {item}")


def add_book(available_books, borrowed_books):
    name = input("اسم الكتاب الجديد: ").strip()
    if not name:
        print("خطأ: لا يمكن إضافة اسم فارغ.")
        return

    if name in available_books or name in borrowed_books:
        print("تنبيه: هذا الكتاب موجود مسبقاً في المكتبة.")
    else:
        available_books.append(name)
        print(f"تمت إضافة '{name}' بنجاح.")


def borrow_book(available_books, borrowed_books):
    if not available_books:
        print("لا توجد كتب متاحة للاستعارة حالياً.")
        return

    display_list("الكتب المتاحة", available_books)
    name = input("اكتب اسم الكتاب للاستعارة: ").strip()

    if name in available_books:
        available_books.remove(name)
        borrowed_books.append(name)
        print(f"تمت استعارة '{name}' بنجاح.")
    else:
        print("الكتاب غير متوفر أو الاسم غير صحيح.")


def return_book(available_books, borrowed_books):
    if not borrowed_books:
        print("لا توجد كتب مستعارة حالياً.")
        return

    display_list("الكتب المستعارة", borrowed_books)
    name = input("اكتب اسم الكتاب للإرجاع: ").strip()

    if name in borrowed_books:
        borrowed_books.remove(name)
        available_books.append(name)
        print(f"تم إرجاع '{name}' بنجاح.")
    else:
        print("هذا الكتاب ليس ضمن قائمة الكتب المستعارة.")


def main():
    available_books = ["بايثون للمبتدئين", "أساسيات الخوارزميات"]
    borrowed_books = []

    menu_actions = {
        "1": lambda: display_list("الكتب المتاحة", available_books),
        "2": lambda: display_list("الكتب المستعارة", borrowed_books),
        "3": lambda: add_book(available_books, borrowed_books),
        "4": lambda: borrow_book(available_books, borrowed_books),
        "5": lambda: return_book(available_books, borrowed_books),
    }

    while True:
        print("\n" + "=" * 45)
        print("1. عرض الكتب المتاحة  | 2. عرض الكتب المستعارة")
        print("3. إضافة كتاب جديد   | 4. استعارة كتاب")
        print("5. إرجاع كتاب        | 6. خروج")
        print("=" * 45)

        choice = input("اختر رقم العملية: ").strip()

        if choice == "6":
            print("تم إغلاق النظام. إلى اللقاء!")
            break
        elif choice in menu_actions:
            menu_actions[choice]()
        else:
            print("خيار غير صحيح، يرجى اختيار رقم من 1 إلى 6.")


if __name__ == "__main__":
    main()
```

### النسخة المحسّنة
الأمر: انت مهندس برمجة بايثون عظيم ومحترف وخطير، حسن الكود ورتبو باستخدام ال oop والتوابع والمكتبات الجاهزة وانتبه الى الحالات الخاصة مثل عدم توفر كتاب او كتاب مستعار

ملخص الرد: استخدم مبدا oop واصبح ادق بالبحث والتفريق بين انواع الكتب 
```python
from dataclasses import dataclass, field
import unicodedata


def normalize_title(title: str) -> str:
    """توحيد نص العنوان لتسهيل البحث والمقارنة وتجاهل المسافات الزائدة."""
    text = unicodedata.normalize("NFKC", title).strip()
    replacements = {
        "أ": "ا",
        "إ": "ا",
        "آ": "ا",
        "ى": "ي",
        "ة": "ه",
    }
    for src, dst in replacements.items():
        text = text.replace(src, dst)
    return " ".join(text.split()).casefold()


@dataclass
class Library:
    available_books: list[str] = field(default_factory=list)
    borrowed_books: list[str] = field(default_factory=list)

    def _find_book(self, title: str, collection: list[str]) -> str | None:
        target = normalize_title(title)
        for book in collection:
            if normalize_title(book) == target:
                return book
        return None

    def show_books(self) -> None:
        print("\n--- الكتب المتاحة ---")
        if not self.available_books:
            print("لا توجد كتب متاحة حالياً.")
        else:
            for idx, book in enumerate(self.available_books, start=1):
                print(f"{idx}. {book}")

        if self.borrowed_books:
            print("\n--- الكتب المستعارة حالياً ---")
            for idx, book in enumerate(self.borrowed_books, start=1):
                print(f"{idx}. {book} (مستعار)")

    def add_book(self, title: str) -> str:
        clean_title = " ".join(title.strip().split())
        if not clean_title:
            return "لا يمكن إضافة كتاب بدون اسم."

        if self._find_book(clean_title, self.available_books):
            return "هذا الكتاب متوفر بالفعل في قائمة الكتب المتاحة."

        if self._find_book(clean_title, self.borrowed_books):
            return "هذا الكتاب مسجل مسبقاً في المكتبة ولكنه مُستعار حالياً."

        self.available_books.append(clean_title)
        return "تمت إضافة الكتاب بنجاح."

    def borrow_book(self, title: str) -> str:
        if not title.strip():
            return "يرجى إدخال اسم كتاب صحيح."

        book = self._find_book(title, self.available_books)
        if book:
            self.available_books.remove(book)
            self.borrowed_books.append(book)
            return f"تمت استعارة '{book}' بنجاح."

        if self._find_book(title, self.borrowed_books):
            return "الكتاب موجود في المكتبة لكنه مُستعار حالياً وغير متاح."

        return "الكتاب غير موجود في سجل المكتبة."

    def return_book(self, title: str) -> str:
        if not title.strip():
            return "يرجى إدخال اسم كتاب صحيح."

        book = self._find_book(title, self.borrowed_books)
        if book:
            self.borrowed_books.remove(book)
            self.available_books.append(book)
            return f"تم إرجاع '{book}' وإضافته للكتب المتاحة."

        if self._find_book(title, self.available_books):
            return "هذا الكتاب متوفر بالفعل في المكتبة وليس مُستعاراً."

        return "هذا الكتاب غير تابع للمكتبة أو لم يُستعر منها."


def run_cli() -> None:
    library = Library(
        available_books=["بايثون للمبتدئين", "أساسيات الخوارزميات"]
    )

    actions = {
        "1": lambda: library.show_books(),
        "2": lambda: print(library.add_book(input("اسم الكتاب الجديد: "))),
        "3": lambda: print(library.borrow_book(input("اسم الكتاب للاستعارة: "))),
        "4": lambda: print(library.return_book(input("اسم الكتاب للإرجاع: "))),
    }

    while True:
        print("\n1- عرض الكتب | 2- إضافة كتاب | 3- استعارة | 4- إرجاع | 5- خروج")
        choice = input("اختر: ").strip()

        if choice == "5":
            print("تم إغلاق النظام. إلى اللقاء.")
            break

        action = actions.get(choice)
        if action:
            action()
        else:
            print("خيار غير صحيح، اختر رقماً من 1 إلى 5.")


if __name__ == "__main__":
    run_cli()
```

### ما لاحظته وما عدّلته
يحتاج الى تنظيم ووتفصيل حالات اكثر 
 
### لماذا صار الأمر أفضل؟لانه تم توضيح الطلب واستخدم مكتبة جاهزة وغلف البيانات وقسم المهمات وذلك لانه تم توضيح المطلوب ووضع شروط ومراجع وتحدبد دوره
______
## 4. خوازميات بالجامعة
النماذج المستخدمة: Gemini و Claude
###الكود الاساسي: 
```python
import math


def mysterious_sum(arr: list[int]) -> int:
    n = len(arr)
    total = 0

    for i in range(n):
        # حلقة تبدو وكأنها تكرار إضافي
        for j in range(n):
            if i == j:
                # عملية لوغاريتمية داخل حلقتين متداخلتين!
                steps = int(math.log2(n)) + 1 if n > 0 else 0
                temp = 0
                for _ in range(steps):
                    temp += arr[i]
                # قسمة على عدد الخطوات لإرجاع نفس القيمة
                total += temp // steps if steps > 0 else 0

    return total

```
### النسخة الضعيفة
الأمر: اختصر تعقسد هذا الكود

ملخص الرد: ______
تعقيد عشوائي
```python
def fast_sum(arr: list[int]) -> int:
    total = 0
    for x in arr:
        total += x
    return total

```

### النسخة المحسّنة
الأمر:تبسيط الكود باستخدام تقسيم وحل (Divide and Conquer) ______

ملخص الرد: ______
تعقيد حسب الخوارزمية المطلوبة
```python
def mysterious_sum_dnc(arr: list[int]) -> int:
    def helper(left: int, right: int) -> int:
        if left > right:
            return 0
        if left == right:
            return arr[left]

        mid = left + (right - left) // 2
        return helper(left, mid) + helper(mid + 1, right)

    return helper(0, len(arr) - 1)

```

 

### ما لاحظته وما عدّلته
______لم يتلبع خوارزمية محددة

### لماذا صار الأمر أفضل؟
______لانني حددت له نوع الخوارزيمة وماذا اريد
## 5. تتبّع خوارزمية البحث الثنائي (Binary Search) ومقارنة بين Gemini و ChatGPT
النماذج المقارنة: Gemini vs. ChatGPT

### النسخة الضعيفة
* **الأمر:** اشرحلي Binary Search
* **ملخص الرد:** أعطى شرحاً نظرياً عاماً وكوداً بسيطاً دون تتبّع خطوة بخطوة على مثال عملي، ودون معالجة الحالات الحدية مثل المصفوفة الفارغة أو تكرار العنصر.

### النسخة المحسّنة (إطار T-C-R-E-I)
* **الأمر:**
  * **T (المهمة والدور):** أنت مدرّس خوارزميات وهياكل بيانات في كلية الهندسة المعلوماتية، اشرح خوارزمية Binary Search لطلاب السنة الأولى بأسلوب منهجي واضح.
  * **C (السياق والقيود):** الشرح مخصص لمراجعة الامتحان، مع الالتزام بالتعقيد الزمني $O(\log n)$ والتعقيد المكاني $O(1)$ للنسخة التكرارية، وتجنّب الشرح العشوائي.
  * **R (المراجع والأمثلة):** استخدم المصفوفة المرتبة `[2, 5, 8, 12, 16, 23, 38, 56]` للبحث عن الرقم `23`، ووضّح الحالات الخاصة (مصفوفة فارغة، عنصر غير موجود، عنصر مكرر) مع جدول تتبّع للمؤشرات (`low`, `mid`, `high`).
  * **الصيغة المطلوبة:** شرح مختصر + جدول تتبّع الخطوات + كود Python نظيف مع تعليقات.

* **ملخص رد Gemini:** قدّم شرحاً منظماً مع جدول تتبّع دقيق لقيم `low` و`mid` و`high` في كل دورة، وغطّى الحالات الخاصة وكود Python مع تعليقات واضحة.
* **ملخص رد ChatGPT:** قدّم صياغة مباشرة وسريعة مع كود Python واضح، وركّز على فكرة تقسيم المجال إلى نصفين باختصار، لكن تفصيل الحالات الحدية وجدول التتبع كان أقل توسعاً.

#### جدول المقارنة بين النموذجين (Gemini vs. ChatGPT)

| معيار التقييم | رد Gemini | رد ChatGPT |
|---|---|---|
| **الالتزام بالدور والقيود** | التزم بالدور الأكاديمي وقيود التعقيد $O(\log n)$ و$O(1)$ بدقة | التزم بالقيود لكن بأسلوب مختصر وسريع |
| **تتبّع المثال خطوة بخطوة** | جدول تتبّع مفصل لقيم `low`, `mid`, `high` في كل خطوة | شرح الخطوات نصياً بإيجاز مع تفاصيل أقل في الجدول |
| **معالجة الحالات الحدية** | عالج المصفوفة الفارغة، العنصر المفقود، وأول ظهور للتكرار | ذكر الحالات الأساسية مع تفصيل أقل لحالة التكرار |
| **وضوح الكود والتعليقات** | كود منظم بتعليقات تعليمية مناسبة لمراجعة الامتحان | كود نظيف ومباشر وسهل القراءة |

### ما لاحظته وما عدّلته (Evaluate → Iterate)
* **الملاحظة:** في البداية لم يوضّح النموذج بدقة كيفية إيجاد أول ظهور للعنصر عند وجود تكرار، ولم يبرز شرط توقف الحلقة لتجنب حلقة لا نهائية.
* **التعديل:** أضفت شرطاً صريحاً لمعالجة تكرار العناصر وطلبت توضيح شرط انتهاء البحث عند غياب العنصر، ثم قارنت مخرجات Gemini و ChatGPT على نفس المعايير.

### لماذا صار الأمر أفضل؟
لأن تحديد الدور الأكاديمي، والقيود الرياضية، والمثال الرقمي المحدد، وصيغة جدول التتبّع، وحّد مقياس التقييم وجعل مخرجات النموذجين دقيقة ومباشرة ومناسبة للدراسة بدل شرح عام سطحي.

