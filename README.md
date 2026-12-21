# De Onde Vem a Luz — WebAR

Experiência interativa de **Realidade Aumentada na Web (WebAR)** que apresenta, de forma lúdica, o caminho da energia elétrica desde a hidrelétrica até a casa das pessoas: **Usina → Transmissão → Subestação → Distribuição → Casa**.

Funciona diretamente no navegador do celular (Chrome no Android e Safari no iOS), **sem instalar aplicativo**, combinando **A-Frame**, **MindAR** (`maxTrack: 1`) e modelos 3D leves em formato `.glb` (`Z-up`).

- **Repositório:** `https://github.com/lbarbatto/deondevemaluz`
- **Demo (GitHub Pages):** `https://lbarbatto.github.io/deondevemaluz/`

---

## Como a experiência funciona

A atividade usa uma **folha A4 paisagem** ilustrada em perspectiva alta (ângulo de leitura entre **35° e 45°**) e **5 cartas individuais** encaixáveis sobre o relevo:

1. **Folha A4 base (sem cartas):** ao apontar a câmera para a paisagem vazia, surge um símbolo de interrogação 3D giratório (`interrogacao.glb`).
2. **Cartas individuais:** ao apontar para cada carta separadamente, o respectivo estágio da rede elétrica aparece em 3D no centro da carta.
3. **Folha A4 composta (todas as 5 cartas nos nichos corretos):** ao reunir as 5 etapas sobre a folha base, é revelado o circuito completo conectado (`circuito.glb`), com pulsos luminosos percorrendo o trajeto da usina até a casa.

Em vez de rastrear várias cartas simultaneamente (o que consome mais bateria e processamento no celular), o projeto mantém **`maxTrack: 1`** e trata cada estado como um alvo independente dentro do mesmo arquivo `targets.mind`.

---

## Mapa de alvos (`targets.mind`)

O arquivo `targets.mind` reúne **7 imagens compiladas** na ordem abaixo:

| `targetIndex` | Alvo físico | Modelo 3D | Papel na cena |
| :---: | :--- | :--- | :--- |
| `0` | Folha A4 base (sem cartas) | `interrogacao.glb` | Símbolo `?` 3D giratório |
| `1` | Folha A4 composta (5 cartas posicionadas) | `circuito.glb` | Cadeia completa ligada com fluxo de energia |
| `2` | Carta 1 — Usina hidrelétrica | `usina.glb` | Barragem, vertedouro, casa de força e turbina |
| `3` | Carta 2 — Transmissão | `transmissao.glb` | Duas torres treliçadas e cabos suspensos |
| `4` | Carta 3 — Subestação | `substacao.glb` | Transformadores, isoladores e barramento |
| `5` | Carta 4 — Distribuição | `distribuicao.glb` | Dois postes com cruzetas, transformador e fiação |
| `6` | Carta 5 — Casa | `casa.glb` | Residência com janelas iluminadas |

> **Atenção ao nome do arquivo da subestação:** na raiz do repositório o arquivo está salvo como `substacao.glb` (sem a letra `e`). Como servidores Linux diferenciam cada caractere, o caminho configurado em `index.html` deve corresponder exatamente ao nome do arquivo na pasta.

---

## Estrutura do repositório

Todos os arquivos ficam diretamente na raiz da branch `main` para resolução por caminho relativo (`./`) no GitHub Pages:

```text
deondevemaluz/
├── index.html          # Cena A-Frame + MindAR, controles de câmera e lista de alvos
├── targets.mind        # 7 alvos de rastreamento compilados (targetIndex 0 a 6)
├── interrogacao.glb    # Alvo 0: símbolo "?" 3D
├── circuito.glb        # Alvo 1: circuito completo conectado com animação de fluxo
├── usina.glb           # Alvo 2: usina hidrelétrica
├── transmissao.glb     # Alvo 3: torres de transmissão
├── substacao.glb       # Alvo 4: subestação elétrica
├── distribuicao.glb    # Alvo 5: postes de distribuição
├── casa.glb            # Alvo 6: residência
└── README.md
```

---

## Tecnologias e bibliotecas

- **[A-Frame 1.5.0](https://aframe.io)** — estrutura declarativa WebGL/3D.
- **[MindAR 1.2.5](https://jsdelivr.net)** — rastreamento de imagem no navegador (`imageTargetSrc: ./targets.mind; maxTrack: 1`).
- **[aframe-extras 7.4.0](https://jsdelivr.net)** — reprodução das animações embutidas nos `.glb` via `animation-mixer`.
- **glTF 2.0 binário (`.glb`) em `Z-up`** — modelos compactos com cores por vértice (`COLOR_0`), sem texturas externas e com base apoiada em `z = 0`.

---

## Impressão e uso físico

- **Folha A4 (paisagem, 297 × 210 mm):** imprima em **papel fosco** (`offset` 120 g ou 180 g). Evite papel brilhante ou laminação brilho, pois o reflexo direto apaga os pontos de rastreamento.
- **Cartas individuais:** imprima em papel rígido fosco (**240 g a 300 g**) e corte exatamente na linha externa da moldura usada na compilação do `targets.mind`.
- **Iluminação e ângulo:** use luz ambiente difusa e segure o celular em inclinação aproximada de **35° a 45°**.
- **Navegador:** abra o link HTTPS (ou o QR Code) diretamente no **Chrome (Android)** ou **Safari (iOS)**, evitando navegadores embutidos de aplicativos sociais.
- **Troca de alvo (`maxTrack: 1`):** como o MindAR mantém apenas um alvo travado por vez, desvie a câmera por um instante ou toque em **Reescanear** no canto superior direito depois de posicionar todas as cartas sobre a folha A4.

---

## Como rodar localmente

A câmera (`getUserMedia`) e o carregamento de `targets.mind` / `.glb` exigem **HTTPS** (ou `localhost` no computador):

1. Suba um servidor estático na raiz do projeto:
   ```bash
   python3 -m http.server 8080
   ```
2. Para testar no celular pela rede externa com HTTPS, exponha a porta usando o [Cloudflare Tunnel](https://cloudflare.com):
   ```bash
   cloudflared tunnel --url http://localhost:8080
   ```
3. Abra a URL `https://...trycloudflare.com` no navegador do celular e toque em **Iniciar câmera**.

---

## Como atualizar os alvos ou modelos 3D

- **Trocar um modelo `.glb`:** exporte em glTF 2.0 binário (`Z-up`), com base em `z = 0` e centro em `(0, 0, 0)`, mantendo o mesmo nome de arquivo na raiz do repositório. Caso altere a escala na lista `ALVOS` dentro do `index.html`, lembre que o `circuito.glb` possui largura maior que os modelos individuais (use escala menor, como `0.16 0.16 0.16`, para caber dentro da moldura A4).
- **Recompilar `targets.mind`:** envie as 7 imagens recortadas exatamente como serão impressas no [compilador do MindAR](https://github.io) na ordem `0` a `6`, baixe o arquivo gerado e substitua `targets.mind` na raiz.
- **Publicação (GitHub Pages):** em **Settings → Pages → Build and deployment**, mantenha **Deploy from a branch**, branch `main` e pasta `/ (root)`. Suba `targets.mind` e os `.glb` como arquivos normais (sem Git LFS).

---

## Diagnóstico rápido

| Sintoma | Causa mais comum | Como resolver |
| :--- | :--- | :--- |
| Tela preta ou vídeo oculto | Fundo opaco cobrindo o `<video>` da câmera | Manter `background: transparent` em `html, body` e `video { z-index: -2 !important; }` |
| Erro `404` em alvo ou modelo | Diferença de nome ou maiúsculas/minúsculas | Conferir os nomes exatos na raiz (`targets.mind`, `substacao.glb`, etc.) |
| `mindar-image-system` indefinido | CDN incompleto ou início antes do evento `loaded` | Conferir as URLs completas `.js` no `<head>` e aguardar `cena.hasLoaded` |
| Continua no alvo `0` após montar as 5 cartas | Trava natural do modo `maxTrack: 1` | Afastar a câmera por um instante ou tocar em **Reescanear** |
