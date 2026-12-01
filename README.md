# Caixa Neon Palms

Caixa da Neon Palms no celular: lucro real do mês, vendas da Shopify em tempo real, vendas manuais, simulação, produtos/combos e ajustes de custos.

- Página estática (GitHub Pages) + banco Supabase (projeto `jg-app`, tabelas `np_*`, acesso só para e-mails em `np_members`).
- Vendas da Shopify chegam pela Edge Function `np-shopify-webhook` (assinatura HMAC com o secret `SHOPIFY_WEBHOOK_SECRET`).
- A chave usada na página é a chave publicável do Supabase; os dados são protegidos por login e RLS.
