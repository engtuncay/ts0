# TS to JS Converter

Bu proje, `src` klasöründeki TypeScript (.ts) dosyalarını JavaScript (.js) dosyalarına çevirir.

## Kurulum

```bash
pnpm install
```

## Kullanım

TypeScript dosyalarınızı proje kök dizinine veya `src` klasörüne koyun.

Derlemek için:

```bash
pnpm run build
```

Çıktılar `src` klasöründe, orijinal dosyaların yanında olacaktır.

### Browser'da Kullanım

Çevrilen JavaScript dosyaları ES2015 modülleridir. HTML'de şu şekilde yükleyebilirsiniz:

```html
<script type="module" src="src/index.js"></script>
<!-- veya kök dizindeki dosyalar için -->
<script type="module" src="main.js"></script>
```

`index.html` dosyasını tarayıcıda açarak test edebilirsiniz.