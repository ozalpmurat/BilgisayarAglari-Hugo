# AGENTS.md - Bilgisayar Ağları Hugo Site

## Project Overview

Bu proje, Bilgisayar Ağları (Computer Networks) dersi için oluşturulmuş bir Hugo statik sitesidir. BeautifulHugo teması kullanılmaktadır.

## Build Commands

### Development Server
```bash
hugo server -D
```
Geliştirme sunucusunu başlatır. Tarayıcıda `http://localhost:1313` adresinden erişilebilir.

### Production Build
```bash
hugo
```
Production build üretir. Çıktı `public/` klasörüne oluşturulur.

### Build Options
```bash
hugo --minify          # Minified HTML çıktısı
hugo --gc              # Build sonrası gereksiz dosyaları temizler
hugo -v                # Verbose output
```

### Create New Content
```bash
hugo new content/B01/dosya-adi.md
```

## Testing / Validation

Hugo projelerinde geleneksel test yoktur. Build validation için:

```bash
# Build ve hataları kontrol et
hugo 2>&1 | grep -i error

# Broken link kontrolü
grep -r 'href=' public/ | grep -v '^\s*#' | grep 'http' | head -20

# Kırık internal link kontrolü
grep -r 'href="/' public/ | grep -v 'mailto:'
```

## Code Style Guidelines

### Genel Kurallar

1. **Dosya Adlandırma**: Tümü küçük harf, kelimeler arası tire `-`
   - İyi: `tcp-protokolu.md`
   - Kötü: `TCP_Protokolu.md`

2. **Klasör Yapısı**: Modül bazlı organize edilmeli
   - Format: `content/<ModulKodu>/<DosyaAdi>.md`
   - Örnek: `content/B01/tcp-udp-karsilastirma.md`

### Markdown Standartları

1. **Başlık Seviyeleri**: Sıralı kullanım zorunludur
   ```
   # H1 - Sayfa başlığı (her dosyada bir tane)
   ## H2 - Bölüm başlığı
   ### H3 - Alt bölüm
   #### H4 - Detay
   ```

2. **Satır Uzunluğu**: Maksimum 120 karakter

3. **Boş Satırlar**: Başlık ile içerik arasında, paragraflar arasında 1 boş satır

4. **Kod Blokları**: Dil belirtimi zorunludur
   ```python
   def hello():
       print("Hello")
   ```

5. **Linkler**: Göreceli (relative) path kullanılmalı
   ```markdown
   [TCP Nedir?](../B01/tcp-nedir.md)
   ```

### Frontmatter Kuralları

YAML formatı kullanılır:

```yaml
---
title: 'TCP ve UDP Protokolleri'
date: 2026-04-03T16:56:53+03:00
draft: true
tags: ['ağ', 'tcp', 'udp']
categories: ['B01']
---
```

**Zorunlu Alanlar:**
- `title`: Sayfa başlığı
- `date`: Oluşturulma tarihi (ISO 8601)

**Opsiyonel Alanlar:**
- `draft`: true ise yayınlanmaz (publish için false yapın)
- `tags`: Etiketler dizisi (lowercase)
- `categories`: Kategoriler dizisi (B01 formatında)
- `author`: Yazar adı

### İçerik Kuralları

1. **Resimler**: `static/images/<konu>/<dosya>.png`
   - Markdown'da: `![Açıklama](/images/konu/dosya.png)`

2. **Dosya Boyutu**: Tek markdown dosyası 100KB'ı geçmemeli

3. **Kod Örnekleri**: Açıklayıcı yorum satırları eklenmeli

### Naming Conventions

| Öğe | Kural | Örnek |
|-----|-------|-------|
| Dosya | kebab-case | `tcp-el-sikasmasi.md` |
| Klasör | B önek + numara | `B01/`, `B02/` |
| Etiket | lowercase | `tcp`, `udp` |
| Kategori | B önek + numara | `B01`, `B02` |

## Shortcode Kullanımı

BeautifulHugo tema shortcode'ları:

```golang
{{</* details "Başlık" */>}}Gizli içerik{{</* /details */>}}
{{</* figure src="/images/network.png" caption="Ağ diyagramı" */>}}
{{</* mermaid */>}}graph TD; A-->B{{</* /mermaid */>}}
```

## Yapılmaması Gerekenler

1. **NOT**: `content/` dışında resim yükleme yapmayın
2. **NOT**: Frontmatter'da Türkçe karakter kullanmayın (alan adlarında)
3. **NOT**: Aynı klasör içinde duplicate slug kullanmayın
4. **NOT**: `draft: false` dosyaları silmeyin (önce düzenleyin)
5. **NOT**: hugo.toml theme satırını değiştirmeyin
6. **NOT**: Tema dosyalarını doğrudan değiştirmeyin

## Özel Durumlar

### Harici Bağlantılar
```markdown
[RFC 793](https://tools.ietf.org/html/rfc793)
```

### Dahili Bağlantılar
```markdown
[TCP Protokolü](../B01/tcp-nedir.md)
```

### Tablo Örneği
```markdown
| Katman | Protokol |
|-------|----------|
| Uygulama | HTTP, DNS |
| Taşıma | TCP, UDP |
| Ağ | IP |
```

## Workflow

1. Yeni içerik: `hugo new content/B01/dosya-adı.md`
2. Frontmatter'ı düzenle (title, date, tags, categories)
3. İçeriği yaz
4. Geliştirme: `hugo server -D`
5. Önizleme tarayıcıda (http://localhost:1313)
6. Build kontrol: `hugo 2>&1 | grep -i error`
7. Yayınlamak için `draft: false` yap