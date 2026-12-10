# Galeria — Vida Flores II

Galeria de imagens e plantas do Condomínio Residencial Vida Flores II, injetada no 3DVista e hospedada no AWS S3.

## URLs de produção

| Arquivo | URL |
|---------|-----|
| Galeria | `https://skylineip.s3.sa-east-1.amazonaws.com/Tour+Virtual/MERIT/galeria-vida-flores2/index.html` |
| Localização | `https://skylineip.s3.sa-east-1.amazonaws.com/Tour+Virtual/MERIT/galeria-vida-flores2/localizacao.html` |
| Script  | `https://skylineip.s3.sa-east-1.amazonaws.com/Tour+Virtual/MERIT/galeria-vida-flores2/inject.js` |

- **S3:** `s3://skylineip/Tour Virtual/MERIT/galeria-vida-flores2/`
- **GitHub:** https://github.com/LuizUltratour/galeria-merit-vida-flores2

## Estrutura

```
index.html              galeria (auto-suficiente)
localizacao.html        mapa do Google em tela inteira
inject.js               loader para o 3DVista
deploy.ps1              sync para o S3
generate_thumbs.ps1     gera assets/thumbs (1200px) e assets/large (2560px)
assets/
  logo.png, bg.png      marca e fundo
  close-*, voltar-*, proximo-*   botões (normal, hover, pressed)
  IMAGENS/              áreas comuns
  PLANTAS HUMANIZADAS/  casa, perspectivas e plantas
```

## Conteúdo

A lista de imagens fica em `ITEMS`, no `index.html`: categoria, título, caminho e extensão.
A categoria é definida ali, não pela pasta: `empreendimento`, `lazer`, `casa` ou `plantas`.
O S3 diferencia maiúsculas e minúsculas, então o caminho precisa ser idêntico ao do arquivo.

Depois de adicionar ou trocar imagens:

```powershell
./generate_thumbs.ps1
./deploy.ps1
```

## 3DVista

JavaScript global do projeto:

```js
(function(){
  var s = document.createElement('script');
  s.src = 'https://skylineip.s3.sa-east-1.amazonaws.com/Tour+Virtual/MERIT/galeria-vida-flores2/inject.js?v=' + Date.now();
  document.head.appendChild(s);
})();
```

Nos hotspots ou botões:

```js
GaleriaImagens(1);  // abre (0 fecha)
GaleriaPlantas(1);  // abre (0 fecha)
GaleriaLocalizacao(1);  // mapa (0 fecha)
```

`video-gallery.html` e `diferenciais.html` vieram do projeto base, não têm conteúdo para este
empreendimento e não são publicados no S3.
