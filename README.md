# Django REST Framework. Server Side Rendering va Client (User) Side Rendering tushunchalari

> Ushbu maqolada zamonaviy veb-ilovalarning ikkita asosiy render qilish arxitekturasi — **Server Side Rendering (SSR)** va **Client Side Rendering (CSR)** — batafsil tahlil qilinadi hamda **Django REST Framework (DRF)** yordamida API qurish amaliy kodlar bilan ko'rsatiladi.

---

## Mundarija

1. [Kirish: HTML qayerda hosil bo'ladi?](#1-kirish-html-qayerda-hosil-boladi)
2. [HTTP so'rov-javob sikli](#2-http-sorov-javob-sikli)
3. [Server Side Rendering (SSR)](#3-server-side-rendering-ssr)
4. [Client Side Rendering (CSR / User Side Rendering)](#4-client-side-rendering-csr--user-side-rendering)
5. [SSR va CSR taqqoslash](#5-ssr-va-csr-taqqoslash)
6. [Django REST Framework nima uchun kerak?](#6-django-rest-framework-nima-uchun-kerak)
7. [DRF ni o'rnatish va sozlash](#7-drf-ni-ornatish-va-sozlash)
8. [Amaliy loyiha: Blog API](#8-amaliy-loyiha-blog-api)
9. [Serializer'lar chuqur tahlil](#9-serializerlar-chuqur-tahlil)
10. [View'lar: APIView dan ViewSet gacha](#10-viewlar-apiview-dan-viewset-gacha)
11. [Authentication va Permissions](#11-authentication-va-permissions)
12. [Pagination, Filtering, Search](#12-pagination-filtering-search)
13. [Bir loyihada SSR va CSR birga](#13-bir-loyihada-ssr-va-csr-birga)
14. [Frontend tomoni: API bilan ishlash](#14-frontend-tomoni-api-bilan-ishlash)
15. [Gibrid yondashuvlar: SSG, ISR, Hydration](#15-gibrid-yondashuvlar-ssg-isr-hydration)
16. [Qaysi birini tanlash kerak?](#16-qaysi-birini-tanlash-kerak)
17. [Xulosa](#17-xulosa)

---

## 1. Kirish: HTML qayerda hosil bo'ladi?

Har qanday veb-sahifa oxir-oqibat brauzerda **HTML** ko'rinishida namoyon bo'ladi. Butun bahs esa juda oddiy savol atrofida quriladi:

> **Bu HTML kim tomonidan va qayerda yig'iladi?**

Javob ikki xil bo'lishi mumkin:

| Javob | Nomi | Qisqacha |
|-------|------|----------|
| Serverda yig'iladi, brauzerga tayyor HTML keladi | **Server Side Rendering** | Klassik yondashuv |
| Brauzerda JavaScript yig'adi, serverdan faqat ma'lumot (JSON) keladi | **Client Side Rendering** | Zamonaviy SPA yondashuvi |

Django o'z-o'zidan **SSR** freymvorki sifatida yaratilgan: `render()` funksiyasi template'ni ma'lumot bilan to'ldirib, tayyor HTML qaytaradi. Ammo mobil ilovalar, React/Vue kabi SPA'lar va uchinchi tomon integratsiyalari paydo bo'lgach, serverdan **HTML emas, sof ma'lumot** talab qilina boshladi. Aynan shu ehtiyoj **Django REST Framework**ni dunyoga keltirdi.

---

## 2. HTTP so'rov-javob sikli

Ikkala arxitekturani tushunish uchun avval oddiy sikni eslaylik:

```
[Brauzer] ---- HTTP GET /articles/ ----> [Server]
[Brauzer] <--- HTTP 200 + Body --------- [Server]
```

Butun farq **Body**da nima kelishida:

**SSR javobi:**
```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8

<!DOCTYPE html>
<html>
  <body>
    <h1>Django haqida</h1>
    <p>Django — bu Python veb-freymvorki...</p>
  </body>
</html>
```

**CSR (API) javobi:**
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": 1,
  "title": "Django haqida",
  "body": "Django — bu Python veb-freymvorki..."
}
```

Birinchi holatda brauzer **hech narsa qilmasdan** shunchaki ko'rsatadi. Ikkinchi holatda brauzerdagi JavaScript bu JSON'ni olib, DOM elementlarini o'zi yasashi kerak.

---

## 3. Server Side Rendering (SSR)

### 3.1. Ta'rif

**Server Side Rendering** — bu sahifaning HTML kodi to'liq **server tomonida** shakllantirilib, brauzerga tayyor holda yuborilishi.

### 3.2. Ish jarayoni

```
1. Foydalanuvchi URL ga kiradi
2. Server so'rovni qabul qiladi
3. Server bazadan ma'lumot oladi (ORM)
4. Server template ni ma'lumot bilan to'ldiradi
5. Server tayyor HTML ni qaytaradi
6. Brauzer HTML ni darhol ekranga chizadi
```

### 3.3. Django'da SSR: to'liq misol

**`models.py`**

```python
from django.db import models
from django.contrib.auth.models import User


class Category(models.Model):
    name = models.CharField(max_length=100, unique=True)
    slug = models.SlugField(unique=True)

    class Meta:
        verbose_name_plural = "Categories"

    def __str__(self):
        return self.name


class Article(models.Model):
    STATUS_CHOICES = [
        ("draft", "Qoralama"),
        ("published", "Chop etilgan"),
    ]

    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    body = models.TextField()
    author = models.ForeignKey(User, on_delete=models.CASCADE, related_name="articles")
    category = models.ForeignKey(Category, on_delete=models.SET_NULL, null=True)
    status = models.CharField(max_length=10, choices=STATUS_CHOICES, default="draft")
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        ordering = ["-created_at"]

    def __str__(self):
        return self.title
```

**`views.py` (SSR)**

```python
from django.shortcuts import render, get_object_or_404
from .models import Article


def article_list(request):
    # 1. Ma'lumotni bazadan olamiz
    articles = Article.objects.filter(status="published").select_related("author", "category")

    # 2. Template ga uzatamiz — HTML SERVERDA yig'iladi
    return render(request, "blog/article_list.html", {"articles": articles})


def article_detail(request, slug):
    article = get_object_or_404(Article, slug=slug, status="published")
    return render(request, "blog/article_detail.html", {"article": article})
```

**`templates/blog/article_list.html`**

```html
{% extends "base.html" %}

{% block content %}
<h1>Maqolalar</h1>

<div class="articles">
  {% for article in articles %}
    <article class="card">
      <h2><a href="{% url 'article_detail' article.slug %}">{{ article.title }}</a></h2>
      <p class="meta">
        {{ article.author.username }} &middot;
        {{ article.created_at|date:"d.m.Y" }} &middot;
        {{ article.category.name|default:"Kategoriyasiz" }}
      </p>
      <p>{{ article.body|truncatewords:30 }}</p>
    </article>
  {% empty %}
    <p>Hozircha maqolalar yo'q.</p>
  {% endfor %}
</div>
{% endblock %}
```

Brauzerga yetib boradigan natija — **to'liq tayyor HTML**. JavaScript o'chirilgan bo'lsa ham sahifa ishlaydi.

### 3.4. SSR ning kuchli tomonlari

| Afzallik | Izoh |
|----------|------|
| **SEO** | Google bot HTML'ni darhol o'qiydi, JS ishlatishga hojat yo'q |
| **Tez birinchi ko'rinish (FCP)** | Foydalanuvchi kontentni darrov ko'radi |
| **Zaif qurilmalar** | Og'ir hisob-kitob serverda bo'ladi |
| **Sodda arxitektura** | Bitta loyiha, bitta til, bitta deploy |
| **Xavfsizlik** | Biznes-mantiq mijozga ochilmaydi |

### 3.5. SSR ning kamchiliklari

| Kamchilik | Izoh |
|-----------|------|
| **Har bosishda to'liq qayta yuklash** | Sahifa "miltillaydi" |
| **Serverga yuk** | Har so'rovda HTML render qilinadi |
| **Trafik ko'p** | HTML JSON'dan ancha "og'ir" |
| **Mobil ilova bilan qayta ishlatib bo'lmaydi** | Android/iOS ga HTML kerak emas |
| **Interaktivlik cheklangan** | Har o'zgarish uchun serverga borish kerak |

---

## 4. Client Side Rendering (CSR / User Side Rendering)

### 4.1. Ta'rif

**Client Side Rendering** (ba'zan **User Side Rendering** deb ham ataladi) — bu HTML'ning **foydalanuvchi brauzerida**, JavaScript yordamida shakllantirilishi. Server faqat **ma'lumot (JSON)** yuboradi.

### 4.2. Ish jarayoni

```
1. Foydalanuvchi URL ga kiradi
2. Server deyarli bo'sh HTML + JS bundle qaytaradi
3. Brauzer JS ni yuklab ishga tushiradi
4. JS API ga so'rov yuboradi (fetch/axios)
5. Server JSON qaytaradi
6. JS DOM ni yasaydi va ekranga chizadi
```

### 4.3. Boshlang'ich HTML

```html
<!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8">
  <title>Blog</title>
</head>
<body>
  <!-- Deyarli bo'sh! -->
  <div id="root"></div>
  <script src="/static/js/bundle.js"></script>
</body>
</html>
```

Sahifa manbaini (`Ctrl+U`) ochsangiz — hech qanday maqola matnini ko'rmaysiz. Bu CSR ning eng muhim belgisi.

### 4.4. CSR ning kuchli tomonlari

| Afzallik | Izoh |
|----------|------|
| **Silliq UX** | Sahifa qayta yuklanmaydi, faqat kerakli qism yangilanadi |
| **Serverga yuk kam** | Server faqat JSON beradi |
| **Bitta backend — ko'p klient** | Web + Android + iOS + Desktop |
| **Frontend/backend ajratilgan** | Jamoalar mustaqil ishlaydi |
| **Boy interaktivlik** | Real-time, drag-and-drop, animatsiyalar |

### 4.5. CSR ning kamchiliklari

| Kamchilik | Izoh |
|-----------|------|
| **SEO muammosi** | Ba'zi botlar JS ni ishga tushirmaydi |
| **Sekin birinchi yuklash** | JS bundle yuklanishi, parse bo'lishi kerak |
| **JS majburiy** | JS o'chiq bo'lsa sahifa bo'sh |
| **Murakkab arxitektura** | Ikkita loyiha, ikkita deploy, CORS, auth |
| **Zaif qurilmalarda sekin** | Hisob-kitob telefonda bajariladi |

---

## 5. SSR va CSR taqqoslash

| Mezon | SSR (Django Templates) | CSR (DRF + React/Vue) |
|-------|------------------------|------------------------|
| HTML qayerda yig'iladi | Serverda | Brauzerda |
| Serverdan keladigan format | `text/html` | `application/json` |
| Birinchi kontent (FCP) | ⚡ Tez | 🐢 Sekin |
| Keyingi navigatsiya | 🐢 To'liq reload | ⚡ Bir zumda |
| SEO | ✅ A'lo | ⚠️ Qo'shimcha ish talab qiladi |
| Serverga yuk | Yuqori | Past |
| Mobil ilova bilan ulashish | ❌ Yo'q | ✅ Ha |
| JS o'chiq bo'lsa | ✅ Ishlaydi | ❌ Ishlamaydi |
| Rivojlantirish murakkabligi | Past | Yuqori |
| Kesh qilish | Sahifa darajasida | API darajasida |

---

## 6. Django REST Framework nima uchun kerak?

Faraz qilaylik, biz JSON qaytarmoqchimiz. Buni sof Django bilan ham qilish mumkin:

```python
from django.http import JsonResponse
from .models import Article


def article_list_api(request):
    articles = Article.objects.filter(status="published")
    data = []
    for a in articles:
        data.append({
            "id": a.id,
            "title": a.title,
            "body": a.body,
            "author": a.author.username,
            "created_at": a.created_at.isoformat(),
        })
    return JsonResponse(data, safe=False)
```

Ishlaydi. Lekin endi quyidagilarni **qo'lda** yozishga to'g'ri keladi:

- POST/PUT so'rovlarni parse qilish va **validatsiya**
- Xatoliklarni to'g'ri formatda qaytarish
- Autentifikatsiya (Token, JWT)
- Ruxsatlar (permissions)
- Sahifalash (pagination)
- Filtrlash va qidiruv
- HTTP status kodlarini boshqarish
- Nested (ichma-ich) obyektlarni serializatsiya qilish
- API dokumentatsiyasi

**Django REST Framework** aynan shularning barchasini tayyor holda beradi.

### DRF ning asosiy komponentlari

```
┌─────────────────────────────────────────────────────┐
│                    HTTP Request                      │
└────────────────────────┬────────────────────────────┘
                         ▼
┌─────────────────────────────────────────────────────┐
│  Router  →  URL ni View ga yo'naltiradi              │
└────────────────────────┬────────────────────────────┘
                         ▼
┌─────────────────────────────────────────────────────┐
│  Authentication  →  Kim so'rayapti?                  │
│  Permission      →  Unga ruxsat bormi?               │
│  Throttling      →  Juda ko'p so'rayaptimi?          │
└────────────────────────┬────────────────────────────┘
                         ▼
┌─────────────────────────────────────────────────────┐
│  View / ViewSet  →  Biznes mantiq                    │
└────────────────────────┬────────────────────────────┘
                         ▼
┌─────────────────────────────────────────────────────┐
│  Serializer  →  Model ⇄ JSON  +  Validatsiya         │
└────────────────────────┬────────────────────────────┘
                         ▼
┌─────────────────────────────────────────────────────┐
│  Renderer  →  JSON / BrowsableAPI                    │
└────────────────────────┬────────────────────────────┘
                         ▼
                  HTTP Response
```

---

## 7. DRF ni o'rnatish va sozlash

### 7.1. O'rnatish

```bash
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate

pip install django
pip install djangorestframework
pip install django-filter
pip install djangorestframework-simplejwt
pip install django-cors-headers
```

### 7.2. Loyiha yaratish

```bash
django-admin startproject config .
python manage.py startapp blog
```

### 7.3. `settings.py`

```python
INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",

    # Uchinchi tomon
    "rest_framework",
    "django_filters",
    "corsheaders",

    # O'z ilovalarimiz
    "blog",
]

MIDDLEWARE = [
    "corsheaders.middleware.CorsMiddleware",       # eng yuqorida bo'lishi kerak
    "django.middleware.security.SecurityMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django.contrib.messages.middleware.MessageMiddleware",
    "django.middleware.clickjacking.XFrameOptionsMiddleware",
]

# --- DRF sozlamalari ---
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework_simplejwt.authentication.JWTAuthentication",
        "rest_framework.authentication.SessionAuthentication",
    ],
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.IsAuthenticatedOrReadOnly",
    ],
    "DEFAULT_PAGINATION_CLASS": "rest_framework.pagination.PageNumberPagination",
    "PAGE_SIZE": 10,
    "DEFAULT_FILTER_BACKENDS": [
        "django_filters.rest_framework.DjangoFilterBackend",
        "rest_framework.filters.SearchFilter",
        "rest_framework.filters.OrderingFilter",
    ],
    "DEFAULT_THROTTLE_CLASSES": [
        "rest_framework.throttling.AnonRateThrottle",
        "rest_framework.throttling.UserRateThrottle",
    ],
    "DEFAULT_THROTTLE_RATES": {
        "anon": "100/hour",
        "user": "1000/hour",
    },
}

# --- JWT sozlamalari ---
from datetime import timedelta

SIMPLE_JWT = {
    "ACCESS_TOKEN_LIFETIME": timedelta(minutes=30),
    "REFRESH_TOKEN_LIFETIME": timedelta(days=7),
    "ROTATE_REFRESH_TOKENS": True,
    "BLACKLIST_AFTER_ROTATION": True,
}

# --- CORS (frontend boshqa domenda bo'lsa) ---
CORS_ALLOWED_ORIGINS = [
    "http://localhost:3000",
    "http://127.0.0.1:5173",
]
```

> **Eslatma:** `CORS_ALLOW_ALL_ORIGINS = True` ni faqat lokal ishlab chiqishda ishlating. Production'da hech qachon!

---

## 8. Amaliy loyiha: Blog API

Yuqoridagi `Article` va `Category` modellaridan foydalanamiz. Endi ularga **Comment** modelini qo'shamiz:

```python
class Comment(models.Model):
    article = models.ForeignKey(Article, on_delete=models.CASCADE, related_name="comments")
    author = models.ForeignKey(User, on_delete=models.CASCADE)
    text = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ["-created_at"]

    def __str__(self):
        return f"{self.author.username}: {self.text[:30]}"
```

```bash
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
```

---

## 9. Serializer'lar chuqur tahlil

**Serializer** — DRF ning yuragi. U ikki vazifani bajaradi:

1. **Serialization**: Python obyekti → JSON (o'qish uchun)
2. **Deserialization + Validation**: JSON → Python obyekti (yozish uchun)

### 9.1. Oddiy `Serializer`

```python
from rest_framework import serializers


class CategorySerializer(serializers.Serializer):
    id = serializers.IntegerField(read_only=True)
    name = serializers.CharField(max_length=100)
    slug = serializers.SlugField()

    def create(self, validated_data):
        return Category.objects.create(**validated_data)

    def update(self, instance, validated_data):
        instance.name = validated_data.get("name", instance.name)
        instance.slug = validated_data.get("slug", instance.slug)
        instance.save()
        return instance
```

### 9.2. `ModelSerializer` — qisqa va qulay yo'l

```python
class CategorySerializer(serializers.ModelSerializer):
    class Meta:
        model = Category
        fields = ["id", "name", "slug"]
```

Xuddi shu natija, lekin 20 qator o'rniga 4 qator. `create()` va `update()` avtomatik yaratiladi.

### 9.3. To'liq `serializers.py`

```python
from django.contrib.auth.models import User
from rest_framework import serializers
from .models import Article, Category, Comment


class AuthorSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = ["id", "username", "first_name", "last_name"]


class CategorySerializer(serializers.ModelSerializer):
    article_count = serializers.IntegerField(source="article_set.count", read_only=True)

    class Meta:
        model = Category
        fields = ["id", "name", "slug", "article_count"]


class CommentSerializer(serializers.ModelSerializer):
    author = AuthorSerializer(read_only=True)

    class Meta:
        model = Comment
        fields = ["id", "author", "text", "created_at"]
        read_only_fields = ["created_at"]

    def create(self, validated_data):
        # Muallif va maqolani view dan olamiz
        validated_data["author"] = self.context["request"].user
        return super().create(validated_data)


class ArticleListSerializer(serializers.ModelSerializer):
    """Ro'yxat uchun — yengil, faqat kerakli maydonlar"""
    author = serializers.StringRelatedField()
    category = serializers.StringRelatedField()
    comment_count = serializers.SerializerMethodField()

    class Meta:
        model = Article
        fields = ["id", "title", "slug", "author", "category", "comment_count", "created_at"]

    def get_comment_count(self, obj):
        return obj.comments.count()


class ArticleDetailSerializer(serializers.ModelSerializer):
    """Batafsil ko'rish uchun — nested obyektlar bilan"""
    author = AuthorSerializer(read_only=True)
    category = CategorySerializer(read_only=True)
    category_id = serializers.PrimaryKeyRelatedField(
        queryset=Category.objects.all(),
        source="category",
        write_only=True,
        required=False,
    )
    comments = CommentSerializer(many=True, read_only=True)

    class Meta:
        model = Article
        fields = [
            "id", "title", "slug", "body", "status",
            "author", "category", "category_id",
            "comments", "created_at", "updated_at",
        ]
        read_only_fields = ["author", "created_at", "updated_at"]

    # --- Maydon darajasidagi validatsiya ---
    def validate_title(self, value):
        if len(value.strip()) < 5:
            raise serializers.ValidationError("Sarlavha kamida 5 ta belgidan iborat bo'lishi kerak.")
        return value

    # --- Obyekt darajasidagi validatsiya ---
    def validate(self, attrs):
        if attrs.get("status") == "published" and len(attrs.get("body", "")) < 100:
            raise serializers.ValidationError({
                "body": "Chop etish uchun matn kamida 100 ta belgidan iborat bo'lishi kerak."
            })
        return attrs
```

### 9.4. Serializer'ni interaktiv sinash

```python
# python manage.py shell
>>> from blog.models import Article
>>> from blog.serializers import ArticleListSerializer

# Serialization: obyekt → dict
>>> article = Article.objects.first()
>>> serializer = ArticleListSerializer(article)
>>> serializer.data
{'id': 1, 'title': 'Django haqida', 'slug': 'django-haqida', ...}

# Deserialization: dict → obyekt
>>> data = {"title": "Yangi", "slug": "yangi", "body": "matn..."}
>>> s = ArticleDetailSerializer(data=data)
>>> s.is_valid()
False
>>> s.errors
{'title': [ErrorDetail(string="Sarlavha kamida 5 ta belgidan...", code='invalid')]}
```

---

## 10. View'lar: APIView dan ViewSet gacha

DRF da bir xil vazifani turli abstraksiya darajasida yozish mumkin. Quyida **eng past darajadan eng yuqorisiga** qarab ko'ramiz.

### 10.1. `@api_view` — funksiyaga asoslangan

```python
from rest_framework.decorators import api_view
from rest_framework.response import Response
from rest_framework import status
from django.shortcuts import get_object_or_404


@api_view(["GET", "POST"])
def article_list(request):
    if request.method == "GET":
        articles = Article.objects.filter(status="published")
        serializer = ArticleListSerializer(articles, many=True)
        return Response(serializer.data)

    elif request.method == "POST":
        serializer = ArticleDetailSerializer(data=request.data)
        if serializer.is_valid():
            serializer.save(author=request.user)
            return Response(serializer.data, status=status.HTTP_201_CREATED)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)


@api_view(["GET", "PUT", "DELETE"])
def article_detail(request, pk):
    article = get_object_or_404(Article, pk=pk)

    if request.method == "GET":
        return Response(ArticleDetailSerializer(article).data)

    elif request.method == "PUT":
        serializer = ArticleDetailSerializer(article, data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)

    elif request.method == "DELETE":
        article.delete()
        return Response(status=status.HTTP_204_NO_CONTENT)
```

### 10.2. `APIView` — klassga asoslangan

```python
from rest_framework.views import APIView
from rest_framework.permissions import IsAuthenticatedOrReadOnly


class ArticleListAPIView(APIView):
    permission_classes = [IsAuthenticatedOrReadOnly]

    def get(self, request):
        articles = Article.objects.filter(status="published")
        serializer = ArticleListSerializer(articles, many=True)
        return Response(serializer.data)

    def post(self, request):
        serializer = ArticleDetailSerializer(data=request.data, context={"request": request})
        serializer.is_valid(raise_exception=True)
        serializer.save(author=request.user)
        return Response(serializer.data, status=status.HTTP_201_CREATED)
```

### 10.3. Generic View'lar

```python
from rest_framework import generics


class ArticleListCreateView(generics.ListCreateAPIView):
    queryset = Article.objects.filter(status="published")
    serializer_class = ArticleListSerializer

    def get_serializer_class(self):
        if self.request.method == "POST":
            return ArticleDetailSerializer
        return ArticleListSerializer

    def perform_create(self, serializer):
        serializer.save(author=self.request.user)


class ArticleDetailView(generics.RetrieveUpdateDestroyAPIView):
    queryset = Article.objects.all()
    serializer_class = ArticleDetailSerializer
    lookup_field = "slug"
```

Mavjud generic klasslar:

| Klass | Metodlar |
|-------|----------|
| `ListAPIView` | GET (ro'yxat) |
| `CreateAPIView` | POST |
| `RetrieveAPIView` | GET (bitta) |
| `UpdateAPIView` | PUT, PATCH |
| `DestroyAPIView` | DELETE |
| `ListCreateAPIView` | GET, POST |
| `RetrieveUpdateDestroyAPIView` | GET, PUT, PATCH, DELETE |

### 10.4. `ViewSet` — eng yuqori abstraksiya

```python
from rest_framework import viewsets, filters
from rest_framework.decorators import action
from django_filters.rest_framework import DjangoFilterBackend
from .permissions import IsAuthorOrReadOnly


class ArticleViewSet(viewsets.ModelViewSet):
    queryset = Article.objects.select_related("author", "category").prefetch_related("comments")
    permission_classes = [IsAuthorOrReadOnly]
    lookup_field = "slug"

    filter_backends = [DjangoFilterBackend, filters.SearchFilter, filters.OrderingFilter]
    filterset_fields = ["category__slug", "status", "author__username"]
    search_fields = ["title", "body"]
    ordering_fields = ["created_at", "title"]

    def get_serializer_class(self):
        if self.action == "list":
            return ArticleListSerializer
        return ArticleDetailSerializer

    def get_queryset(self):
        qs = super().get_queryset()
        # Anonim foydalanuvchi faqat chop etilganlarni ko'radi
        if not self.request.user.is_authenticated:
            return qs.filter(status="published")
        return qs

    def perform_create(self, serializer):
        serializer.save(author=self.request.user)

    # --- Qo'shimcha maxsus endpoint ---
    @action(detail=True, methods=["post"], permission_classes=[permissions.IsAuthenticated])
    def add_comment(self, request, slug=None):
        article = self.get_object()
        serializer = CommentSerializer(data=request.data, context={"request": request})
        serializer.is_valid(raise_exception=True)
        serializer.save(article=article)
        return Response(serializer.data, status=status.HTTP_201_CREATED)

    @action(detail=False, methods=["get"])
    def popular(self, request):
        qs = self.get_queryset().annotate(
            c=models.Count("comments")
        ).order_by("-c")[:5]
        serializer = ArticleListSerializer(qs, many=True)
        return Response(serializer.data)
```

### 10.5. Router va URL'lar

**`blog/urls.py`**

```python
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from . import views

router = DefaultRouter()
router.register(r"articles", views.ArticleViewSet, basename="article")
router.register(r"categories", views.CategoryViewSet, basename="category")

urlpatterns = [
    path("", include(router.urls)),
]
```

**`config/urls.py`**

```python
from django.contrib import admin
from django.urls import path, include
from rest_framework_simplejwt.views import TokenObtainPairView, TokenRefreshView

urlpatterns = [
    path("admin/", admin.site.urls),

    # SSR sahifalar
    path("", include("blog.web_urls")),

    # API (CSR uchun)
    path("api/v1/", include("blog.urls")),

    # Autentifikatsiya
    path("api/v1/auth/token/", TokenObtainPairView.as_view(), name="token_obtain_pair"),
    path("api/v1/auth/token/refresh/", TokenRefreshView.as_view(), name="token_refresh"),

    # DRF browsable API login
    path("api-auth/", include("rest_framework.urls")),
]
```

Router avtomatik yaratadigan URL'lar:

```
GET    /api/v1/articles/               → list
POST   /api/v1/articles/               → create
GET    /api/v1/articles/{slug}/        → retrieve
PUT    /api/v1/articles/{slug}/        → update
PATCH  /api/v1/articles/{slug}/        → partial_update
DELETE /api/v1/articles/{slug}/        → destroy
POST   /api/v1/articles/{slug}/add_comment/  → maxsus action
GET    /api/v1/articles/popular/       → maxsus action
```

---

## 11. Authentication va Permissions

### 11.1. Autentifikatsiya turlari

| Tur | Qachon ishlatiladi |
|-----|--------------------|
| `SessionAuthentication` | Bir xil domendagi web-ilova |
| `TokenAuthentication` | Oddiy mobil ilova |
| `JWTAuthentication` | SPA, mikroservis, mobil (eng keng tarqalgan) |
| `BasicAuthentication` | Faqat test uchun |

### 11.2. JWT bilan ishlash

**Token olish:**

```bash
curl -X POST http://localhost:8000/api/v1/auth/token/ \
  -H "Content-Type: application/json" \
  -d '{"username": "aziz", "password": "parol123"}'
```

**Javob:**

```json
{
  "refresh": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "access": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Himoyalangan endpoint'ga murojaat:**

```bash
curl http://localhost:8000/api/v1/articles/ \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

### 11.3. Maxsus permission yozish

**`permissions.py`**

```python
from rest_framework import permissions


class IsAuthorOrReadOnly(permissions.BasePermission):
    """
    O'qish — hammaga.
    O'zgartirish/o'chirish — faqat muallifga.
    """
    message = "Siz faqat o'z maqolangizni tahrirlashingiz mumkin."

    def has_permission(self, request, view):
        if request.method in permissions.SAFE_METHODS:
            return True
        return request.user and request.user.is_authenticated

    def has_object_permission(self, request, view, obj):
        if request.method in permissions.SAFE_METHODS:
            return True
        return obj.author == request.user
```

### 11.4. Ro'yxatdan o'tish endpoint'i

```python
class RegisterSerializer(serializers.ModelSerializer):
    password = serializers.CharField(write_only=True, min_length=8)
    password2 = serializers.CharField(write_only=True)

    class Meta:
        model = User
        fields = ["username", "email", "password", "password2"]

    def validate(self, attrs):
        if attrs["password"] != attrs["password2"]:
            raise serializers.ValidationError({"password": "Parollar mos kelmadi."})
        return attrs

    def create(self, validated_data):
        validated_data.pop("password2")
        return User.objects.create_user(**validated_data)


class RegisterView(generics.CreateAPIView):
    serializer_class = RegisterSerializer
    permission_classes = [permissions.AllowAny]
```

---

## 12. Pagination, Filtering, Search

### 12.1. Maxsus pagination

```python
from rest_framework.pagination import PageNumberPagination


class StandardPagination(PageNumberPagination):
    page_size = 10
    page_size_query_param = "page_size"
    max_page_size = 100
```

Natija:

```json
{
  "count": 57,
  "next": "http://localhost:8000/api/v1/articles/?page=3",
  "previous": "http://localhost:8000/api/v1/articles/?page=1",
  "results": [ ... ]
}
```

### 12.2. FilterSet

```python
import django_filters
from .models import Article


class ArticleFilter(django_filters.FilterSet):
    created_after = django_filters.DateFilter(field_name="created_at", lookup_expr="gte")
    created_before = django_filters.DateFilter(field_name="created_at", lookup_expr="lte")
    title = django_filters.CharFilter(lookup_expr="icontains")

    class Meta:
        model = Article
        fields = ["category", "status", "author"]
```

```python
class ArticleViewSet(viewsets.ModelViewSet):
    filterset_class = ArticleFilter
    ...
```

Foydalanish:

```
GET /api/v1/articles/?category=3&created_after=2025-01-01&search=django&ordering=-created_at&page=2
```

### 12.3. N+1 muammosi

CSR arxitekturada API tezligi kritik. Eng ko'p uchraydigan xato:

```python
# ❌ Yomon — har bir maqola uchun alohida so'rov
queryset = Article.objects.all()

# ✅ Yaxshi — bitta JOIN
queryset = Article.objects.select_related("author", "category").prefetch_related("comments__author")
```

`select_related` — ForeignKey/OneToOne uchun (JOIN).
`prefetch_related` — ManyToMany va teskari FK uchun (alohida so'rov + Python'da birlashtirish).

---

## 13. Bir loyihada SSR va CSR birga

Eng amaliy yechim — **ikkalasini birgalikda** ishlatish. Masalan:

- **SEO muhim sahifalar** (maqola matni, katalog) → SSR
- **Interaktiv qismlar** (izohlar, like, filter) → CSR (API orqali)

**`web_urls.py` (SSR)**

```python
from django.urls import path
from . import web_views

urlpatterns = [
    path("", web_views.article_list, name="article_list"),
    path("<slug:slug>/", web_views.article_detail, name="article_detail"),
]
```

**`web_views.py`**

```python
def article_detail(request, slug):
    article = get_object_or_404(
        Article.objects.select_related("author", "category"),
        slug=slug, status="published"
    )
    # Maqola matni SSR — SEO uchun
    # Izohlar esa JS orqali API dan yuklanadi
    return render(request, "blog/article_detail.html", {"article": article})
```

**`article_detail.html`**

```html
{% extends "base.html" %}

{% block content %}
<!-- SSR qismi: bot ham, foydalanuvchi ham darrov ko'radi -->
<article>
  <h1>{{ article.title }}</h1>
  <p class="meta">{{ article.author.username }} · {{ article.created_at|date:"d.m.Y" }}</p>
  <div class="body">{{ article.body|linebreaks }}</div>
</article>

<!-- CSR qismi: izohlar JS orqali yuklanadi -->
<section id="comments">
  <h2>Izohlar</h2>
  <div id="comment-list">Yuklanmoqda...</div>

  <form id="comment-form">
    <textarea name="text" required placeholder="Fikringizni yozing..."></textarea>
    <button type="submit">Yuborish</button>
  </form>
</section>

<script>
  const SLUG = "{{ article.slug }}";
</script>
<script src="{% static 'js/comments.js' %}"></script>
{% endblock %}
```

---

## 14. Frontend tomoni: API bilan ishlash

### 14.1. Vanilla JavaScript (fetch)

**`static/js/comments.js`**

```javascript
const API = "/api/v1";

async function loadComments() {
  const box = document.getElementById("comment-list");
  try {
    const res = await fetch(`${API}/articles/${SLUG}/`);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);

    const article = await res.json();
    renderComments(article.comments);
  } catch (err) {
    box.innerHTML = `<p class="error">Izohlarni yuklab bo'lmadi: ${err.message}</p>`;
  }
}

function renderComments(comments) {
  const box = document.getElementById("comment-list");

  if (!comments.length) {
    box.innerHTML = "<p>Hali izoh yo'q. Birinchi bo'ling!</p>";
    return;
  }

  // DOM BRAUZERDA yasalmoqda — bu CSR
  box.innerHTML = comments.map(c => `
    <div class="comment">
      <strong>${escapeHtml(c.author.username)}</strong>
      <time>${new Date(c.created_at).toLocaleDateString("uz-UZ")}</time>
      <p>${escapeHtml(c.text)}</p>
    </div>
  `).join("");
}

function escapeHtml(str) {
  const div = document.createElement("div");
  div.textContent = str;
  return div.innerHTML;
}

document.getElementById("comment-form").addEventListener("submit", async (e) => {
  e.preventDefault();
  const text = e.target.text.value.trim();
  if (!text) return;

  const res = await fetch(`${API}/articles/${SLUG}/add_comment/`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "Authorization": `Bearer ${localStorage.getItem("access")}`,
    },
    body: JSON.stringify({ text }),
  });

  if (res.status === 201) {
    e.target.reset();
    loadComments();
  } else if (res.status === 401) {
    alert("Izoh qoldirish uchun tizimga kiring.");
  } else {
    const err = await res.json();
    alert("Xatolik: " + JSON.stringify(err));
  }
});

loadComments();
```

### 14.2. React bilan CSR

```jsx
import { useState, useEffect } from "react";

const API = "http://localhost:8000/api/v1";

export default function ArticleList() {
  const [articles, setArticles] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  const [page, setPage] = useState(1);
  const [hasNext, setHasNext] = useState(false);

  useEffect(() => {
    let cancelled = false;

    async function fetchArticles() {
      setLoading(true);
      try {
        const res = await fetch(`${API}/articles/?page=${page}`);
        if (!res.ok) throw new Error("Server xatoligi");
        const data = await res.json();
        if (!cancelled) {
          setArticles(data.results);
          setHasNext(Boolean(data.next));
          setError(null);
        }
      } catch (e) {
        if (!cancelled) setError(e.message);
      } finally {
        if (!cancelled) setLoading(false);
      }
    }

    fetchArticles();
    return () => { cancelled = true; };
  }, [page]);

  if (loading) return <p>Yuklanmoqda...</p>;
  if (error) return <p style={{ color: "crimson" }}>Xatolik: {error}</p>;

  return (
    <div>
      <h1>Maqolalar</h1>
      {articles.map(a => (
        <article key={a.id}>
          <h2>{a.title}</h2>
          <p>{a.author} · {a.comment_count} izoh</p>
        </article>
      ))}

      <button disabled={page === 1} onClick={() => setPage(p => p - 1)}>Oldingi</button>
      <span> {page} </span>
      <button disabled={!hasNext} onClick={() => setPage(p => p + 1)}>Keyingi</button>
    </div>
  );
}
```

### 14.3. Token'ni avtomatik yangilash (interceptor)

```javascript
async function apiFetch(url, options = {}) {
  const access = localStorage.getItem("access");

  let res = await fetch(url, {
    ...options,
    headers: { ...options.headers, "Authorization": `Bearer ${access}` },
  });

  // Access token muddati tugagan bo'lsa — refresh qilamiz
  if (res.status === 401) {
    const refreshed = await fetch(`${API}/auth/token/refresh/`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ refresh: localStorage.getItem("refresh") }),
    });

    if (refreshed.ok) {
      const { access: newAccess } = await refreshed.json();
      localStorage.setItem("access", newAccess);
      res = await fetch(url, {
        ...options,
        headers: { ...options.headers, "Authorization": `Bearer ${newAccess}` },
      });
    } else {
      window.location.href = "/login";
    }
  }

  return res;
}
```

> **Xavfsizlik eslatmasi:** `localStorage` XSS hujumiga zaif. Ishonchliroq yechim — refresh token'ni `HttpOnly` cookie'da saqlash.

---

## 15. Gibrid yondashuvlar: SSG, ISR, Hydration

SSR va CSR o'rtasidagi tanlov bugungi kunda "yo u, yo bu" emas. Oraliq variantlar:

| Yondashuv | Mohiyati | Misol |
|-----------|----------|-------|
| **SSG** (Static Site Generation) | HTML build vaqtida bir marta yaratiladi | Hujjatlar, blog |
| **ISR** (Incremental Static Regeneration) | SSG + belgilangan vaqtda qayta yaratish | E-commerce katalog |
| **SSR + Hydration** | Server HTML beradi, keyin JS uni "jonlantiradi" | Next.js, Nuxt |
| **Islands Architecture** | Sahifa asosan statik, faqat ayrim "orollar" interaktiv | Astro |
| **HTMX / Unpoly** | Server HTML fragmentlarini qaytaradi, JS almashtiradi | Django + HTMX |

### 15.1. Django + HTMX — SSR ning zamonaviy ko'rinishi

HTMX SPA hissiyotini beradi, lekin barcha render server tomonida qoladi:

```html
<div id="comments" 
     hx-get="/comments/{{ article.slug }}/" 
     hx-trigger="load"
     hx-swap="innerHTML">
  Yuklanmoqda...
</div>

<form hx-post="/comments/{{ article.slug }}/" 
      hx-target="#comments" 
      hx-swap="beforeend">
  {% csrf_token %}
  <textarea name="text"></textarea>
  <button>Yuborish</button>
</form>
```

```python
def comment_fragment(request, slug):
    article = get_object_or_404(Article, slug=slug)
    # HTML FRAGMENT qaytaradi, JSON emas
    return render(request, "blog/_comments.html", {"comments": article.comments.all()})
```

Bu yerda JSON ham, React ham yo'q — lekin sahifa qayta yuklanmaydi.

---

## 16. Qaysi birini tanlash kerak?

### SSR ni tanlang, agar:

- ✅ SEO — loyihaning hayotiy ehtiyoji (blog, yangiliklar, e-commerce)
- ✅ Kontent asosan **o'qish uchun**, interaktivlik kam
- ✅ Jamoa kichik, frontend dasturchi yo'q
- ✅ Foydalanuvchilar sekin internet/zaif qurilmalarda
- ✅ Tez ishga tushirish kerak (MVP)

### CSR + DRF ni tanlang, agar:

- ✅ Bitta backend **bir nechta klientga** xizmat qiladi (web + mobil)
- ✅ Ilova juda interaktiv (dashboard, chat, redaktor, CRM)
- ✅ Frontend va backend jamoalari alohida
- ✅ SEO muhim emas (admin panel, ichki tizim, SaaS kabinet)
- ✅ Real-time yangilanishlar kerak

### Gibridni tanlang, agar:

- ✅ Loyihada ham ochiq (SEO kerak), ham yopiq (interaktiv) qismlar bor
- ✅ Marketing sahifalari SSR, foydalanuvchi kabineti CSR

### Amaliy qaror daraxti

```
SEO kerakmi?
├── HA
│   ├── Interaktivlik ko'pmi?
│   │   ├── HA  → SSR + Hydration (Next.js) yoki Django + HTMX
│   │   └── YO'Q → Toza SSR (Django Templates) yoki SSG
│   └──
└── YO'Q
    ├── Mobil ilova bo'ladimi?
    │   ├── HA  → DRF API + CSR (majburiy)
    │   └── YO'Q → Ikkalasi ham mumkin, jamoa ko'nikmasiga qarang
```

---

## 17. Xulosa

**Server Side Rendering** va **Client Side Rendering** — bir-birining raqibi emas, balki turli vazifalar uchun mo'ljallangan ikki vositadir.

Asosiy fikrlar:

1. **SSR** — HTML serverda yig'iladi. Tez ko'rinadi, SEO kuchli, sodda. Lekin har navigatsiyada sahifa qayta yuklanadi va faqat brauzer uchun mos.

2. **CSR** — HTML brauzerda yig'iladi, serverdan JSON keladi. Silliq UX, bitta backend ko'p klientga xizmat qiladi. Lekin birinchi yuklash sekin va SEO qo'shimcha ish talab qiladi.

3. **Django REST Framework** — CSR arxitekturasining backend qismini qurish uchun sanoat standarti. Serializer'lar, ViewSet'lar, autentifikatsiya, permissions, pagination va filtrlashni tayyor holda beradi.

4. **Serializer** — DRF ning yuragi: model bilan JSON o'rtasidagi ko'prik hamda validatsiya darvozasi.

5. **ViewSet + Router** — CRUD API ni bir necha qator kodda yaratish imkonini beradi, lekin kerak bo'lganda `APIView` darajasiga tushib to'liq nazoratni qo'lga olish mumkin.

6. Zamonaviy loyihalarda ko'pincha **gibrid** yondashuv qo'llaniladi: SEO muhim sahifalar SSR, interaktiv qismlar API orqali CSR.

7. Tanlov texnologiya modasiga emas, **loyiha talablariga** (SEO, klientlar soni, interaktivlik darajasi, jamoa tarkibi) asoslanishi kerak.

---

## Foydali resurslar

| Resurs | Havola |
|--------|--------|
| Django rasmiy hujjatlari | https://docs.djangoproject.com/ |
| Django REST Framework | https://www.django-rest-framework.org/ |
| Simple JWT | https://django-rest-framework-simplejwt.readthedocs.io/ |
| django-filter | https://django-filter.readthedocs.io/ |
| HTMX | https://htmx.org/ |
| drf-spectacular (OpenAPI docs) | https://drf-spectacular.readthedocs.io/ |

---

## Ilova: Tez ma'lumotnoma (Cheat Sheet)

### HTTP status kodlari

| Kod | Ma'nosi | Qachon |
|-----|---------|--------|
| 200 | OK | Muvaffaqiyatli GET/PUT |
| 201 | Created | Muvaffaqiyatli POST |
| 204 | No Content | Muvaffaqiyatli DELETE |
| 400 | Bad Request | Validatsiya xatosi |
| 401 | Unauthorized | Token yo'q yoki noto'g'ri |
| 403 | Forbidden | Token bor, lekin ruxsat yo'q |
| 404 | Not Found | Obyekt topilmadi |
| 429 | Too Many Requests | Throttling |
| 500 | Server Error | Serverdagi xato |

### Serializer maydon turlari

```python
serializers.CharField(max_length=100, required=False, allow_blank=True)
serializers.IntegerField(min_value=0, max_value=100)
serializers.BooleanField(default=False)
serializers.DateTimeField(format="%d.%m.%Y %H:%M")
serializers.EmailField()
serializers.SlugField()
serializers.ImageField()
serializers.SerializerMethodField()          # hisoblanadigan maydon
serializers.StringRelatedField()             # __str__() natijasi
serializers.PrimaryKeyRelatedField(queryset=...)
serializers.HyperlinkedRelatedField(view_name=...)
serializers.SlugRelatedField(slug_field="slug", queryset=...)
```

### Tez-tez ishlatiladigan buyruqlar

```bash
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
python manage.py shell
python manage.py test
python manage.py collectstatic
```
