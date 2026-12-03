# Crônicas de Crisóres | Sincronização privada

## Estado

A interface foi preparada com opção de salvamento na nuvem, mas **NÃO estará sincronizada** enquanto um projeto Supabase não for configurado e a autenticação for validada. Os dados continuam salvos no navegador. O código da interface é público; **cards e textos do livro não são incluídos nos arquivos públicos**.

## Configuração (administrador)

1. Criar um projeto Supabase da organização do autor.
2. Executar a migração SQL abaixo no editor SQL do projeto, conferindo as políticas de acesso por usuário.
3. Em Supabase → Authentication → URL Configuration, cadastrar `https://cronicasdecrisores-netizen.github.io/Crisores-editorial/` como URL e URL de redirecionamento autorizada.
4. Configurar o provedor de login por e-mail/OTP. Recomenda-se exigir confirmação do e-mail. Não desabilitar confirmação para visitantes.
5. Criar no diretório raiz do site o arquivo `cloud-config.json` com **somente** a URL do projeto e a chave pública (`publishableKey`, ou `anonKey` de projetos antigos), conforme `cloud-config.example.json`. Chave `service_role`/secret jamais deve ser publicada.
6. Abrir o portal, autenticar, verificar a implantação da importação inicial e confirmar o indicador **Salvo na nuvem**.
7. Testar sessões separadas: usuário A não deve ver ou modificar os dados do usuário B. Confirmar que não há conteúdo do livro em arquivos versionados/publicados.
8. Só anunciar o fim dos backups manuais após testes completos, incluindo uso em dois computadores, conflitos e recuperação de conta.

## Preservação e conflitos

- O mesmo `localStorage` da versão 0.6 (`crisores_rpg_editorial_v06`) é mantido. A interface v0.7 não reinicia os cards nem apaga decisões.
- Sem Supabase, a interface continua funcionando localmente, como antes.
- A primeira conexão armazena a fotografia local na nuvem se não houver nenhuma versão remota.
- Se existir uma fotografia remota diferente da local, a sincronização para e pede escolha explícita: **usar a nuvem** ou **manter este navegador**. Não há fusão automática de decisões divergentes.
- Cada atualização usa controle de revisão para impedir sobrescrita silenciosa entre computadores. Em conflito ou falha de rede, o arquivo local continua intacto.
- Conexão com Supabase não implica que a Musa veja as decisões automaticamente na conversa: isso exige uma integração autorizada de leitura, além do banco de dados.
- A conta da pessoa deve ser mantida privada; não publicar e-mails, tokens, backups JSON ou manuscritos no repositório GitHub Pages.


## Migração SQL

```sql
-- Crônicas de Crisóres | Conselho Editorial
-- Configuração do banco privado. Executar no SQL Editor de um projeto Supabase próprio.
-- Nunca desabilitar RLS nesta tabela e nunca publicar uma service_role key no frontend.

create table if not exists public.editorial_documents (
  user_id uuid primary key references auth.users (id) on delete cascade,
  snapshot jsonb not null default '{}'::jsonb,
  revision bigint not null default 1 check (revision > 0),
  updated_at timestamptz not null default now()
);

alter table public.editorial_documents enable row level security;

-- Cada pessoa só pode consultar e alterar seu próprio manuscrito e suas decisões.
drop policy if exists "Editorial: ler o próprio documento" on public.editorial_documents;
create policy "Editorial: ler o próprio documento"
  on public.editorial_documents for select to authenticated
  using ((select auth.uid()) = user_id);

drop policy if exists "Editorial: criar o próprio documento" on public.editorial_documents;
create policy "Editorial: criar o próprio documento"
  on public.editorial_documents for insert to authenticated
  with check ((select auth.uid()) = user_id);

drop policy if exists "Editorial: atualizar o próprio documento" on public.editorial_documents;
create policy "Editorial: atualizar o próprio documento"
  on public.editorial_documents for update to authenticated
  using ((select auth.uid()) = user_id)
  with check ((select auth.uid()) = user_id);

-- Nenhuma policy de delete: a interface não apaga o documento na nuvem.
revoke all on table public.editorial_documents from anon;
grant select, insert, update on table public.editorial_documents to authenticated;

-- updated_at será sempre a data real da última gravação.
create or replace function public.editorial_touch_updated_at()
returns trigger language plpgsql set search_path = '' as $$
begin
  new.updated_at = now();
  return new;
end;
$$;

drop trigger if exists editorial_documents_updated_at on public.editorial_documents;
create trigger editorial_documents_updated_at
  before update on public.editorial_documents
  for each row execute function public.editorial_touch_updated_at();

-- Teste obrigatório antes de produção: usuário A não pode selecionar/alterar
-- snapshot do usuário B; visitante anônimo recebe acesso negado.

```