# design.md — Diggy · Design System v2

> Documento de referência para IAs (e devs) que constroem componentes e telas do app Diggy em **React Native**.
> Fonte da verdade visual: Figma **Design System v2** — https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2
> Gerado a partir do Figma em 18/12/2026. Se o Figma e este arquivo discordarem, **o Figma vence**: avise o time para atualizar este arquivo.

---

## 0. Como usar este documento (leia primeiro)

Você é uma IA construindo UI em React Native para o Diggy. Siga esta ordem:

1. **Procure o componente no código.** Se já existe um componente do DS (Button, Badge, Card…), use-o. Não crie um novo parecido.
2. **Se o dev mandou um link do Figma**, leia o nó (Figma MCP `get_design_context` / `get_screenshot`). Traduza o que vier de lá para os tokens deste arquivo. Nunca copie hex, px ou fontes soltas do código gerado pelo Figma.
3. **Monte com tokens.** Cor, espaço, tamanho, raio, borda e texto vêm sempre de `theme.*`. Número solto só nas exceções listadas na seção 9.
4. **Siga as regras de layout** (seção 6). Elas valem para qualquer tela nova.
5. **Confira nos 4 temas/modos** (Bordô e Bordô escuro × Light e Dark) antes de entregar. Use o checklist da seção 10.
6. **Se algo não existe no DS** (um componente, uma cor, um estado), não invente: monte com o que existe e avise o dev, dizendo o que faltou.

### Regras de ouro (nunca quebre)

- **Nunca** use hex, rgb ou nomes de cor no código de tela. Só `theme.colors.*`.
- **Nunca** use primitivas (`bordo/500`, `warm/600`…). O código só conhece tokens semânticos.
- **Sem sombras.** O DS não tem nenhuma sombra/elevação. Separação = borda + fundo.
- **Sem transparência em fundos.** Única exceção: `bgOverlay` (fundo de modal). Desabilitado é por `opacity` no componente, não por cor.
- **Fonte única: Geist.** Todo texto usa um dos estilos de `theme.typography`.
- **Ícones: Lucide** (`lucide-react-native`), cor sempre por token `icon*`.
- **Mobile apenas:** não existem estados hover nem focus visual (exceto o foco de campo de texto). Não existe estado "pressionado" definido no DS (ver seção 9).
- **Tema e modo nunca viram prop de componente.** O componente lê `theme` do contexto; nada de `variant="dark"`.

---

## 1. Temas e modos

O DS tem **2 temas de marca × 2 modos**:

| | Light | Dark |
|---|---|---|
| **Bordô** | marca rosa-bordô viva (#D6135A) | mesma marca, fundo escuro |
| **Bordô escuro** | marca vinho (#4A0A2A) | vinho com ações em #971D5B |

- **Tema** = qual marca. No app: modo **Operação → Bordô**, modo **Gestão → Bordô escuro**.
- **Modo** = Light ou Dark. **Segue o modo do celular**: leia com `useColorScheme()` do React Native e troque na hora quando o usuário mudar a aparência do sistema. O app não tem opção própria de Light/Dark.
- Só os tokens de **marca** (tabela "Marca" na seção 2.1) mudam com o tema. Todos os outros mudam só com o modo.

### Estrutura do tema em código

Os nomes de código já estão definidos no Figma (campo *code syntax* de cada variável). Use exatamente estes caminhos:

```ts
theme.colors.bgPrimary        // cores (camelCase do nome do token)
theme.spacing.xl              // espaços
theme.spacing['2xl']          // chave que começa com número vai entre aspas
theme.size['5xl']             // larguras/alturas
theme.radius.lg               // raios
theme.borderWidth.xs          // espessuras de borda
theme.typography.bodyMediumSemibold  // estilos de texto (ver seção 3)
```

Regra de conversão: `bg-brand-subtle` → `theme.colors.bgBrandSubtle`; `spacing-md-plus` → `theme.spacing.mdPlus`.

---

## 2. Tokens

### 2.1 Cores (`theme.colors`)

67 tokens no padrão `papel-cor-nível` (estilo Atlassian):
- **papel**: `bg` (fundo), `text`, `icon`, `border`.
- **nível de intensidade**: (sem sufixo) = base · `-subtle` = suave · `-subtlest` = mais suave. "bold" não existe mais.
- **cores fixas**: `white` = sempre branco · `dark` = sempre escuro · `inverse` = oposto do fundo (troca com o modo) · `contrast` = contraste máximo com o fundo.

#### Marca (mudam com o tema e com o modo)

| Token | Código | Bordô · Light | Bordô · Dark | Bordô escuro · Light | Bordô escuro · Dark | Onde usar |
|---|---|---|---|---|---|---|
| `bg-header` | `theme.colors.bgHeader` | #D6135A | #D6135A | #4A0A2A | #4A0A2A | Header e áreas de marca no topo da tela. Para botões e seleção, use bg-brand. |
| `bg-brand` | `theme.colors.bgBrand` | #D6135A | #D6135A | #4A0A2A | #971D5B | Ações e seleção: botão primary, Checkbox, Radio e Switch ligados. |
| `bg-brand-contrast` | `theme.colors.bgBrandContrast` | #87143C | #87143C | #7E1D4E | #7E1D4E | Destaque sobre a marca: botão on-brand e Featured icon solid brand. |
| `bg-brand-subtle` | `theme.colors.bgBrandSubtle` | #FDCDE6 | #53041F | #F9D1EC | #4A0A2A | Fundo suave de marca: Featured icon subtle. |
| `bg-brand-subtlest` | `theme.colors.bgBrandSubtlest` | #FDF2F7 | #340213 | #FCF3F9 | #2E0519 | Fundo mais suave de marca: Badge, Avatar monogram, Date picker. |
| `text-brand` | `theme.colors.textBrand` | #D6135A | #F96DAF | #971D5B | #EE78C2 | Links e destaques de marca. |
| `icon-brand` | `theme.colors.iconBrand` | #D6135A | #F96DAF | #971D5B | #EE78C2 | Ícones de marca e ao lado de text-brand. |
| `border-brand` | `theme.colors.borderBrand` | #D6135A | #D6135A | #4A0A2A | #971D5B | Linhas fortes de marca: aba ativa, Loading, Slider. |
| `border-brand-subtle` | `theme.colors.borderBrandSubtle` | #FDCDE6 | #87143C | #F9D1EC | #7E1D4E | Contorno claro de marca: Badge brand. |

#### Background

| Token | Código | Light | Dark | Onde usar |
|---|---|---|---|---|
| `bg-primary` | `theme.colors.bgPrimary` | #FCF9FA | #0A0A0A | Fundo da tela. |
| `bg-secondary` | `theme.colors.bgSecondary` | #FFFFFF | #171717 | Cards e campos sobre o fundo da tela. |
| `bg-tertiary` | `theme.colors.bgTertiary` | #F5F2F3 | #262626 | Trilhos: Switch desligado, Slider e Progress bar. |
| `bg-overlay` | `theme.colors.bgOverlay` | #00000066 | #00000099 | Escurece a tela atrás de modais (única cor com transparência). |
| `bg-disabled` | `theme.colors.bgDisabled` | #F5F2F3 | #262626 | Checkbox/Radio desmarcado e desabilitado. |
| `bg-white` | `theme.colors.bgWhite` | #FFFFFF | #FFFFFF | Sempre branco: pino do Switch e do Slider, marcas de terceiros. |
| `bg-neutral` | `theme.colors.bgNeutral` | #4E3B43 | #A3A3A3 | Neutro forte: Featured icon solid. |
| `bg-neutral-subtle` | `theme.colors.bgNeutralSubtle` | #EBE6E8 | #404040 | Neutro suave: Featured icon subtle. |
| `bg-neutral-subtlest` | `theme.colors.bgNeutralSubtlest` | #F5F2F3 | #262626 | Neutro mais suave: Badge e botão secondary. |
| `bg-success` | `theme.colors.bgSuccess` | #117043 | #3FE996 | Sucesso forte: Featured icon solid. |
| `bg-success-subtle` | `theme.colors.bgSuccessSubtle` | #B7FBD9 | #0F5837 | Sucesso suave: Featured icon subtle. |
| `bg-success-subtlest` | `theme.colors.bgSuccessSubtlest` | #EFFEF6 | #02311C | Sucesso mais suave: Badge. |
| `bg-error` | `theme.colors.bgError` | #AE1F09 | #FF735E | Erro forte: Featured icon solid, botão primary destrutivo. |
| `bg-error-subtle` | `theme.colors.bgErrorSubtle` | #FFCBC3 | #8D200F | Erro suave: Featured icon subtle e botão secondary destrutivo. |
| `bg-error-subtlest` | `theme.colors.bgErrorSubtlest` | #FFF2F0 | #4D0C02 | Erro mais suave: Badge. |
| `bg-warning` | `theme.colors.bgWarning` | #9F410F | #FBB824 | Atenção forte: Featured icon solid. |
| `bg-warning-subtle` | `theme.colors.bgWarningSubtle` | #FDE28A | #78320F | Atenção suave: Featured icon subtle. |
| `bg-warning-subtlest` | `theme.colors.bgWarningSubtlest` | #FFFAEB | #451803 | Atenção mais suave: Badge. |
| `bg-info` | `theme.colors.bgInfo` | #395AA7 | #78AEE2 | Informação forte: Featured icon solid. |
| `bg-info-subtle` | `theme.colors.bgInfoSubtle` | #C9DFF4 | #2F4779 | Informação suave: Featured icon subtle. |
| `bg-info-subtlest` | `theme.colors.bgInfoSubtlest` | #F1F7FD | #202D4B | Informação mais suave: Badge. |
| `bg-pink` | `theme.colors.bgPink` | #FF8CB0 | #FF8CB0 | Reserva. Não usar em telas sem aprovação do design. |
| `bg-pink-subtle` | `theme.colors.bgPinkSubtle` | #FFCCDC | #8B104D | Reserva. |
| `bg-pink-subtlest` | `theme.colors.bgPinkSubtlest` | #FFF1F5 | #4E0326 | Reserva. |

#### Text

| Token | Código | Light | Dark | Onde usar |
|---|---|---|---|---|
| `text-primary` | `theme.colors.textPrimary` | #4E3B43 | #FAFAFA | Títulos e texto principal. |
| `text-secondary` | `theme.colors.textSecondary` | #6C555F | #D4D4D4 | Labels e textos de apoio importantes. |
| `text-tertiary` | `theme.colors.textTertiary` | #806C74 | #A3A3A3 | Textos de apoio, dicas e legendas. |
| `text-placeholder` | `theme.colors.textPlaceholder` | #B6ADB1 | #6A6A6A | Texto de exemplo em campos vazios. |
| `text-disabled` | `theme.colors.textDisabled` | #E0D8DC | #525252 | Só em bibliotecas que não aceitam opacidade (Date picker). |
| `text-white` | `theme.colors.textWhite` | #FFFFFF | #FFFFFF | Sempre branco: sobre a marca e cores fortes. |
| `text-dark` | `theme.colors.textDark` | #14050B | #0A0A0A | Sempre escuro: sobre bg-pink. Reserva. |
| `text-inverse` | `theme.colors.textInverse` | #FFFFFF | #0A0A0A | Sobre fundos de status fortes. Troca com o modo. |
| `text-success` | `theme.colors.textSuccess` | #117043 | #7EF7BC | Mensagens de sucesso. |
| `text-error` | `theme.colors.textError` | #AE1F09 | #FFA698 | Mensagens de erro e asterisco de obrigatório. |
| `text-warning` | `theme.colors.textWarning` | #9F410F | #FCCD4D | Mensagens de atenção. |
| `text-info` | `theme.colors.textInfo` | #395AA7 | #A3CBED | Mensagens informativas. |

#### Icon

| Token | Código | Light | Dark | Onde usar |
|---|---|---|---|---|
| `icon-primary` | `theme.colors.iconPrimary` | #4E3B43 | #FAFAFA | Ícone ao lado de text-primary. |
| `icon-secondary` | `theme.colors.iconSecondary` | #6C555F | #D4D4D4 | Ícone ao lado de text-secondary. |
| `icon-tertiary` | `theme.colors.iconTertiary` | #806C74 | #A3A3A3 | Ícone sozinho (decorativo) ou ao lado de text-tertiary. |
| `icon-contrast` | `theme.colors.iconContrast` | #000000 | #FFFFFF | Só no logo da Apple. |
| `icon-white` | `theme.colors.iconWhite` | #FFFFFF | #FFFFFF | Sempre branco: sobre a marca e cores fortes. |
| `icon-dark` | `theme.colors.iconDark` | #14050B | #0A0A0A | Sempre escuro: sobre bg-pink. Reserva. |
| `icon-inverse` | `theme.colors.iconInverse` | #FFFFFF | #0A0A0A | Sobre fundos de status fortes. Troca com o modo. |
| `icon-success` | `theme.colors.iconSuccess` | #117043 | #7EF7BC | Ícone de sucesso, ao lado de text-success. |
| `icon-error` | `theme.colors.iconError` | #AE1F09 | #FFA698 | Ícone de erro, ao lado de text-error. |
| `icon-warning` | `theme.colors.iconWarning` | #9F410F | #FCCD4D | Ícone de atenção, ao lado de text-warning. |
| `icon-info` | `theme.colors.iconInfo` | #395AA7 | #A3CBED | Ícone informativo, ao lado de text-info. |

#### Border

| Token | Código | Light | Dark | Onde usar |
|---|---|---|---|---|
| `border-primary` | `theme.colors.borderPrimary` | #806C74 | #737373 | Contorno de controles: campos, Checkbox e Radio. |
| `border-secondary` | `theme.colors.borderSecondary` | #E0D8DC | #404040 | Divisórias, botão tertiary e Switch desligado. |
| `border-tertiary` | `theme.colors.borderTertiary` | #EBE6E8 | #262626 | Contorno de cards e botão secondary. |
| `border-input-active` | `theme.colors.borderInputActive` | #4E3B43 | #A3A3A3 | Campo em foco. |
| `border-inverse` | `theme.colors.borderInverse` | #FFFFFF | #0A0A0A | Contorno sobre outra cor: anel de status do Avatar. |
| `border-neutral-subtle` | `theme.colors.borderNeutralSubtle` | #E0D8DC | #404040 | Contorno do Badge neutral. |
| `border-success-subtle` | `theme.colors.borderSuccessSubtle` | #B7FBD9 | #0F5837 | Contorno do Badge success. |
| `border-error` | `theme.colors.borderError` | #AE1F09 | #FF735E | Campo e item de upload com erro. |
| `border-error-subtle` | `theme.colors.borderErrorSubtle` | #FFCBC3 | #8D200F | Contorno do Badge error e do botão tertiary destrutivo. |
| `border-warning-subtle` | `theme.colors.borderWarningSubtle` | #FDE28A | #78320F | Contorno do Badge warning. |
| `border-info-subtle` | `theme.colors.borderInfoSubtle` | #C9DFF4 | #2F4779 | Contorno do Badge info. |

#### Regras de cor

- **Ícone ao lado de texto usa o token equivalente ao do texto**: `textPrimary` → `iconPrimary`, `textBrand` → `iconBrand`, `textError` → `iconError`. `iconTertiary` só para ícone sozinho/decorativo ou ao lado de `textTertiary`.
- **Texto tem só 3 níveis neutros**: `textPrimary` (títulos e texto principal) → `textSecondary` (labels, apoio importante) → `textTertiary` (apoio, dicas, legendas).
- **Status**: texto e ícone do mesmo status usam o mesmo tom (`textSuccess` + `iconSuccess`).
- **Sobre fundo de status forte** (`bgError`, `bgSuccess`…): `textInverse` / `iconInverse`.
- **Sobre a marca** (`bgBrand`, `bgHeader`, `bgBrandContrast`): `textWhite` / `iconWhite`.
- **`bgHeader` × `bgBrand`**: `bgHeader` é superfície (topo da tela, faixas). `bgBrand` é ação/seleção (botão primary, controles ligados). No Bordô escuro Dark eles são diferentes: não troque um pelo outro.
- **`bgBrandContrast`** = "se destacar da marca": escurece no Bordô e clareia no Bordô escuro. É o fundo do botão `on-brand` (botão sobre o header).
- **Fundos**: tela = `bgPrimary`; card e campo = `bgSecondary`. No Light o card se separa do fundo pela borda `borderTertiary` (que já vem no Card).
- **Reserva** (`bgPink*`, `textDark`, `iconDark`): existem, mas não use em tela sem aprovação do design.

### 2.2 Espaçamento (`theme.spacing`) — gap, padding, margin

| Token | Código | Valor |
|---|---|---|
| `spacing-none` | `theme.spacing.none` | 0 |
| `spacing-xxs` | `theme.spacing.xxs` | 2 |
| `spacing-xs` | `theme.spacing.xs` | 4 |
| `spacing-sm` | `theme.spacing.sm` | 6 |
| `spacing-md` | `theme.spacing.md` | 8 |
| `spacing-md-plus` | `theme.spacing.mdPlus` | 10 |
| `spacing-lg` | `theme.spacing.lg` | 12 |
| `spacing-xl` | `theme.spacing.xl` | 16 |
| `spacing-2xl` | `theme.spacing['2xl']` | 20 |
| `spacing-3xl` | `theme.spacing['3xl']` | 24 |
| `spacing-4xl` | `theme.spacing['4xl']` | 32 |
| `spacing-5xl` | `theme.spacing['5xl']` | 40 |
| `spacing-6xl` | `theme.spacing['6xl']` | 48 |
| `spacing-7xl` | `theme.spacing['7xl']` | 64 |
| `spacing-8xl` | `theme.spacing['8xl']` | 80 |
| `spacing-9xl` | `theme.spacing['9xl']` | 96 |
| `spacing-10xl` | `theme.spacing['10xl']` | 128 |
| `spacing-11xl` | `theme.spacing['11xl']` | 160 |

### 2.3 Tamanhos (`theme.size`) — width, height

Mesma escala do spacing (sem o `md-plus`): `none 0 · xxs 2 · xs 4 · sm 6 · md 8 · lg 12 · xl 16 · 2xl 20 · 3xl 24 · 4xl 32 · 5xl 40 · 6xl 48 · 7xl 64 · 8xl 80 · 9xl 96 · 10xl 128 · 11xl 160`.
Use `theme.size` para largura/altura (ex.: botão só-ícone 40 = `theme.size['5xl']`) e `theme.spacing` para gap/padding.

### 2.4 Raio (`theme.radius`)

| Token | Código | Valor | Use para |
|---|---|---|---|
| `radius-none` | `theme.radius.none` | 0 | — |
| `radius-xxs` | `theme.radius.xxs` | 2 | — |
| `radius-xs` | `theme.radius.xs` | 4 | Checkbox sm · Payment method |
| `radius-sm` | `theme.radius.sm` | 6 | Checkbox md · Badge sm e md |
| `radius-md` | `theme.radius.md` | 8 | Button xs, sm, md · Badge lg · Featured icon sm e md |
| `radius-lg` | `theme.radius.lg` | 12 | Button lg e xl · Input · Verification code · Featured icon lg · File upload |
| `radius-xl` | `theme.radius.xl` | 16 | Card sm · Featured icon xl |
| `radius-2xl` | `theme.radius['2xl']` | 20 | Card md |
| `radius-3xl` | `theme.radius['3xl']` | 24 | Corpo da tela, bottom sheets, modais |
| `radius-full` | `theme.radius.full` | 9999 | Pills · Avatar · Switch · Button e Featured icon redondos |

**Regra:** o que está dentro sempre tem canto **menor** do que o que está fora. Card 20 com botão 12 ✔ · card dentro de card com o mesmo raio ✘.

### 2.5 Espessura de borda (`theme.borderWidth`)

| Token | Código | Valor | Uso |
|---|---|---|---|
| `border-width-none` | `theme.borderWidth.none` | 0 | — |
| `border-width-xs` | `theme.borderWidth.xs` | 1 | Padrão: cards, campos, badges, divisórias |
| `border-width-sm` | `theme.borderWidth.sm` | 1.5 | — |
| `border-width-md` | `theme.borderWidth.md` | 2 | Campo em foco, aba ativa, pino do Slider, contorno sobre o header |

---

## 3. Tipografia (`theme.typography`)

Fonte **Geist** em 4 pesos: Light (300), Regular (400), Medium (500), SemiBold (600).
No React Native, **use um `fontFamily` por peso** (não confie em `fontWeight` com fonte customizada no Android). Ex. com `@expo-google-fonts/geist`: `Geist_300Light`, `Geist_400Regular`, `Geist_500Medium`, `Geist_600SemiBold`. Ajuste para os nomes com que a fonte foi carregada no app.

No Figma, altura de linha e espaçamento de letras estão em %. Abaixo, já convertidos para px (o React Native só aceita px).

| Estilo no Figma | Chave sugerida | Fonte | Tamanho | lineHeight | letterSpacing |
|---|---|---|---|---|---|
| Heading/h1 | `h1` | Geist Medium | 48 | 53 | -0.96 |
| Heading/h2 | `h2` | Geist Medium | 40 | 44 | -0.8 |
| Heading/h3 | `h3` | Geist Medium | 32 | 35 | -0.64 |
| Heading/h4 | `h4` | Geist Medium | 28 | 31 | -0.28 |
| Heading/h5 | `h5` | Geist Medium | 24 | 28 | -0.24 |
| Heading/h6 | `h6` | Geist Medium | 20 | 23 | 0 |
| Body/xlarge/{light, regular, medium, semibold} | `bodyXlargeRegular`… | Geist (peso) | 18 | 22 | 0 |
| Body/large/{light, regular, medium, semibold} | `bodyLargeRegular`… | Geist (peso) | 16 | 20 | 0 |
| Body/medium/{light, regular, medium, semibold} | `bodyMediumRegular`… | Geist (peso) | 14 | 18 | 0 |
| Body/small/{light, regular, medium, semibold} | `bodySmallRegular`… | Geist (peso) | 12 | 16 | 0 |
| Body/xsmall/{light, regular, medium, semibold} | `bodyXsmallRegular`… | Geist (peso) | 10 | 14 | 0 |

São 26 estilos (6 headings + 5 tamanhos de body × 4 pesos). Valores do Figma: line-height dos headings 110% (h1–h4) e 115% (h5–h6); body 124% (xlarge/large), 130% (medium), 135% (small), 140% (xsmall).

**Como escolher o texto numa tela:**
- Título da tela: `h5` ou `h6` conforme o desenho.
- Título de seção: `bodyMediumMedium` + `textTertiary` (14, cinza).
- Título de item/linha: `bodyLargeMedium` + `textPrimary`.
- Texto de apoio: `bodyMediumRegular` + `textTertiary`.
- Label de campo: `bodyMediumMedium` + `textSecondary`.
- Botões: `bodyMediumSemibold` (xs–md) ou `bodyLargeSemibold` (lg–xl) — já vem no componente.
- Números de destaque: `h3`/`h4`.
- `xsmall` (10) é de uso restrito (contador do Notification dot).

---

## 4. Ícones

- Biblioteca: **Lucide** (`lucide-react-native`). O Figma tem 1509 ícones Lucide com os mesmos nomes (ex.: `arrow-left` → `<ArrowLeft />`).
- Base 24 com traço 2. **O traço é proporcional ao tamanho**: 16 → 1,33 · 20 → 1,67 · 24 → 2 · 28 → 2,33. No `lucide-react-native` isso é o comportamento padrão: passe só `size` e mantenha `strokeWidth={2}`. **Não** use `absoluteStrokeWidth`.
- Tamanhos usados: 16, 20, 24, 28.
- Cor: sempre `color={theme.colors.icon…}` (regra "ícone = token do texto ao lado").
- **Ícones próprios (não Lucide)** — exporte o SVG do Figma e use com `react-native-svg`:
  - **Badge icon** (dot, x-close, arrow-up, arrow-right) em 12px, traço 1,5.
  - **Checkbox icon** (check, minus) em 12px traço 1,67 (sm) e 14px traço 2 (md).
  - **Country flag**, **Payment method**, **Social icon**, **File type icon**: cores das próprias marcas, sem token.

---

## 5. Componentes

**Convenções Figma → código (API sugerida).** Se o componente já existir no código, siga a API existente. Se for criar, use estes nomes para ficar igual ao Figma:

| No Figma | No React Native |
|---|---|
| Variante com valores (`Hierarchy=primary\|secondary…`) | prop string com os mesmos valores: `hierarchy="on-brand"` |
| Variante `false\|true` (`Destructive`, `Rounded`, `Icon only`, `Full width`) | prop booleana: `destructive`, `rounded`, `iconOnly`, `fullWidth` |
| `State=disabled` / `State=loading` | `disabled` / `loading` (booleanas) |
| `Selected` | `selected` (ou `checked` / `value` em controles) |
| Texto (`Label`, `Supporting text`, `Hint text`) | `label`, `supportingText`, `hint` (string) |
| Ícone trocável (`Icon leading`) + `Show icon leading` | `iconLeading?: LucideIcon` (presente = mostra) |
| `Size=sm\|md\|lg` | `size="md"` |

Medidas em "px" abaixo = pontos do React Native. Larguras fixas do Figma (370, 344, 320) representam "ocupar a largura do conteúdo": em código use `width: '100%'`/`alignSelf: 'stretch'`, nunca a largura fixa.

**Desabilitado (regra única do DS):** o componente inteiro fica com `opacity: 0.5`, mantendo as mesmas cores. Exceção: no Button o label e os ícones ficam ainda com `opacity: 0.6` (efetivo 30%).

---

### 5.1 Button — [Figma](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=231-2132)

Props: `hierarchy` (primary · on-brand · secondary · tertiary · quaternary · link-brand · link-neutral) · `destructive` · `size` (xs · sm · md · lg · xl) · `disabled` · `loading` · `iconOnly` · `rounded` · `label` · `loadingLabel` (padrão "Carregando...") · `iconLeading` · `iconTrailing`.

**Tamanhos**

| Size | Altura | Padding horizontal | Gap ícone↔texto | Raio | Texto | Ícone |
|---|---|---|---|---|---|---|
| xs | 32 | 10 | 4 (`xs`) | `radius.md` 8 | bodyMediumSemibold | 16 |
| sm | 36 | 12 (`lg`) | 4 | `radius.md` 8 | bodyMediumSemibold | 20 |
| md | 40 (`size.5xl`) | 14 | 4 | `radius.md` 8 | bodyMediumSemibold | 20 |
| lg | 44 | 16 (`xl`) | 6 (`sm`) | `radius.lg` 12 | bodyLargeSemibold | 20 |
| xl | 48 (`size.6xl`) | 18 | 6 | `radius.lg` 12 | bodyLargeSemibold | 20 |

- `iconOnly`: quadrado (largura = altura), só o ícone.
- `rounded`: `radius.full` (pílula/círculo). Não se aplica a links.
- Links (`link-brand`, `link-neutral`): sem fundo, sem padding; altura 20 (xs–md) ou 24 (lg–xl).

**Cores por hierarquia**

| Hierarchy | Fundo | Borda (xs) | Texto e ícone |
|---|---|---|---|
| primary | `bgBrand` | — | `textWhite` / `iconWhite` |
| on-brand | `bgBrandContrast` | — | `textWhite` / `iconWhite` |
| secondary | `bgNeutralSubtlest` | `borderTertiary` | `textPrimary` / `iconPrimary` |
| tertiary | `bgSecondary` | `borderSecondary` | `textPrimary` / `iconPrimary` |
| quaternary | — | — | `textSecondary` / `iconSecondary` |
| link-brand | — | — | `textBrand` / `iconBrand` |
| link-neutral | — | — | `textSecondary` / `iconSecondary` |
| primary + destructive | `bgError` | — | `textInverse` / `iconInverse` |
| secondary + destructive | `bgErrorSubtle` | — (sem borda) | `textError` / `iconError` |
| tertiary + destructive | `bgSecondary` | `borderErrorSubtle` | `textError` / `iconError` |
| quaternary + destructive | — | — | `textError` / `iconError` |
| link-brand + destructive | — | — | `textError` / `iconError` |

- `destructive` não existe em `on-brand` nem em `link-neutral`.
- `loading`: troca o ícone pelo **Loading icon** (spinner) na cor do texto e mostra `loadingLabel`; mantém as cores do default e bloqueia o toque.
- **Quando usar**: `primary` = ação principal (1 por tela/área); `on-brand` = botões **sobre o header** (`bgHeader`); `secondary`/`tertiary` = ações secundárias; `quaternary` = ação discreta só-ícone (ex.: lixeira); links = ação em texto. Botão principal de formulário = `primary` `xl`, largura total, fixo no fim da tela. Botões dentro de cards = `md`.

### 5.2 Featured icon — [Figma](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=253-1876)

Ícone Lucide dentro de um container. Props: `icon` · `color` (brand · neutral · error · warning · success · info) · `variant`/`style` (subtle · solid) · `size` (sm · md · lg · xl) · `rounded`.

| Size | Container | Ícone | Raio (`rounded=false`) |
|---|---|---|---|
| sm | 32 | 16 | `radius.md` 8 |
| md | 40 | 20 | `radius.md` 8 |
| lg | 48 | 24 | `radius.lg` 12 |
| xl | 56 | 28 | `radius.xl` 16 |

`rounded=true` → círculo (`radius.full`). Sem borda e sem sombra.

| Color | subtle (fundo / ícone) | solid (fundo / ícone) |
|---|---|---|
| brand | `bgBrandSubtle` / `iconBrand` | `bgBrandContrast` / `iconWhite` |
| neutral | `bgNeutralSubtle` / `iconSecondary` | `bgNeutral` / `iconInverse` |
| error | `bgErrorSubtle` / `iconError` | `bgError` / `iconInverse` |
| warning | `bgWarningSubtle` / `iconWarning` | `bgWarning` / `iconInverse` |
| success | `bgSuccessSubtle` / `iconSuccess` | `bgSuccess` / `iconInverse` |
| info | `bgInfoSubtle` / `iconInfo` | `bgInfo` / `iconInverse` |

### 5.3 Badge — [Figma](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=289-3213)

Etiqueta curta de status ou categoria. Props: `type` (badge · pill) · `color` (brand · neutral · error · warning · success · info) · `variant`/`style` (subtle · modern) · `size` (sm · md · lg) · `icon` (none · dot · leading · trailing · only · avatar · country · x-close) · `label`.

| Size | Altura (fixa) | Padding H badge / pill | Raio badge | Texto |
|---|---|---|---|---|
| sm | 22 | 6 / 8 | `radius.sm` 6 | bodySmallMedium |
| md | 24 (`size.3xl`) | 8 / 10 | `radius.sm` 6 | bodyMediumMedium |
| lg | 28 | 10 / 12 | `radius.md` 8 | bodyMediumMedium |

`type="pill"` → `radius.full`. Borda sempre `borderWidth.xs`. Sem sombra.

**Style subtle** (padrão):

| Color | Fundo | Borda | Texto / ícone |
|---|---|---|---|
| brand | `bgBrandSubtlest` | `borderBrandSubtle` | `textBrand` / `iconBrand` |
| neutral | `bgNeutralSubtlest` | `borderNeutralSubtle` | `textSecondary` / `iconSecondary` |
| error | `bgErrorSubtlest` | `borderErrorSubtle` | `textError` / `iconError` |
| warning | `bgWarningSubtlest` | `borderWarningSubtle` | `textWarning` / `iconWarning` |
| success | `bgSuccessSubtlest` | `borderSuccessSubtle` | `textSuccess` / `iconSuccess` |
| info | `bgInfoSubtlest` | `borderInfoSubtle` | `textInfo` / `iconInfo` |

**Style modern**: fundo `bgPrimary` + borda `borderTertiary` + texto `textSecondary`; só o dot/ícone leading leva a cor do status. Só com `type="badge"`.

Ícones do badge: os próprios (Badge icon, 12px traço 1,5). `icon="only"` usa Lucide 14. `country` usa Country flag reduzida.

### 5.4 Checkbox e Radio — [Checkbox](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=299-135) · [Radio](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=299-148)

Controles isolados, sem texto. Props: `selected`/`checked` (Checkbox: unchecked · checked · indeterminate) · `size` (sm · md) · `disabled`.

| | sm | md |
|---|---|---|
| Caixa | 16 (`size.xl`) | 20 (`size.2xl`) |
| Raio do Checkbox | `radius.xs` 4 | `radius.sm` 6 |
| Ícone check/minus | 12 | 14 |
| Ponto do Radio | 6 | 8 |

- Desmarcado: borda `borderPrimary` (`borderWidth.xs`), sem fundo.
- Marcado/indeterminado: fundo `bgBrand` + ícone `iconWhite` (Checkbox icon próprio; Radio = ponto branco).
- Disabled: `opacity: 0.5`; desmarcado + disabled ganha fundo `bgDisabled`.

### 5.5 Selection control — [Figma](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=301-178)

Checkbox ou Radio **com texto**. Props: `type` (checkbox · radio) · `selected` · `size` · `disabled` · `label` · `supportingText`.
- sm: textos 14 (label `bodyMediumMedium`, apoio `bodyMediumRegular`); controle↔texto `spacing.md` 8.
- md: textos 16 (`bodyLargeMedium` / `bodyLargeRegular`); controle↔texto `spacing.lg` 12; label↔apoio `spacing.xxs` 2.
- Label `textSecondary`, apoio `textTertiary`. Controle alinhado com a primeira linha do label.
- Disabled = item inteiro `opacity: 0.5`. A área toda é tocável.

### 5.6 Switch e Switch item — [Switch](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=312-98) · [Switch item](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=312-155)

| | sm | md |
|---|---|---|
| Trilho | 36 × 20 | 44 × 24 |
| Pino | 16 (`size.xl`) | 20 (`size.2xl`) |

- Trilho: padding `spacing.xxs` 2, `radius.full`.
- Desligado: trilho `bgTertiary` + pino `bgWhite`, **ambos** com borda `borderSecondary` (`borderWidth.xs`).
- Ligado: trilho `bgBrand` + pino `bgWhite` sem borda.
- Sem sombra no pino. Disabled = `opacity: 0.5`.
- Não use o `Switch` nativo do React Native com cores padrão: estilize ou faça o componente próprio com estes tokens.
- **Switch item** = Switch + `label` + `supportingText`, mesmas regras do Selection control (switch à direita ou à esquerda conforme o desenho da tela).

### 5.7 Input field — [Figma](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=316-1553)

Props: `type` (default · password · date-and-time · payment-input · leading-dropdown · trailing-dropdown · leading-text · trailing-button · file-upload · number-counter-horizontal · number-counter-vertical · otp · textarea) · `destructive` · `size` (sm · md · lg) · estado (placeholder · filled · focused · disabled — em código, derivado do valor/foco/`editable`) · `label` · `required` · `hint` · `iconLeading`.

| Size | Altura da caixa | Padding H / V |
|---|---|---|
| sm | 36 | 12 / 8 |
| md | 40 (`size.5xl`) | 12 / 8 |
| lg | 44 | 14 / 10 |
| textarea lg | 132 | 16 / 14 |

- Caixa: fundo `bgSecondary`, borda `borderPrimary` (`borderWidth.xs`), raio `radius.lg` 12. Sem sombra.
- **Foco**: borda `borderInputActive` com `borderWidth.md` (2). Para o texto não "pular" 1px, compense 1px no padding enquanto focado.
- **Erro** (`destructive`): borda `borderError` (xs; md no foco), hint vira mensagem em `textError` com ícone `circle-alert` `iconError`.
- Texto digitado `bodyLargeRegular` `textPrimary`; placeholder `textPlaceholder` (`placeholderTextColor`).
- Label `bodyMediumMedium` `textSecondary`; asterisco de obrigatório **sempre** `textError`; hint `bodyMediumRegular` `textTertiary`.
- Label → caixa → hint: gap `spacing.sm` 6.
- Ícones dentro do campo: Lucide `iconTertiary`. Prefixos ("https://") e leading text: `textTertiary`. Texto do dropdown ("+55"): `textPrimary` + chevron `iconPrimary`.
- Botões internos = nosso Button (secondary com borda `borderPrimary`; quaternary só-ícone no number counter).
- Disabled = campo inteiro `opacity: 0.5`.
- **A cor da marca nunca aparece em inputs** (nem no foco, nem no asterisco): ela se confunde com erro.
- `type="otp"`: código curto dentro de um formulário. Tela dedicada de verificação → Verification code input field.

### 5.8 Verification code input field — [Figma](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=321-2939)

Props: `digits` (4 · 6) · `size` (sm · md · lg) · `label` · `hint`. Cada dígito ([Digit](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=321-2938)) é uma caixa de 64 (sm) / 80 (md) / 96 (lg) com as mesmas cores do Input field (fundo `bgSecondary`, borda `borderPrimary`; foco `borderInputActive` md; erro só a borda `borderError`). Número em Geist Medium 48/60 (lg 60/72), letterSpacing -2%, `textPrimary` (ou `textPlaceholder` vazio). Em tela de 402, 6 dígitos usam `md`.

### 5.9 Horizontal tabs e Tab button — [Tabs](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=349-1872) · [Tab button](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=349-1007)

Só sublinhado, só na cor da marca. Props: `size` (sm · md) · `fullWidth`; cada aba: `selected` · `icon` · `badge`.
- Aba: altura 32 (sm) / 36 (md); padding inferior `spacing.lg` 12, laterais `spacing.xxs` 2; abas separadas por `spacing.lg` 12.
- Texto: `bodyMediumSemibold` (sm) / `bodyLargeSemibold` (md). Ícone 16 / 20.
- Ativa: `textPrimary` / `iconPrimary` + linha inferior `borderWidth.md` 2 em `borderBrand`.
- Inativa: `textTertiary` / `iconTertiary`.
- Linha cinza de fundo: 1px `borderSecondary` ao longo de toda a barra, **atrás** da linha da aba ativa.
- Badge da aba: Badge sm pill (`brand` na ativa, `neutral` nas inativas).
- `fullWidth=false`: abas com largura do conteúdo, rolagem horizontal. `fullWidth=true`: abas dividem a largura (`flex: 1`).

### 5.10 Card — [Figma](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=369-28)

A caixa base de qualquer card. Fundo, borda, raio e padding são fixos; o conteúdo é livre. Props: `size` (md · sm) · `children` (Content) · `actions` (opcional).

| | md (padrão) | sm (compacto/linhas) |
|---|---|---|
| Quando usar | Card com conteúdo e botões | Linhas e itens com switch ou seta |
| Padding | `spacing['2xl']` 20 | `spacing.xl` 16 |
| Entre blocos do conteúdo | `spacing['2xl']` 20 | `spacing.lg` 12 |
| Conteúdo → botões | `spacing['3xl']` 24 | `spacing.xl` 16 |
| Entre botões | `spacing.md` 8 | `spacing.md` 8 |
| Raio | `radius['2xl']` 20 | `radius.xl` 16 |
| Fundo / borda | `bgSecondary` / `borderTertiary` xs | `bgSecondary` / `borderTertiary` xs |
| Largura | toda a largura do conteúdo | toda a largura do conteúdo |

- Não mude padding, raio, fundo ou borda do Card numa tela. Precisa de outro visual? Fale com o design.
- Sem `actions` → não renderize a área de ações (nem o espaço de 24).
- Elementos dentro do card têm raio menor que o do card.

### 5.11 Loading indicator e Loading icon — [Indicator](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=341-26) · [Icon](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=73-36086)

- **Loading indicator** (carregamento de tela/conteúdo). Props: `size` (sm · md · lg · xl) · `label` (padrão "Carregando...").
  - Anel 32 / 48 / 56 / 64; traço 4 / 6 / 6 / 8.
  - Trilho `borderTertiary`, arco `borderBrand`.
  - Label `bodyMediumMedium` (sm/md) ou `bodyXlargeMedium` (lg/xl) em `textSecondary`; anel↔label `spacing.xl` 16 (xl: `spacing['2xl']` 20).
- **Loading icon** = spinner dentro do Button. Cor = cor do texto do botão; trilho com a mesma cor a 30% (exceção de transparência aprovada).
- Animação dos dois: o arco gira no sentido horário, **1 volta por segundo, linear, infinito** (ex.: `Animated.loop` + `rotate`). O trilho fica parado.

### 5.12 Slider — [Figma](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=366-8862)

Slider de intervalo (dois pinos). Se usar biblioteca, aplique estes tokens:
- Trilho: altura 8 (`size.md`), `bgTertiary`, `radius.full`. Parte selecionada: `bgBrand`.
- Pino ([Slider handle](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=378-62)): círculo 24 (`size['3xl']`), `bgWhite` + borda `borderBrand` `borderWidth.md`, sem sombra.
- Valor (opcional) abaixo do pino, a 8: `bodyLargeMedium` `textPrimary`.
- Só estado default.

### 5.13 Progress bar — [Figma](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=380-368)

Props: `progress` (0–100) · `label` (none · right · bottom).
- Trilho 8 (`size.md`) `bgTertiary` `radius.full`; progresso `bgBrand`. Em 0% mostra um ponto de 8.
- Percentual `bodyMediumMedium` `textSecondary`, à direita ou abaixo.

### 5.14 File upload — [Figma](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=366-12171)

- **File upload area**: `bgSecondary` + `borderTertiary` xs, `radius.lg`, padding `spacing.xl` 16 / `spacing['3xl']` 24. Conteúdo: Featured icon brand subtle md (`cloud-upload`) + Button link-brand md "Toque para enviar" + formatos em `bodySmallRegular` `textTertiary`. Disabled = 0.5.
- **File upload item**: `bgSecondary` + `borderTertiary` xs (erro: `borderError` md), `radius.lg`, padding `spacing.xl`. Nome `bodyMediumMedium` `textSecondary`; tamanho `bodyMediumRegular` `textTertiary`; status com ícone 16 na cor do status (`cloud-upload` / `circle-check` / `circle-x`); Progress bar; remover = Button quaternary xs só-ícone (`trash-2`); erro = Button link-brand destructive sm "Tentar de novo".
- Área → fila: `spacing.xl` 16; entre itens da fila: `spacing.lg` 12.

### 5.15 Avatar, Activity indicator, Notification dot

- **Avatar** ([Figma](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=16-21980)): `type` (image · monogram) · `size` xs 16 · sm 24 · md 32 · lg 40 · `showStatus`. Círculo (`radius.full`). Monogram: fundo `bgBrandSubtlest` + inicial em `textBrand`.
- **Activity indicator** ([Figma](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=16-21971)): ponto online/offline no canto do avatar, mesmo `size` do avatar, anel `borderInverse` para separar da foto.
- **Notification dot** ([Figma](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=16-21837)): `type` count (número, cresce até "99+") · dot-lg (16, sem número) · dot-sm (6) · `color` brand · neutral. **Sobre o header** (`bgHeader`): adicione contorno `borderInverse` com `borderWidth.md`, porque o brand tem a mesma cor do header.

### 5.16 Social button — [Figma](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=73-39309)

Login com Google · Facebook · Apple; `size` md · lg; `iconOnly`. Visual do Button tertiary (`bgSecondary` + `borderSecondary`). Logos nas cores das marcas; o da Apple usa `iconContrast` (preto no Light, branco no Dark).

### 5.17 Assets (sem tokens) — exportar SVG do Figma

- **Country flag** ([Figma](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=42-22412)): 20×20, código ISO 3166-1 alfa-2 (`BR`, `US`…), 227 países.
- **Payment method** ([Figma](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=42-27106)): sm 34×24 / md 46×32, `radius.xs`. Cartão `bgWhite` + `borderTertiary`; Amex, Klarna, Zelle, Wise, Cash App Pay, Afterpay, Binance Pay, Shop Pay e Sofort usam cartão na própria cor, sem borda.
- **File type icon** ([Figma](https://www.figma.com/design/pr2PtmA6WqSkqSQ1qbvLC9/Design-System-v2?node-id=257-30866)): 40px, estilos outline · subtle · solid; cores próprias (não mudam com tema/modo).

### 5.18 Date picker

Não é desenhado do zero: usa a biblioteca **flash-calendar** (`@marceloterreiro/flash-calendar` v2.0.0) com o tema do DS. O tema pronto está na pasta `date-picker/` (`calendarTheme.ts`, `DatePickerExample.tsx`, `README.md`) e também na página "Date pickers" do Figma. Uso: `theme={getCalendarTheme(brand, mode)}`. Resumo: dia 40 (`size['5xl']`), selecionado `bgBrand` + `textWhite`, meio do intervalo `bgBrandSubtlest` + `textPrimary`, hoje = borda `borderBrand` + `textBrand`, desabilitado `textDisabled`.

---

## 6. Regras de layout

A regra é uma só: **quanto mais relacionados dois elementos, mais perto eles ficam.**

### 6.1 Escala de proximidade

| Token | Valor | Nível | Use para |
|---|---|---|---|
| `spacing.xxs` | 2 | Colado | Título e frase de apoio de uma linha de lista |
| `spacing.xs` | 4 | Par | Ícone e seu texto · rótulo e valor |
| `spacing.md` | 8 | Grupo | Linhas do mesmo grupo · título e subtítulo · botões lado a lado |
| `spacing.lg` | 12 | Bloco pequeno | Título e suas informações · título de seção e conteúdo · entre cards sm |
| `spacing.xl` | 16 | Bloco | Lateral da tela · entre cards md · entre campos de formulário |
| `spacing['2xl']` | 20 | Card | Espaço interno do card md · entre os blocos do card md |
| `spacing['3xl']` | 24 | Ação | Do conteúdo até os botões do card md · abaixo do header |
| `spacing['4xl']` | 32 | Seção | Entre seções · entre grupos de formulário · fim da tela |

Coisas de níveis diferentes **não** usam o mesmo espaço. Os espaços crescem quando a relação fica mais fraca (4 → 8 → 12 → 20 → 24 → 32).

### 6.2 Tela

Referência de desenho: largura 402 (iPhone). Em código, use as margens, não larguras fixas.

| O quê | Valor |
|---|---|
| Fundo da tela / fundo do card | `bgPrimary` / `bgSecondary` |
| Lateral (header e conteúdo) | `spacing.xl` 16 |
| Abaixo do header até o conteúdo | `spacing['3xl']` 24 |
| Entre seções | `spacing['4xl']` 32 |
| Título da seção → conteúdo | `spacing.lg` 12 |
| Título da seção | `bodyMediumMedium` · `textTertiary` (14, cinza) |
| Entre cards md | `spacing.xl` 16 |
| Entre cards sm | `spacing.lg` 12 |
| Fim da tela (último elemento → base) | `spacing['4xl']` 32 |
| Corpo da tela, bottom sheet, modal | cantos `radius['3xl']` 24 |
| Fundo atrás de modal | `bgOverlay` |
| Header | `bgHeader`; textos/ícones `textWhite`/`iconWhite`; botões `on-brand` |

Respeite a área segura (`react-native-safe-area-context`): o header cobre a status bar com `bgHeader`.

### 6.3 Dentro do card (de dentro para fora)

Ícone↔texto **4** → linhas do grupo **8** → título↔grupo **12** → blocos **20** (md) → conteúdo↔botões **24** (md).
Ícone ao lado de texto de 2+ linhas: `paddingTop: spacing.xxs` (2) no ícone, para alinhar com a primeira linha.

### 6.4 Listas e linhas

| O quê | Valor | Detalhe |
|---|---|---|
| Ícone, textos e controle | `spacing.lg` 12 | Tudo alinhado ao centro |
| Título e frase de apoio | `spacing.xxs` 2 | Título `textPrimary`, frase `textTertiary` |
| Uma linha por card | `spacing.lg` 12 entre cards | Cada linha é um Card sm |
| Várias linhas em um card | divisória | 12 acima e abaixo de cada linha; divisória = 1px `borderTertiary` |
| Altura mínima da linha | 44 | Para o dedo acertar |
| Controle à direita | Switch ou `chevron-right` 20 `iconTertiary` | — |

Item de lista típico (Card sm): Featured icon brand subtle md + título `bodyLargeMedium` `textPrimary` + apoio `bodyMediumRegular` `textTertiary` + chevron ou Switch.

### 6.5 Formulários

| O quê | Valor |
|---|---|
| Botão voltar → título | `spacing['3xl']` 24 |
| Título → subtítulo | `spacing.md` 8 |
| Cabeçalho → campos | `spacing['4xl']` 32 |
| Entre campos | `spacing.xl` 16 |
| Entre grupos de campos (ex.: "Dados pessoais" e "Endereço") | `spacing['4xl']` 32 |
| Título do grupo → opções (Checkbox, Radio, Switch) | `spacing.lg` 12 |
| Entre opções | `spacing.xl` 16 |
| Botão principal | `primary` `xl`, largura total, fixo no fim da tela |

### 6.6 Como revisar um card (checklist)

- [ ] É o componente Card, sem mudar caixa/padding/raio.
- [ ] Todos os espaços usam tokens e crescem quando a relação enfraquece.
- [ ] Ícone a 4 do seu texto.
- [ ] Textos e cores vêm do tema.
- [ ] Cantos de dentro menores que os do card.
- [ ] Na tela: lateral 16, 16 entre cards md, 32 entre seções.

---

## 7. Padrões do app

- **Modo Operação** (Pedidos, Gestor, Mesas, Mais, KDS) → tema **Bordô**.
- **Modo Gestão** (Início, Loja, Ajustes) → tema **Bordô escuro**.
- Os dois modos existem em Light e Dark.
- Componentes específicos do app (Header com abas de modo, banner promocional, barra de navegação) ficam no arquivo Figma **App > Diggy**, não na biblioteca do DS. Para eles, leia o nó no Figma e monte com os tokens e componentes deste documento.

---

## 8. Implementação de referência do tema

Valores resolvidos direto das variáveis do Figma. Copie para o arquivo de tema do app (ou compare com o existente).

```ts
// theme/colors.ts — gerado do Figma Design System v2 (18/12/2026)
// Cores iguais nos dois temas (Bordô e Bordô escuro). Mudam só com o modo.
const schemeColors = {
  light: {
    bgPrimary: '#FCF9FA',
    bgSecondary: '#FFFFFF',
    bgTertiary: '#F5F2F3',
    bgOverlay: '#00000066',
    bgDisabled: '#F5F2F3',
    bgWhite: '#FFFFFF',
    bgNeutral: '#4E3B43',
    bgNeutralSubtle: '#EBE6E8',
    bgNeutralSubtlest: '#F5F2F3',
    bgSuccess: '#117043',
    bgSuccessSubtle: '#B7FBD9',
    bgSuccessSubtlest: '#EFFEF6',
    bgError: '#AE1F09',
    bgErrorSubtle: '#FFCBC3',
    bgErrorSubtlest: '#FFF2F0',
    bgWarning: '#9F410F',
    bgWarningSubtle: '#FDE28A',
    bgWarningSubtlest: '#FFFAEB',
    bgInfo: '#395AA7',
    bgInfoSubtle: '#C9DFF4',
    bgInfoSubtlest: '#F1F7FD',
    bgPink: '#FF8CB0',
    bgPinkSubtle: '#FFCCDC',
    bgPinkSubtlest: '#FFF1F5',
    textPrimary: '#4E3B43',
    textSecondary: '#6C555F',
    textTertiary: '#806C74',
    textPlaceholder: '#B6ADB1',
    textDisabled: '#E0D8DC',
    textWhite: '#FFFFFF',
    textDark: '#14050B',
    textInverse: '#FFFFFF',
    textSuccess: '#117043',
    textError: '#AE1F09',
    textWarning: '#9F410F',
    textInfo: '#395AA7',
    iconPrimary: '#4E3B43',
    iconSecondary: '#6C555F',
    iconTertiary: '#806C74',
    iconContrast: '#000000',
    iconWhite: '#FFFFFF',
    iconDark: '#14050B',
    iconInverse: '#FFFFFF',
    iconSuccess: '#117043',
    iconError: '#AE1F09',
    iconWarning: '#9F410F',
    iconInfo: '#395AA7',
    borderPrimary: '#806C74',
    borderSecondary: '#E0D8DC',
    borderTertiary: '#EBE6E8',
    borderInputActive: '#4E3B43',
    borderInverse: '#FFFFFF',
    borderNeutralSubtle: '#E0D8DC',
    borderSuccessSubtle: '#B7FBD9',
    borderError: '#AE1F09',
    borderErrorSubtle: '#FFCBC3',
    borderWarningSubtle: '#FDE28A',
    borderInfoSubtle: '#C9DFF4',
  },
  dark: {
    bgPrimary: '#0A0A0A',
    bgSecondary: '#171717',
    bgTertiary: '#262626',
    bgOverlay: '#00000099',
    bgDisabled: '#262626',
    bgWhite: '#FFFFFF',
    bgNeutral: '#A3A3A3',
    bgNeutralSubtle: '#404040',
    bgNeutralSubtlest: '#262626',
    bgSuccess: '#3FE996',
    bgSuccessSubtle: '#0F5837',
    bgSuccessSubtlest: '#02311C',
    bgError: '#FF735E',
    bgErrorSubtle: '#8D200F',
    bgErrorSubtlest: '#4D0C02',
    bgWarning: '#FBB824',
    bgWarningSubtle: '#78320F',
    bgWarningSubtlest: '#451803',
    bgInfo: '#78AEE2',
    bgInfoSubtle: '#2F4779',
    bgInfoSubtlest: '#202D4B',
    bgPink: '#FF8CB0',
    bgPinkSubtle: '#8B104D',
    bgPinkSubtlest: '#4E0326',
    textPrimary: '#FAFAFA',
    textSecondary: '#D4D4D4',
    textTertiary: '#A3A3A3',
    textPlaceholder: '#6A6A6A',
    textDisabled: '#525252',
    textWhite: '#FFFFFF',
    textDark: '#0A0A0A',
    textInverse: '#0A0A0A',
    textSuccess: '#7EF7BC',
    textError: '#FFA698',
    textWarning: '#FCCD4D',
    textInfo: '#A3CBED',
    iconPrimary: '#FAFAFA',
    iconSecondary: '#D4D4D4',
    iconTertiary: '#A3A3A3',
    iconContrast: '#FFFFFF',
    iconWhite: '#FFFFFF',
    iconDark: '#0A0A0A',
    iconInverse: '#0A0A0A',
    iconSuccess: '#7EF7BC',
    iconError: '#FFA698',
    iconWarning: '#FCCD4D',
    iconInfo: '#A3CBED',
    borderPrimary: '#737373',
    borderSecondary: '#404040',
    borderTertiary: '#262626',
    borderInputActive: '#A3A3A3',
    borderInverse: '#0A0A0A',
    borderNeutralSubtle: '#404040',
    borderSuccessSubtle: '#0F5837',
    borderError: '#FF735E',
    borderErrorSubtle: '#8D200F',
    borderWarningSubtle: '#78320F',
    borderInfoSubtle: '#2F4779',
  },
} as const;

// Cores de marca. Mudam com o tema E com o modo.
const brandColors = {
  bordo: {
    light: {
      bgHeader: '#D6135A',
      bgBrand: '#D6135A',
      bgBrandContrast: '#87143C',
      bgBrandSubtle: '#FDCDE6',
      bgBrandSubtlest: '#FDF2F7',
      textBrand: '#D6135A',
      iconBrand: '#D6135A',
      borderBrand: '#D6135A',
      borderBrandSubtle: '#FDCDE6',
    },
    dark: {
      bgHeader: '#D6135A',
      bgBrand: '#D6135A',
      bgBrandContrast: '#87143C',
      bgBrandSubtle: '#53041F',
      bgBrandSubtlest: '#340213',
      textBrand: '#F96DAF',
      iconBrand: '#F96DAF',
      borderBrand: '#D6135A',
      borderBrandSubtle: '#87143C',
    },
  },
  bordoEscuro: {
    light: {
      bgHeader: '#4A0A2A',
      bgBrand: '#4A0A2A',
      bgBrandContrast: '#7E1D4E',
      bgBrandSubtle: '#F9D1EC',
      bgBrandSubtlest: '#FCF3F9',
      textBrand: '#971D5B',
      iconBrand: '#971D5B',
      borderBrand: '#4A0A2A',
      borderBrandSubtle: '#F9D1EC',
    },
    dark: {
      bgHeader: '#4A0A2A',
      bgBrand: '#971D5B',
      bgBrandContrast: '#7E1D4E',
      bgBrandSubtle: '#4A0A2A',
      bgBrandSubtlest: '#2E0519',
      textBrand: '#EE78C2',
      iconBrand: '#EE78C2',
      borderBrand: '#971D5B',
      borderBrandSubtle: '#7E1D4E',
    },
  },
} as const;

export type BrandTheme = 'bordo' | 'bordoEscuro';
export type ColorMode = 'light' | 'dark';

export const getColors = (brand: BrandTheme, mode: ColorMode) => ({
  ...schemeColors[mode],
  ...brandColors[brand][mode],
});

// Uso: o modo vem do celular; o tema vem do modo do app (Operação = bordo, Gestão = bordoEscuro).
// const mode: ColorMode = useColorScheme() === 'dark' ? 'dark' : 'light';
// const colors = getColors(appMode === 'gestao' ? 'bordoEscuro' : 'bordo', mode);
```

```ts
// theme/dimensions.ts
export const spacing = {
  none: 0, xxs: 2, xs: 4, sm: 6, md: 8, mdPlus: 10, lg: 12, xl: 16,
  '2xl': 20, '3xl': 24, '4xl': 32, '5xl': 40, '6xl': 48, '7xl': 64,
  '8xl': 80, '9xl': 96, '10xl': 128, '11xl': 160,
} as const;

export const size = {
  none: 0, xxs: 2, xs: 4, sm: 6, md: 8, lg: 12, xl: 16,
  '2xl': 20, '3xl': 24, '4xl': 32, '5xl': 40, '6xl': 48, '7xl': 64,
  '8xl': 80, '9xl': 96, '10xl': 128, '11xl': 160,
} as const;

export const radius = {
  none: 0, xxs: 2, xs: 4, sm: 6, md: 8, lg: 12, xl: 16,
  '2xl': 20, '3xl': 24, full: 9999,
} as const;

export const borderWidth = { none: 0, xs: 1, sm: 1.5, md: 2 } as const;
```

```ts
// theme/typography.ts — ajuste os nomes das fontes ao que foi carregado no app
const font = {
  light: 'Geist_300Light',
  regular: 'Geist_400Regular',
  medium: 'Geist_500Medium',
  semibold: 'Geist_600SemiBold',
} as const;

const heading = {
  h1: { fontFamily: font.medium, fontSize: 48, lineHeight: 53, letterSpacing: -0.96 },
  h2: { fontFamily: font.medium, fontSize: 40, lineHeight: 44, letterSpacing: -0.8 },
  h3: { fontFamily: font.medium, fontSize: 32, lineHeight: 35, letterSpacing: -0.64 },
  h4: { fontFamily: font.medium, fontSize: 28, lineHeight: 31, letterSpacing: -0.28 },
  h5: { fontFamily: font.medium, fontSize: 24, lineHeight: 28, letterSpacing: -0.24 },
  h6: { fontFamily: font.medium, fontSize: 20, lineHeight: 23, letterSpacing: 0 },
};

const bodySizes = {
  Xlarge: { fontSize: 18, lineHeight: 22 },
  Large:  { fontSize: 16, lineHeight: 20 },
  Medium: { fontSize: 14, lineHeight: 18 },
  Small:  { fontSize: 12, lineHeight: 16 },
  Xsmall: { fontSize: 10, lineHeight: 14 },
};

const weights = { Light: font.light, Regular: font.regular, Medium: font.medium, Semibold: font.semibold };

// Gera bodyXlargeLight … bodyXsmallSemibold (20 estilos)
const body = Object.fromEntries(
  Object.entries(bodySizes).flatMap(([s, metrics]) =>
    Object.entries(weights).map(([w, fontFamily]) => [
      `body${s}${w}`,
      { fontFamily, ...metrics, letterSpacing: 0 },
    ]),
  ),
);

export const typography = { ...heading, ...body };
```

---

## 9. Decisões fechadas e exceções (não "corrija")

Estas escolhas foram feitas de propósito pelo design. Não altere ao gerar código:

- **Contraste**: alguns pares ficam abaixo do AA (placeholder, trilhos `bgTertiary`, marca no Bordô escuro Dark, Badge modern no Dark). Foram revisados e aceitos. Não troque tokens para "melhorar contraste".
- **Valores sem token** (use o número): padding horizontal 14 e 18 do Button (md, xl); alturas 22 e 28 do Badge; alturas 36 e 44 de Button/Input; trilho do Switch 36/44; números do Verification code (Geist Medium 48/60 e 60/72, sem text style); traços 4/6/8 do Loading indicator; raio 10 do Verification code sm.
- **Transparência permitida só em**: `bgOverlay`, disabled por opacidade (0.5 / 0.6 no Button), trilho do Loading icon (30%).
- **`textPlaceholder`** tem valor próprio (não é primitiva). Correto assim.
- **Inputs nunca usam a cor da marca** (foco = `borderInputActive`, asterisco = `textError`).
- **Desabilitado = opacidade**, nunca cinza. `textDisabled` existe só para o Date picker.
- **Sem sombras** em nenhum componente (inclusive pino do Switch e do Slider).
- **Estado pressionado**: o DS não define. Não invente cores de "pressed".
- **Textos de exemplo em inglês** em alguns componentes do Figma ("Remember me", "olivia@untitledui.com"): são só placeholders do desenho. No app, use os textos em português da tela.

---

## 10. Checklist antes de entregar uma tela ou componente

- [ ] Nenhum hex, rgb, `fontSize`, `fontFamily` ou espaço numérico solto (exceto seção 9).
- [ ] Componentes do DS reutilizados (Button, Badge, Card, Input field…), sem cópias locais.
- [ ] Ícones Lucide com `size` 16/20/24/28 e cor por token, seguindo a regra do texto ao lado.
- [ ] Espaços seguem a escala de proximidade e as regras de tela (lateral 16, seções 32, fim 32).
- [ ] Raios: dentro menor que fora.
- [ ] Sem sombra, sem transparência fora das exceções.
- [ ] Disabled por `opacity`.
- [ ] Alvos de toque com pelo menos 44 de altura em linhas de lista.
- [ ] Testado nos 4 temas/modos: Bordô Light, Bordô Dark, Bordô escuro Light, Bordô escuro Dark.
- [ ] O que não existia no DS foi avisado ao dev, sem inventar.

---

## 11. Mapa do Figma

| Página | O que tem |
|---|---|
| ↳ Colors | Docs Primitive colors e Semantic colors (token, uso e código) |
| ↳ Typography | 26 estilos Geist |
| ↳ Spacing | Docs Spacing e Sizes |
| ↳ Icons | Lucide (1509) e regras de ícone |
| ↳ Notification dot | Notification dot |
| ↳ Radius | Docs Radius e Border width |
| ↳ Avatars | Avatar, Activity indicator |
| ↳ Flags | Country flag, Payment method |
| ↳ Regras | Card + doc "Cards e layout" (regras da seção 6) |
| ↳ Buttons | Button, Featured icon, Social button, Social icon, Loading icon, File type icon |
| ↳ Badges | Badge, Badge icon |
| ↳ Checkboxes | Checkbox, Radio, Selection control, Checkbox icon |
| ↳ Switch | Switch, Switch item |
| ↳ Input field | Input field, Verification code input field, Verification code digit |
| ↳ Loading | Loading indicator |
| ↳ Tabs | Horizontal tabs, Tab button |
| ↳ Sliders | Slider, Slider handle |
| ↳ Date pickers | Tema do flash-calendar |
| ↳ File upload | File upload, File upload area, File upload item, Progress bar |

Cada página de componente tem uma seção "Testes Finais" com telas de exemplo nos 4 temas/modos: boas referências de uso dos componentes. Atenção: essas telas ainda usam o título de seção antigo (`h6`); a regra atual é a da seção 6.2.
