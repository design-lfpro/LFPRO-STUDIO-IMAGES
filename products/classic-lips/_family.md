---
family: classic-lips
handles: ['classic-lips-wine', 'classic-lips-spice', 'classic-lips-rose', 'classic-lips-carmim', 'classic-lips-bloom', 'classic-lips-amber']
preferred_tracks: [T1-product-hero, T2-texture-macro]
blocked_tracks: [T5-face-proof]
status: dna-v1-scaffold
updated: 2026-08-06
---

# Família `classic-lips`

## Packaging lock (base)

Classic lipstick bullet packaging LF PRO black/gold language; bullet color is hero; see each 01.webp

**Fonte da verdade:** `assets/products/{handle}/01.*` de cada SKU.  
Detalhamento fino por imagem deve enriquecer esta ficha (passada vision).

## LOCK — Tampa e bala (validado pelo cliente 2026-12-01)

| Parte | Lock |
|---|---|
| **Tampa (cap)** | Tubo preto brilhante. Dourado **somente na extremidade superior fechada** (topo inteiro dourado + filete no topo). **A borda aberta de baixo da tampa NÃO tem faixa/aro dourado.** Monograma LF dourado + "LF PRO" na lateral. |
| **Filete dourado visto com o batom fechado** | Pertence à **base** (anel dourado do corpo), **não** à tampa. |
| **Corpo aberto** | Base preta brilhante + cilindro dourado espelhado. |
| **Bala** | **Uma única face chanfrada plana**; o monograma LF fica **em relevo, tom sobre tom, dentro de moldura arredondada nessa face**. Nada de letras na lateral, nada de ponta arredondada. Ref. aprovada: `ref-bala-classic-lips-carmim-recorte` (Magnific). |

Prompt (EN), sempre incluir:
```
cap: glossy black tube, gold ONLY on its closed top end (whole top disc gold); the open bottom edge of the cap has NO gold band or rim.
bullet: one single slanted flat face with the tone-on-tone LF monogram embossed in a rounded frame on that face; no letters on the side.
```

## Prompt anchor família (EN)

```
exact LF PRO Classic Lips lipstick packaging from reference, correct bullet color, gold black brand cues, match reference photo 1:1, preserve LF PRO gold black branding, no redesign
```

## Anti-patterns

- Logo errado, packaging genérico, tom/cor de produto errado, full-face T5
