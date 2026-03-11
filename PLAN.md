# Magic Wall

## Visão Geral

Magic Wall transforma uma TV antiga em uma instalação artística viva. Uma cartolina branca é colocada sobre a tela da TV, com recortes estratégicos que revelam "quadros" animados — fotos de família que ganham vida diariamente com animações geradas por IA.

A TV exibe uma página web em tela cheia com fundo preto. Nos pontos exatos dos recortes da cartolina, vídeos/animações são renderizados, criando a ilusão de quadros mágicos flutuando em uma parede branca.

## Conceito Visual

```
┌─────────────────────────────────┐
│  CARTOLINA BRANCA (sobre a TV)  │
│                                 │
│   ┌─────┐       ┌───────────┐  │
│   │foto1│       │  foto2    │  │
│   │     │       │           │  │
│   └─────┘       └───────────┘  │
│                                 │
│        ┌──────┐                 │
│        │foto3 │    ┌─────┐     │
│        │      │    │foto4│     │
│        └──────┘    └─────┘     │
│                                 │
└─────────────────────────────────┘
        (TV por trás)
```

## Arquitetura

### Componentes

1. **Frontend (Display)** — Página web fullscreen que a Smart TV acessa
2. **Frontend (Admin)** — Painel para configurar quadros, fotos e animações
3. **Backend API** — Gerencia configurações, fotos e fila de geração
4. **Worker de Animação** — Robô que gera animações periodicamente via IA
5. **Storage** — Armazena fotos originais e animações geradas

### Stack Proposta

- **Frontend:** React + Vite (SPA leve para a TV, painel admin separado)
- **Backend:** Node.js + Fastify
- **Banco:** SQLite (simplicidade, projeto pessoal)
- **Storage:** Sistema de arquivos local ou S3-compatible
- **Fila:** BullMQ + Redis (para jobs de geração)
- **Deploy:** Docker Compose (self-hosted, roda em um Raspberry Pi ou mini PC)

## Funcionalidades

### 1. Display (o que a TV mostra)

- Página com fundo preto puro (`#000000`)
- Cada quadro é um `<div>` com posição absoluta (`top`, `left`, `width`, `height` em pixels)
- Dentro de cada quadro, um `<video>` ou `<img>` animado (WebP/GIF/MP4) em loop
- Transições suaves quando uma nova animação é carregada
- Auto-refresh: busca novas animações sem recarregar a página (polling ou WebSocket)
- Modo "dormir": desliga os quadros em horários configuráveis (economia de energia)

### 2. Painel Admin

- **Calibração da tela:** informar resolução da TV para posicionamento preciso
- **Editor de quadros:**
  - Arrastar e redimensionar retângulos sobre um preview da tela
  - Exportar guia de corte (PDF/imagem com marcações para recortar a cartolina)
- **Galeria de fotos:** upload de fotos de família, organização por álbuns/tags
- **Atribuição foto → quadro:** selecionar quais fotos aparecem em cada quadro
- **Configuração de rotação:**
  - Frequência de troca (diária, a cada X horas, etc.)
  - Modo: sequencial, aleatório, por tema
- **Configuração de temas:** ativar/desativar fontes de contexto (feriados, clima, etc.)
- **Preview:** simular como a TV vai exibir os quadros

### 3. Motor de Animação

O coração do projeto. Um worker que roda periodicamente e:

1. Seleciona a próxima foto a animar (baseado na rotação configurada)
2. Determina o **tema** da animação (ver seção Temas)
3. Monta o prompt para a API de geração
4. Chama a API (Grok Imagine, Runway, Kling, Luma, etc.)
5. Salva o resultado e atualiza o display

#### APIs de Geração Candidatas

| API | Tipo | Notas |
|-----|------|-------|
| **Grok Imagine (xAI)** | Imagem | Bom para estilização de fotos |
| **Runway Gen-3** | Vídeo | Image-to-video com controle de movimento |
| **Kling AI** | Vídeo | Boa qualidade, preço acessível |
| **Luma Dream Machine** | Vídeo | Image-to-video fluido |
| **Stable Diffusion + AnimateDiff** | Vídeo | Self-hosted, sem custo de API |
| **Replicate** | Vários | Hub de modelos, paga por uso |

Estratégia: abstrair a API de geração atrás de uma interface, permitindo trocar o provider facilmente.

### 4. Sistema de Temas

Cada animação é gerada com um **tema contextual** que influencia o prompt. Fontes de contexto:

#### Feriados e Datas Especiais
- Calendário brasileiro de feriados
- Aniversários da família (cadastrados no admin)
- Datas comemorativas (Dia das Mães, Natal, etc.)
- Prompt exemplo: *"foto de família em estilo natalino, com neve caindo suavemente"*

#### Clima
- API de clima (OpenWeatherMap, etc.) baseada na localização
- Se está chovendo → animação com gotas d'água
- Sol forte → luz dourada e brilho
- Prompt exemplo: *"foto iluminada por luz quente de pôr do sol"*

#### Agenda/Calendário
- Integração com Google Calendar
- Se há um evento de viagem → tema de aventura
- Se é segunda-feira → tema motivacional

#### Redes Sociais / Notícias
- Trending topics do X/Twitter
- Headlines de notícias (RSS)
- Gera temas que refletem o zeitgeist

#### Roteiro Programável
- O usuário pode criar uma sequência manual de temas
- Exemplo: "Semana 1: Art Nouveau, Semana 2: Pop Art, Semana 3: Aquarela"
- Cronograma de temas com data de início e fim

#### Mistura de Contextos
- Os contextos podem ser combinados com pesos configuráveis
- Exemplo: 50% feriado + 30% clima + 20% aleatório
- Fallback para tema aleatório se nenhum contexto especial estiver ativo

### 5. Cache e Economia

- Pré-gerar animações em lote (ex: gerar 7 animações de uma vez para a semana)
- Cache de animações já geradas, reutilizáveis
- Configurar orçamento mensal de API (limitar gastos)
- Modo offline: se a API falhar, usar animações do cache

## Modelos de Dados

### Frame (Quadro)
```
id, name, x, y, width, height, z_index, active
```

### Photo (Foto)
```
id, original_url, thumbnail_url, tags, uploaded_at
```

### Animation (Animação Gerada)
```
id, photo_id, frame_id, file_url, theme, prompt_used,
provider, duration_seconds, generated_at, expires_at
```

### Schedule (Programação)
```
id, frame_id, photo_id, animation_id, starts_at, ends_at
```

### ThemeConfig (Configuração de Tema)
```
id, source_type (holiday|weather|calendar|social|manual),
enabled, weight, config_json
```

## Fluxo de Uso

1. **Setup inicial:**
   - Instalar Magic Wall no servidor (Docker)
   - Acessar painel admin, configurar resolução da TV
   - Posicionar os quadros no editor visual
   - Imprimir/exportar guia de corte → recortar a cartolina
   - Fixar cartolina sobre a TV

2. **Uso diário:**
   - Upload de fotos no painel admin
   - Atribuir fotos aos quadros
   - Configurar frequência e temas
   - O worker gera animações automaticamente
   - A TV exibe as animações atualizadas

3. **Manutenção:**
   - Trocar fotos quando quiser
   - Ajustar temas sazonalmente
   - Monitorar uso de API e custos

## Fases de Implementação

### Fase 1 — MVP
- [ ] Backend API básico (CRUD de frames, fotos, animações)
- [ ] Frontend display (página preta com quadros posicionados)
- [ ] Upload de fotos e atribuição manual a quadros
- [ ] Integração com 1 API de geração (Runway ou Kling)
- [ ] Worker básico com frequência fixa (1x/dia)
- [ ] Admin simples para configurar posições dos quadros

### Fase 2 — Temas e Contexto
- [ ] Sistema de temas com feriados brasileiros
- [ ] Integração com API de clima
- [ ] Roteiro programável de temas
- [ ] Cache inteligente e pré-geração em lote

### Fase 3 — Admin Avançado
- [ ] Editor visual drag-and-drop para posicionar quadros
- [ ] Exportação de guia de corte (PDF)
- [ ] Preview em tempo real
- [ ] Configuração de pesos de contexto
- [ ] Dashboard de custos de API

### Fase 4 — Integrações
- [ ] Google Calendar
- [ ] Trending topics / notícias
- [ ] Múltiplos providers de geração com fallback
- [ ] Modo offline robusto

### Fase 5 — Refinamento
- [ ] Transições cinematográficas entre animações
- [ ] Modo "galeria" (rotação automática de fotos no mesmo quadro)
- [ ] Suporte a múltiplos displays/TVs
- [ ] App mobile para admin
- [ ] Compartilhamento de temas entre usuários

## Considerações Técnicas

- **Performance na TV:** Smart TVs têm browsers limitados. Manter o frontend leve, evitar frameworks pesados no display. Considerar apenas CSS animations + `<video>` nativo.
- **Formato de vídeo:** MP4 (H.264) para máxima compatibilidade com Smart TVs. WebM como alternativa.
- **Resolução:** Gerar animações na resolução exata do quadro (não da TV inteira) para economizar processamento e custo de API.
- **Burn-in/OLED:** Como a cartolina cobre a maior parte da tela e o fundo é preto, o risco de burn-in em OLEDs é mínimo. Em LCDs não há problema.
- **Rede local:** O servidor pode rodar na rede local (Raspberry Pi), a TV acessa via IP local. Sem necessidade de expor à internet (exceto para APIs externas).
