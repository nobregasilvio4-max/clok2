/*
          # [Structural] Criar Tabela de Domínios
          Cria a tabela `domains` para armazenar os domínios dos utilizadores e implementa políticas de segurança (RLS).

          ## Query Description: 
          Esta operação é segura e não afeta dados existentes. Irá criar uma nova tabela `domains` para armazenar informações sobre os domínios adicionados pelos utilizadores. Também cria políticas de Row Level Security (RLS) para garantir que cada utilizador só possa aceder aos seus próprios domínios, protegendo a privacidade dos dados.

          ## Metadata:
          - Schema-Category: "Structural"
          - Impact-Level: "Low"
          - Requires-Backup: false
          - Reversible: true

          ## Structure Details:
          - Tabela criada: `public.domains`
          - Colunas: `id`, `user_id`, `domain_name`, `status`, `created_at`
          - Relações: `user_id` referencia `auth.users(id)`

          ## Security Implications:
          - RLS Status: Enabled
          - Policy Changes: Yes (novas políticas para a tabela `domains`)
          - Auth Requirements: As políticas requerem que o utilizador esteja autenticado.
          
          ## Performance Impact:
          - Indexes: Um índice é criado na chave estrangeira `user_id` para otimizar as consultas.
          - Triggers: Nenhum.
          - Estimated Impact: Mínimo.
          */

-- 1. CRIAR A TABELA `domains`
CREATE TABLE public.domains (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
    domain_name TEXT NOT NULL,
    status TEXT NOT NULL DEFAULT 'pending', -- pending, active, error
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Adicionar um índice na coluna user_id para melhorar a performance das pesquisas
CREATE INDEX idx_domains_user_id ON public.domains(user_id);

-- Adicionar comentários para clareza
COMMENT ON TABLE public.domains IS 'Armazena os domínios pertencentes aos utilizadores.';
COMMENT ON COLUMN public.domains.status IS 'O estado de verificação do domínio (pending, active, error).';

-- 2. ATIVAR ROW LEVEL SECURITY (RLS)
ALTER TABLE public.domains ENABLE ROW LEVEL SECURITY;

-- 3. CRIAR POLÍTICAS DE RLS
-- Os utilizadores podem ver os seus próprios domínios.
CREATE POLICY "Allow users to see their own domains"
ON public.domains
FOR SELECT
USING (auth.uid() = user_id);

-- Os utilizadores podem inserir domínios para si próprios.
CREATE POLICY "Allow users to insert their own domains"
ON public.domains
FOR INSERT
WITH CHECK (auth.uid() = user_id);

-- Os utilizadores podem atualizar os seus próprios domínios.
CREATE POLICY "Allow users to update their own domains"
ON public.domains
FOR UPDATE
USING (auth.uid() = user_id);

-- Os utilizadores podem apagar os seus próprios domínios.
CREATE POLICY "Allow users to delete their own domains"
ON public.domains
FOR DELETE
USING (auth.uid() = user_id);
