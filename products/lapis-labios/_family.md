---
family: lapis-labios
title: Lápis para Lábios
product_type: Lápis para Lábios
status: dna-v1
preferred_tracks: [T1-product-hero, T2-texture-macro]
blocked_tracks: [T5-face-proof]
handles:
  - lapis-labios-caramelo
  - lapis-labios-chocolate
  - lapis-labios-magenta
---

# Lápis para Lábios — DNA de família

Lápis gel labial preto slim. Tons: Caramelo, Chocolate, Magenta. Também aparece nos Lip Combos.

## Packaging (lock visual)

| Elemento | Lock |
|----------|------|
| **Corpo** | Preto matte slim |
| **Texto** | Vertical gold: `LÁPIS PARA LÁBIOS` + monograma LF gold |
| **Color tip** | Extremidade inferior na cor do tom |
| **Cap** | Preto curto ao lado (packshot solo) |
| **Ponta** | Afiação cônica na cor |

**Diferença vs lápis olhos:** texto **LÁBIOS** (não OLHOS); nos combos o lápis costuma aparecer **horizontal** com texto horizontal.

## Claims família

- Fórmula gel: textura macia cremosa
- Pigmentação intensa; longa duração; resistência à água; sem borrar
- Contornar, preencher ou esfumar
- Não resseca, não craquela
- Apontar só com apontador de maquiagem lâmina fina

## Prompt anchors (EN)

```
LF PRO lip pencil identity lock: matte black pencil, gold text "LÁPIS PARA LÁBIOS", gold LF monogram, color tip matching shade, sharpened tip, black cap beside. Off-white background. Photorealistic.
```

## LOCK — Ponta (validado pelo cliente 2026-12-01)

A ponta **não é de lápis comum**. Em escada, a partir do corpo:
1. Corpo preto fosco termina num **degrau**;
2. **Colar preto curto em tronco de cone** (mais estreito que o corpo), com **filete claro fino** na borda inferior e na superior;
3. **Ponta pequena cônica na cor do tom** saindo do colar.

Nunca: madeira clara exposta, cone longo contínuo de lápis apontado, grafite cinza.

**No prompt NÃO usar as palavras "lápis"/"pencil"** (puxam lápis genérico). Descrever como "slim product" + ponta em escada acima, e mandar copiar o texto impresso letra a letra do packshot. Mais confiável ainda: usar um **recorte só da ponta** do packshot `01.png` como referência extra.

## Anti-patterns

- Não confundir com lápis de olhos
- Não omitir color tip
- Não inventar tons além de Caramelo/Chocolate/Magenta
- **Não perder acentos no texto** — falha observada (2026-09-08): "LAPIS PARA LABIOS" sem acento; correto é sempre **LÁPIS PARA LÁBIOS**
- **Não inventar frisos/anéis dourados no corpo** — falha observada; o corpo é liso, só tem o texto vertical + monograma, nada de hardware metálico extra

## Notas V1

- Solo: layout vertical 01
- Em combos: layout horizontal — reutilizar DNA
