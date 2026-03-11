# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Projeto

Magic Wall — instalação artística que transforma uma TV em quadros animados de fotos de família, com animações geradas por IA. Uma cartolina branca com recortes é colocada sobre a TV; a TV exibe uma página web com fundo preto e vídeos/imagens posicionados nos pontos dos recortes.

## Arquitetura

- **Frontend Display:** Página web fullscreen (fundo preto, quadros com posição absoluta) acessada pela Smart TV
- **Frontend Admin:** Painel para configurar quadros, upload de fotos, atribuição foto→quadro, temas
- **Backend API:** Node.js + Fastify, SQLite, CRUD de frames/fotos/animações
- **Worker de Animação:** Job periódico que gera animações via APIs de IA (Runway, Kling, Luma, etc.), usando BullMQ + Redis
- **Storage:** Arquivos locais ou S3-compatible para fotos e animações geradas

Ver `PLAN.md` para detalhes completos, modelos de dados e fases de implementação.

## Linguagem

O projeto é em português brasileiro. Comentários, documentação e comunicação devem ser em pt-BR. Nomes de variáveis e código seguem convenções em inglês.
