<p align="center"><a href="#english">English</a> · <a href="#arabic">العربية</a></p>

<a id="english"></a>

# Wazuh SIEM Home Lab

A home security operations lab built on an Apple Silicon (M4) Mac with Docker Desktop. The goal is to collect logs from lab machines, detect attacks, and investigate alerts as a SOC analyst would.

**Stack:** Wazuh 4.12.0 (manager, indexer, dashboard), Docker Compose, Kali Linux VM (UTM), Metasploitable 2 VM (UTM)

## Progress

| Checkpoint | Status |
|---|---|
| 2. Deploy Wazuh single-node on Docker (ARM64) | Done |
| 3. Install a Wazuh agent on the Kali VM | In progress |
| 4. Detection tests: SSH brute force, file integrity, port scans | Next |
| 5. Write up incidents and map them to MITRE ATT&CK | Next |

## Problems solved

- **No ARM64 images.** Wazuh 4.12.0 images are built for amd64 only, so pulls failed on the M4. I added `platform: linux/amd64` to the three services so they run under Docker Desktop emulation ([patch](patches/single-node-arm64.patch)).
- **Certificate generator bug.** The generator made the certificates folder read-only and failed to copy the manager root CA. I restored write permissions and created `root-ca-manager.pem` and `.key` from the root CA.
- **Verification.** All three containers healthy with zero restarts, indexer cluster health green (100% of shards active), manager API returning a valid JWT, and the dashboard reachable over HTTPS.

![Wazuh dashboard overview](screenshots/01-dashboard-overview.png)

## Reproduce

```bash
git clone https://github.com/wazuh/wazuh-docker.git
cd wazuh-docker && git checkout v4.12.0
git apply ../patches/single-node-arm64.patch
cd single-node
docker compose -f generate-indexer-certs.yml run --rm generator
docker compose up -d
```

> Change every default password before connecting the lab to any network. Lab IP addresses and credentials are deliberately kept out of this public page.

---

<a id="arabic"></a>

<div dir="rtl" align="right">

# مختبر Wazuh للمراقبة الأمنية

مختبر منزلي لعمليات الأمن، بنيته على جهاز Mac بمعالج Apple M4 باستخدام Docker Desktop. والهدف منه جمع السجلات من أجهزة المختبر، واكتشاف الهجمات، وتحليل التنبيهات كما يفعل محلل مركز العمليات الأمنية.

**المكونات:** Wazuh 4.12.0 (المدير، والفهرس، ولوحة العرض)، وDocker Compose، وجهاز Kali Linux افتراضي، وجهاز Metasploitable 2 افتراضي.

## مراحل العمل

| المرحلة | الحالة |
|---|---|
| 2. تشغيل Wazuh على Docker لمعالج ARM64 | مكتملة |
| 3. تثبيت وكيل Wazuh على جهاز Kali | قيد التنفيذ |
| 4. اختبارات الاكتشاف: تخمين كلمات مرور SSH، وسلامة الملفات، وفحص المنافذ | التالية |
| 5. توثيق الحوادث وربطها بإطار MITRE ATT&CK | التالية |

## المشكلات التي حللتها

- **عدم توفر نسخة لمعالج ARM64:** نسخ Wazuh 4.12.0 مبنية لمعالجات amd64 فقط، فتعذّر تنزيلها على M4. فأضفت الإعداد `platform: linux/amd64` إلى الخدمات الثلاث لتعمل بالمحاكاة داخل Docker Desktop.
- **خلل في مولّد الشهادات:** جعل المولّد مجلد الشهادات للقراءة فقط، ولم ينسخ شهادة الجذر الخاصة بالمدير. فأعدت صلاحيات الكتابة، وأنشأت الملفين `root-ca-manager.pem` و`.key` من شهادة الجذر.
- **التحقق:** الحاويات الثلاث تعمل بلا إعادة تشغيل، وحالة الفهرس سليمة بنسبة 100%، وواجهة المدير تعيد رمز دخول صحيحًا، ولوحة العرض تعمل عبر HTTPS.

> يجب تغيير جميع كلمات المرور الافتراضية قبل ربط المختبر بأي شبكة. وقد حُذفت عناوين أجهزة المختبر وبيانات الدخول من هذه الصفحة عمدًا.

</div>
