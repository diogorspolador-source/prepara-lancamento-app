# Prepara Lançamentos — Guia de Deploy

## Passo 1 — Criar tabela no Supabase

Acesse: https://supabase.com → seu projeto → SQL Editor

Cole e execute este SQL:

```sql
CREATE TABLE app_data (
  key TEXT PRIMARY KEY,
  value JSONB,
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

ALTER TABLE app_data ENABLE ROW LEVEL SECURITY;

CREATE POLICY "allow_all" ON app_data
  FOR ALL USING (true) WITH CHECK (true);
```

## Passo 2 — Subir no Vercel

1. Acesse https://github.com e crie um repositório novo chamado `prepara-lancamentos`
2. Suba a pasta `prepara-app` para o repositório (arraste os arquivos ou use git)
3. Acesse https://vercel.com → Add New Project
4. Conecte o repositório `prepara-lancamentos`
5. Clique em **Deploy** — sem configurar nada, o Vercel detecta automaticamente

## Passo 3 — Acessar

Após o deploy, o Vercel vai te dar uma URL como:
`https://prepara-lancamentos.vercel.app`

Compartilhe essa URL com o time — todos verão e editarão os mesmos dados em tempo real.

## Passo 4 — API Key Anthropic (para gerar materiais)

Na primeira abertura, o app vai pedir a API key da Anthropic.
- Obtenha em: https://console.anthropic.com → API Keys
- Cole quando solicitado — fica salva no navegador de cada usuário

## Atualizar o app no futuro

Para atualizar o app com uma nova versão, basta substituir o `index.html` no repositório GitHub — o Vercel faz o redeploy automaticamente.
