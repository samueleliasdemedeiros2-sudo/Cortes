# ClipForge Pro 2.0 — Motor local (sem IA externa)

Backend MP4-only com **análise 100% local** via FFmpeg/FFprobe.

## O que mudou nesta linha

- Removida a dependência de OpenRouter / Gemini / qualquer API de IA.
- Cortes **smart**: detecção de mudança de cena (`select=gt(scene,...)`) + distribuição temporal.
- Cortes **minute**: segmentos sequenciais de até 60 segundos.
- Nenhuma chave de API de IA é necessária para o editor funcionar.

## Limitação importante (linguagem honesta)

O modo smart é uma **heurística técnica** (cenas + tempo). Ele **não** compreende semanticamente fala, emoções ou “potencial viral”.

## API de vídeo

1. `POST /api/upload` — multipart MP4
2. `POST /api/analisar` — `{ uploadId, cutMode: "smart"|"minute", clipCount }`
3. `POST /api/download` — `{ uploadId, start, duration (<=60), format }`
4. `POST /api/silencios` — detecção de silêncio via FFmpeg

## Auth / pontos / VIP / PIX / PostgreSQL

Mantidos. Configure `DATABASE_URL` e `MP_ACCESS_TOKEN` em produção.

## Frontend

Dashboard 2.0: Início · Criar · Biblioteca · Conta.
