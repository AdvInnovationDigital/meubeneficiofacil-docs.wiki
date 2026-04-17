# Design System

## Paleta de Cores

### Primary — Azul Confiança (base: `--primary-600` = `#1E40AF`)

| Token | HEX | Uso |
|-------|-----|-----|
| `--primary-50` | `#EFF6FF` | Backgrounds suaves, hover leves |
| `--primary-100` | `#DBEAFE` | Badges informativos |
| `--primary-200` | `#BFDBFE` | Bordas suaves |
| `--primary-300` | `#93C5FD` | Hover secundário |
| `--primary-400` | `#60A5FA` | Ícones decorativos |
| `--primary-500` | `#3B82F6` | Links em texto corrido |
| `--primary-600` | `#1E40AF` | **Base.** Botões primários, headers |
| `--primary-700` | `#1E3A8A` | Hover de botões primários |
| `--primary-900` | `#172554` | Texto sobre fundos primários claros |

### Secondary — Verde Institucional (base: `--secondary-600` = `#16A34A`)

| Token | HEX | Uso |
|-------|-----|-----|
| `--secondary-50` | `#F0FDF4` | Fundo de sucesso |
| `--secondary-100` | `#DCFCE7` | Badges "Grátis" |
| `--secondary-500` | `#22C55E` | Ícones de sucesso |
| `--secondary-600` | `#16A34A` | **Base.** CTAs de confirmação positiva |
| `--secondary-700` | `#15803D` | Hover de CTAs verdes |

### Accent — Laranja Acolhedor (base: `--accent-600` = `#EA580C`)

Reservado para o CTA principal de **geração de documento**, para máxima conversão.

| Token | HEX | Uso |
|-------|-----|-----|
| `--accent-500` | `#F97316` | CTAs de alta conversão |
| `--accent-600` | `#EA580C` | **Base.** Botão "Gerar documento" |
| `--accent-700` | `#C2410C` | Hover |

### Neutros

| Token | HEX | Uso |
|-------|-----|-----|
| `--neutral-50` | `#F9FAFB` | Seções alternadas |
| `--neutral-100` | `#F3F4F6` | Fundo de inputs default |
| `--neutral-200` | `#E5E7EB` | Bordas |
| `--neutral-400` | `#9CA3AF` | Placeholder |
| `--neutral-500` | `#6B7280` | Texto secundário |
| `--neutral-700` | `#374151` | Texto corrido em fundo claro |
| `--neutral-900` | `#111827` | **Texto principal** |

### Semânticas

| Token | Uso |
|-------|-----|
| `--success-bg` / `--success-fg` | Toasts e alerts de sucesso |
| `--warning-bg` / `--warning-fg` | Avisos não críticos |
| `--error-bg` / `--error-fg` | Erros |
| `--info-bg` / `--info-fg` | Mensagens informativas |

## Tipografia

**Fonte principal:** Inter (via `next/font/google`).

### Escala

| Token | Tamanho | Uso |
|-------|---------|-----|
| `text-xs` | 12 px | Microcopy de rodapé |
| `text-sm` | 14 px | Labels de inputs, texto auxiliar |
| `text-base` | 16 px | **Mínimo de texto corrido** |
| `text-lg` | 18 px | Parágrafos importantes |
| `text-xl` | 20 px | H6 / subtítulos |
| `text-2xl` | 24 px | H5 |
| `text-3xl` | 30 px | H4 |
| `text-4xl` | 36 px | H3 / hero mobile |
| `text-5xl` | 48 px | H2 / hero mobile grande |
| `text-6xl` | 60 px | H1 hero desktop |

**Pesos:** 400 (regular), 500 (medium), 600 (semibold), 700 (bold). **Nunca usar 300.**

## Espaçamento

Escala de 4 px alinhada ao Tailwind: `space-1` (4 px) até `space-64` (256 px).

- `space-4` (16 px): padding lateral padrão mobile.
- `space-6` (24 px): padding lateral tablet.
- `space-8` (32 px): padding interno de cards.
- `space-12` a `space-24`: espaço entre seções.

## Border Radius

| Token | Valor | Uso |
|-------|-------|-----|
| `rounded-lg` | 8 px | **Padrão** para inputs e botões |
| `rounded-xl` | 12 px | **Padrão** para cards |
| `rounded-2xl` | 16 px | **Padrão** para modais e bottom sheets |
| `rounded-full` | 9999 px | Avatares, botão flutuante de IA |

## Iconografia

- **Biblioteca:** Lucide React.
- **Tamanhos:** 16 px (inline), 20 px (inputs/botões), 24 px (CTAs/cards), 32 px (seções).
- **Stroke width:** 2 (default Lucide).
- **Regra:** ícones nunca aparecem sozinhos — sempre com texto visível ou `aria-label`.

## Breakpoints (Mobile-first)

| Breakpoint | Largura mínima | Uso |
|------------|----------------|-----|
| Default | 0 | Mobile |
| `sm` | 640 px | Mobile grande |
| `md` | 768 px | Tablet portrait |
| `lg` | 1024 px | Tablet landscape / desktop pequeno |
| `xl` | 1280 px | Desktop padrão |
| `2xl` | 1536 px | Desktop grande |

**Largura máxima de conteúdo legível:** 640 px para texto corrido.

## Componentes Base

### Form
- `Button` (sm/md/lg/xl — 32/40/48/56 px) com variantes: `primary`, `secondary`, `outline`, `ghost`, `link`, `destructive`, `accent`
- `Input`, `Textarea`, `Select`
- `Checkbox`, `Radio`, `Switch`, `Slider`
- `DatePicker`, `PhoneInput`, `CPFInput`, `CurrencyInput`, `PinInput`, `FileUpload`

### Feedback e Overlays
- `Toast`, `Alert`
- `Dialog/Modal`, `Drawer` (Bottom Sheet em mobile)
- `Tooltip` (uso restrito), `Popover`
- `Skeleton`, `Spinner`, `ProgressBar`

### Estrutura
- `Card`, `Accordion`, `Tabs`, `Separator`
- `Badge` (com variante dedicada `free` e `paid`), `Avatar`
- `Breadcrumb` (desktop), `Stepper` (horizontal/compact/vertical)

### Navegação
- `Header` (variantes `default`, `minimal`, `checkout`)
- `Footer`, `BackButton`, `MobileNav`

### Componentes Específicos do Produto
- `BenefitCard` — apresenta benefício identificado com tag de aderência e CTA de geração
- `PriceTag` — variantes `free`, `paid`, `paid-discounted`
- `TrustBar` — selos de LGPD, SSL, Mercado Pago, CNPJ
- `AIChatBubble` — mensagem do assistente IA
- `AIFloatingButton` — botão flutuante persistente para abrir o chat
