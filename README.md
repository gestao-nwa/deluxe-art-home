# Deluxe Art Home Improvement — LP para Meta Ads

Landing page de captação (quiz de 5 perguntas + contato) para campanhas Meta.
Página única, sem dependências: `index.html` + `assets/img/`. Página inteira ≈ 0,9 MB.

## Estrutura da página
1. Barra superior com ligar/mandar mensagem + header fixo com CTA
2. **Hero + quiz acima da dobra** (headline muda conforme a UTM, veja abaixo)
3. Faixa de confiança: 4.9★ Google · BBB A+ · Licensed & insured · Financing
4. Serviços (8 cards — clicar seleciona o projeto e abre o quiz)
5. "Stop juggling six contractors. Hire one." (diferenciais)
6. Público: moradores, donos de 2ª casa, donos de imóvel para aluguel
7. Processo em 4 passos
8. Financiamento
9. FAQ
10. CTA final + rodapé (links de SMS Terms/Privacy do site)
11. Barra fixa no mobile (Free quote + ligar)

## Quiz
| # | Pergunta (EN na página) | Opções |
|---|---|---|
| P1 | What project do you have in mind? | Kitchen, Bathroom, Full renovation, Flooring, Countertops, Outdoor & decks, Painting, Repairs |
| P2 | How much are you planning to invest? | Under $10k · $10k–25k · $25k–50k · $50k–100k · Over $100k |
| P3 | When would you like to start? | ASAP · 1–3 months · 3–6 months · Just researching |
| P4 | ZIP code | 5 dígitos; aviso (sem bloquear) se estiver fora da Grand Strand |
| P5 | Do you live in the area or own property here? | Mora e é dono · 2ª casa/aluguel · Comprando imóvel · Inquilino |
| 6 | Contato | Nome, sobrenome, celular, e-mail (opcional), consentimento SMS |

Cada lead recebe um **lead score (0–10)** e a flag **qualified**
(não é "Just researching", não é inquilino e o ZIP é da região).

## Configuração (topo do `index.html`, bloco `LP_CONFIG`)
- `META_PIXEL_ID` — **preencher** com o ID do Pixel/Dataset. Deixe vazio se o Pixel já é disparado pelo GTM (para não duplicar).
- `GTM_ID` — já vem com o container do site do cliente (`GTM-PVSTHKDF`).
- `LEAD_ENDPOINTS` — lista de URLs que recebem o lead (POST JSON). Vem com o endpoint que o funil atual
  (`lp.deluxearthomeimprovement.com`) já usa. Pode adicionar um webhook do CRM (ex.: GHL Inbound Webhook).
  O lead conta como enviado se **pelo menos um** endpoint aceitar.
- `THANK_YOU_URL` — opcional, para redirecionar para uma página de obrigado.

> ⚠️ O endpoint atual não foi testado com envio real (para não criar lead falso). Se a LP for hospedada
> fora do domínio do cliente, o servidor precisa liberar CORS para o novo domínio. Faça 1 lead de teste após publicar.

## Eventos (dataLayer + Pixel)
| Evento | Quando | Pixel |
|---|---|---|
| `quiz_start` | 1ª resposta | custom |
| `quiz_step` | cada pergunta (`step`, `step_name`, `value`) | custom |
| `lead_submit` | lead enviado com sucesso | **Lead** (com `eventID` para deduplicar com CAPI) |
| `QualifiedLead` | lead qualificado | custom — bom para otimizar a campanha em lead de qualidade |
| `click_call` | clique em qualquer telefone | **Contact** |

Advanced Matching: antes do `Lead` o Pixel recebe nome, telefone, e-mail, ZIP e estado (o fbq faz o hash).
O payload do lead inclui `eventId`, `fbp`, `fbc`, todas as UTMs e `fbclid` — prontos para Conversions API.

## Personalização por UTM (message match)
- `utm_term` contendo `financ` → eyebrow "Financing available" e selo de financiamento em destaque.
- `service=`, `utm_term`, `utm_content` ou `utm_campaign` contendo `kitchen`, `bath`, `renovation`, `flooring`,
  `countertops`, `outdoor`/`deck`, `painting` ou `repairs` → headline/subtítulo do serviço e card dele em 1º no quiz.

Exemplo: `...?utm_source=meta-ads&utm_medium=conversao&utm_campaign=auto&utm_content=kitchen&utm_term=financing`

## Publicar
Qualquer hospedagem estática (Vercel, Netlify, Cloudflare Pages, ou uma pasta em `lp.deluxearthomeimprovement.com`).
A página tem `noindex` (é página de anúncio).

## Observações
- As fotos são as do site do cliente, que as identifica como "illustrative design inspiration" — a LP mantém esse aviso.
  Trocar por fotos de obras reais aumenta a conversão.
- Não há depoimentos na LP porque o site não tem nenhum publicado. Adicionar 2–3 avaliações reais do Google é o próximo ganho mais rápido.
