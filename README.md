# Lexicon — şəxsi dil öyrənmə sistemi

GitHub Pages + Supabase Free üzərində işləmək üçün hazırlanmış, local-first PWA.

## Hazır funksiyalar
- Söz bazası: əlavə etmə, redaktə, silmə, axtarış və dil/kateqoriya/səviyyə filtrləri.
- İfadələr: çoxsözlü ifadələr, idiomlar, fel birləşmələri, nümunə və izahlar.
- Qrammatika: dil, səviyyə, kateqoriya, izah, nümunələr və şəxsi qeyd.
- Kolleksiyalar: materialları mövzu üzrə qruplaşdırmaq.
- Test: flip-card, yazılı cavab, qarışıq, gündəlik təkrar və çətin material; hər iki istiqamət.
- Təkrar alqoritmi: cavab nəticəsinə görə intervalı artırıb-azaldan sadə adaptiv sistem.
- Statistika: test sayı, dəqiqlik, aktiv gün seriyası, dil üzrə material, yaddaş vəziyyəti.
- Lokal yaddaş: brauzerdə saxlanma, offline shell və JSON ehtiyat nüsxəsi.
- Supabase Auth və cədvəllərə RLS vasitəsilə istifadəçi məlumatlarının qorunması.

## Quraşdırma

### 1. Supabase
1. Supabase-də yeni Free layihə yarat.
2. SQL Editor aç və `supabase-schema.sql` faylının hamısını icra et.
3. Authentication → Providers bölməsində Email aktiv olsun.
4. Authentication → URL Configuration bölməsində GitHub Pages ünvanını Site URL və Redirect URL kimi əlavə et (məsələn `https://istifadeci.github.io/lexicon/`).
5. Project Settings → API bölməsindən Project URL və publishable key (və ya legacy anon public key) götür.

### 2. Konfiqurasiya
1. `supabase-config.js.example` faylının adını `supabase-config.js` et.
2. İçindəki URL və açarı öz layihə məlumatlarınla əvəz et.
3. `supabase-config.js` faylını GitHub-a yüklə. Bu açar brauzerdə görünəcək; buna görə yalnız publishable/anon açar istifadə edilməlidir. `service_role` və secret açarını heç vaxt istifadə etmə.

### 3. GitHub Pages
1. Bu qovluqdakı faylları GitHub repository-nin kök qovluğuna yüklə.
2. Repository → Settings → Pages → Deploy from a branch → `main` / `root` seç.
3. Yaranan Pages ünvanını aç. HTTPS tələb olunur ki, PWA və Service Worker işləsin.

## Məlumatların saxlanması
- Hesab açmadan da tətbiq işləyir; məlumatlar həmin brauzerin localStorage yaddaşında qalır.
- Hesaba daxil olduqda lokal məlumatlar buludla birləşdirilib Supabase-ə yazılır.
- JSON ixracını vaxtaşırı endirərək ayrıca backup saxla.
- Brauzer məlumatlarını təmizləməzdən əvvəl JSON backup götür.

## Vacib qeydlər
- Offline istifadə üçün tətbiqi ən azı bir dəfə internetlə açmaq lazımdır.
- Supabase JavaScript SDK və Google Fonts internet olduqda yüklənir; lokal söz bazası və test funksiyaları SDK olmadan da işləyir.
- Supabase Free planının limitləri və siyasətləri dəyişə bilər.
- İlk versiya sadə interval təkrar alqoritmindən istifadə edir; FSRS kimi daha mürəkkəb modelə sonradan keçmək mümkündür.
- Məlumat sinxronizasiyası eyni ID üzrə upsert edir. Birdən çox cihazda eyni qeydi paralel redaktə etdikdə son yazılan versiya üstün ola bilər. Əhəmiyyətli məlumat üçün JSON backup saxla.

## Söz və tərcümə daxil etmə
- Söz/ifadə və onun tərcüməsi əlavə etmə formasında yan-yana yerləşir.
- Bir neçə alternativ tərcüməni vergül, nöqtəli vergül və ya yeni sətirlə ayırmaq olar.
- Nümunə cümlə sahəsi yalnız öyrənilən dildəki nümunə üçündür; ayrıca nümunə tərcüməsi sahəsi yoxdur.
