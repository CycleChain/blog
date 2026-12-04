---
title: "LLM'lerin UX Denetim Kör Noktalarını Kapatmak: lawofux Açık Kaynak Agent Skill"
date: 2026-12-04T02:45:00+03:00
author: "Fatih Mert Doğancan"
draft: false
description: "30 Laws of UX ilkesini 35+ hakemli HCI ve 2024–2026 arXiv makalesiyle, canlı DOM sondasıyla, OpenCV ekran görüntüsü parçalayıcıyla ve --extend çerçeve eklentileriyle birleştiren açık kaynak CycleChain/lawofux-skill."
tags: ["ux", "hci", "yapay-zeka", "agent-skills", "arxiv", "wcag", "opencv", "açık-kaynak", "imgui", "shadcn"]
categories: ["yapay-zeka"]
slug: "lawofux-kanit-temelli-ux-ve-ajan-arayuzleri"
cover:
  image: "images/lawofux-skill-cover.png"
  alt: "CycleChain lawofux-skill: Laws of UX, HCI ve arXiv kanıtlı UI/UX denetim skill'i"
  caption: "CycleChain/lawofux-skill — 30 Laws of UX, 35+ doğrulanmış HCI/arXiv makalesi ve canlı DOM UX sondası"
  relative: false
images:
  - "images/lawofux-skill-cover.png"
---

{{< toc-accordion >}}

## Sorun: Yapay Zekâ Neden Sıklıkla Kötü UX Denetimi Yapar?

Bir yapay zekâ kodlama ajanına ekran görüntüsü verip "bu ekranın UX'ini denetle" dediğinizde genellikle tanıdık üç hata ortaya çıkar:

1. **Dogmatik yasa ezberi:** "Miller Yasasına göre menüde en fazla 7 öğe olmalı" veya "Hick Yasasına göre seçenek sayısını 3'e indir" gibi bağlamdan kopuk hükümler.
2. **Ölçülmemiş iddia uydurma:** Yalnızca ekran görüntüsüne bakarak tıklama alanı, klavye odak sırası, ekran okuyucu davranışı veya "dönüşümü %25 artırır" gibi doğrulanamayan tahminler.
3. **Kör noktalar:** Zhong, McDonald ve Hsieh'in ([arXiv:2507.02306](https://arxiv.org/abs/2507.02306)) gösterdiği gibi çok-kipli LLM'ler tek ekrandaki yerleşim hatalarında yüksek tutarlılık yakalasa da **ekranlar arası akış tutarlılığında, bileşen geleneklerinde, kullanıcı kontrolünde ve tıklama gerektiren çalışma zamanı davranışlarında** ([Bian ve diğerleri, arXiv:2508.14104](https://arxiv.org/abs/2508.14104)) kör nokta taşır.

Bu açığı kapatmak için geliştirdiğimiz [`CycleChain/lawofux-skill`](https://github.com/CycleChain/lawofux-skill) paketini MIT lisansıyla açık kaynak olarak yayınladık.

- **GitHub Deposu:** https://github.com/CycleChain/lawofux-skill
- **Canlı Etkileşimli Demo & DOM Sondası:** https://cyclechain.github.io/lawofux-skill/
- **Tek Komutla Kurulum:** `npx skills add CycleChain/lawofux-skill`

## 1. Dört Katmanlı Kanıt Disiplini

`lawofux`, her önemli bulguyu dört kanıt sınıfından biriyle etiketlemeyi zorunlu kılar: **Gözlem**, **Ölçüm**, **Hipotez** ve **Doğrulanamadı**.

Ajan, ekran görüntüsünden klavye odak sırasını veya gerçek dokunma hedefini ölçmüş gibi yazamaz; bunları açıkça *Doğrulanamadı* diye işaretler. Şiddet (`S4–S0`), kapsam, güven ve uygulama maliyeti birbirine çarpılıp yapay bir "UX puanı" üretilmez; her boyut ayrı raporlanır.

## 2. Klasik Yasaların Ötesinde: 35+ Hakemli HCI ve 2024–2026 arXiv Kaynağı

Jon Yablonski'nin [Laws of UX](https://lawsofux.com/) dizinindeki 30 ilkeyi temel alan skill (özgün metin veya posterleri kopyalamadan), klasik özetlerin sık yanlış yorumlandığı sınırları birincil araştırmalarla günceller:

- **Dokunmatik hedeflerde FFitts Law:** Bi, Li ve Zhai (CHI 2013), parmak dokunuşunun hız–doğruluktan bağımsız mutlak bir hassasiyet tabanı taşıdığını gösterir; mobilde küçük hedef hataları klasik Fitts tahmininin üstüne çıkar.
- **Menülerde görsel arama vs Hick-Hyman:** Cockburn, Gutwin ve Greenberg (CHI 2007), yeni kullanıcıların menüde logaritmik Hick-Hyman yerine doğrusal görsel arama yaptığını gösterir.
- **Ters estetik–kullanılabilirlik etkisi:** Hamborg ve diğerleri (2014), kötü kullanılabilirliğin kullanım sonrası algılanan estetiği aşağı çektiğini ("kullanılabilir olan güzeldir") raporlar.
- **Aldatıcı tasarım (Dark Patterns) denetimi:** Ticari 7 kategori / 15 tür ([Mathur ve diğerleri, arXiv:1907.07032](https://arxiv.org/abs/1907.07032)), 64 tür ontoloji (Gray ve diğerleri, CHI 2024), WCAG/EAA erişilebilirlik kesişimi ([Pellkvist ve diğerleri, arXiv:2604.15338](https://arxiv.org/abs/2604.15338)) ve 11 alt tür LLM diyalog karanlık örüntüsü ([Shi ve diğerleri, CHI 2026, arXiv:2509.10830](https://arxiv.org/abs/2509.10830)).
- **Otonom AI ve Ajan Arayüzleri (Agentic UI):** 18 İnsan–AI rehberi (Amershi ve diğerleri, CHI 2019), aşırı güven ve doğrulama maliyeti ([Buçinca ve diğerleri, arXiv:2102.09692](https://arxiv.org/abs/2102.09692); [Vasconcelos ve diğerleri, arXiv:2212.06823](https://arxiv.org/abs/2212.06823)) ve 695 gerçek olaydan türetilen 12 insan–ajan etkileşim arızası ([Wang ve diğerleri, arXiv:2611.00291](https://arxiv.org/abs/2611.00291)).

## 3. Tahmin Yerine Ölçüm: Bağımlılıksız Canlı DOM UX Sondası

Skill ile birlikte gelen [`scripts/dom_ux_probe.js`](https://github.com/CycleChain/lawofux-skill/blob/main/scripts/dom_ux_probe.js), sıfır dış bağımlılıkla hem tarayıcı `<script>`/DevTools/Playwright hem de Node 20/22 ortamlarında çalışır:

- WCAG 2.2 AA `24×24 CSS px` hedef boyutu ve 24px aralık çemberi çakışması + AAA `44×44` uyarısı,
- WCAG 2.2 sRGB bağıl parlaklık (`0.04045` eşiği) ve alfa birleştirmeli metin kontrastı (`4.5:1` / `3:1`),
- Etiketsiz form alanları, yalnızca placeholder içeren girdiler, pozitif `tabindex > 0`, `alt` eksik görseller, `320px` Reflow yatay taşması ve sessize alınmamış otomatik oynatma.

[Canlı demo sayfasında](https://cyclechain.github.io/lawofux-skill/) bozuk ve düzeltilmiş arayüzler arasında geçip sondayı tarayıcınızda anında çalıştırabilirsiniz.

## 4. Görsel Katman Ayrıştırma (OpenCV) ve `--extend` Eklenti Mimarisi (`v1.2.0`)

DOM erişimi olmayan yerel uygulamalar (Dear ImGui, SwiftUI, masaüstü/mobil ekran görüntüleri) için [`scripts/ui_vision_probe.py`](https://github.com/CycleChain/lawofux-skill/blob/main/scripts/ui_vision_probe.py) eklendi. OpenCV tabanlı sonda tek bir ekran görüntüsünü dört katmana ayırır:

- **Çevre / Chrome:** Üst/alt çubuklar, yan menüler ve güvenli kenar boşlukları.
- **Sınırlı Kapsayıcılar (Containers):** Kart, modal ve form kutularının yuvalanma derinliği, iç dolgu (`padding`) ve kardeş arası boşluk (`gap`) piksel ölçümleri.
- **İçerik Blokları:** Metin, medya ve küçük tıklama hedefi adayları (`small-widget-candidate`).
- **Görsel Karmaşıklık:** Boşluk oranı, kenar yoğunluğu ve belirginlik (salience) sıcak noktaları; ek olarak `--crop` ile kırpılmış parça PNG'leri ve etiketli çıktı (`annotated.png`).

Ayrıca yeni arayüz üretimi veya mevcut kod tabanında düzeltme yaparken `/lawofux --extend shadcn`, `--extend bootstrap`, `--extend imgui` veya herhangi bir kurulu UI skill adı (`--extend <skill>`) verilebilir. Böylece UX/HCI kısıtları birincil bileşen kütüphanesinin token ve yerel kurallarıyla birleşerek çalışır (`extensions/`).

## 5. Çok-Dilli Kopyala-Yapıştır Bileşenler (HTML, shadcn, Dear ImGui, SwiftUI)

Denetim raporunun kod aşamasında somutlaşması için sıfır derleme kurulumlu dört örnek bileşen de depoya eklendi:

- **Vanilla HTML + CSS + JS:** Sunucu hatasında geçerli alanları koruyan erişilebilir form.
- **React / Tailwind (shadcn tarzı):** `scoping → checkpoint → executing → done` akışlı, kaynak rozetli, Durdur ve Geri Al destekli AI ajan onay kapısı.
- **Dear ImGui (C++20):** Araç ve oyun motoru panelleri için DPI ölçekli hedef boyutu, `Undo` anlık görüntüsü, engellemesiz durum çubuğu ve ayrılmış Danger Zone.
- **SwiftUI:** `>= 44×44 pt` FFitts/HIG hedefleri, başparmak bölgesi birincil eylem ve VoiceOver etiketleri.

## Kurulum ve Katkı

```bash
npx skills add CycleChain/lawofux-skill
```

İngilizce çekirdek (`SKILL.md`, `references/hci-research-and-ai-ux.md`, `extensions/`, `scripts/`, `examples/`, `evals/`) ile küresel katkıya açıktır; istem diliniz Türkçe olduğunda ajan çıktıyı otomatik Türkçe üretir. Her PR öncesi `node --test scripts/dom_ux_probe.test.mjs && python3 -m unittest scripts/test_ui_vision_probe.py && node scripts/validate_skill.mjs` çalıştırmanız yeterlidir.
