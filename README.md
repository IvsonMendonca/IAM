# IAM - Laboratório de Estudos AWS

Laboratório prático de estudos sobre **AWS Identity and Access Management (IAM)** — criação de usuários, grupos e permissões.

## Estrutura deste repositório
- `README.md` (este arquivo)
- `policies/`
  - `s3-readonly.json`
  - `ec2-readonly.json`
  - `ec2-admin-start-stop.json`
- `cli/`
  - `commands.sh` (comandos AWS CLI usados no laboratório)

---

## Guia passo a passo (console) — tarefas do laboratório

### Tarefa 1 — Criar política de senha
1. Console AWS → pesquise **IAM** → **Account settings**.  
2. Clique **Change password policy** e configure:
   - Minimum password length: **10**
   - Marque: require uppercase, lowercase, numbers, symbols
   - Enable password expiration: **90 dias**
   - Prevent password reuse: **5**
3. Salve.

### Tarefa 2 — Explorar usuários e grupos
1. IAM → **Users**: veja `user-1`, `user-2`, `user-3`.  
2. IAM → **User groups**: veja `S3-Support`, `EC2-Support`, `EC2-Admin`.  
3. Abra cada grupo e veja as policies anexadas (Managed vs Inline).

### Tarefa 3 — Adicionar usuários aos grupos
1. IAM → **User groups** → selecione (`S3-Support`) → **Users** → **Add users** → marque `user-1` → Add Users.  
2. Faça o mesmo para `user-2` → `EC2-Support` e `user-3` → `EC2-Admin`.

### Tarefa 4 — Testar permissões (janela anônima)
1. IAM Dashboard → copie o **IAM Sign-in URL**.
2. Abra janela anônima e faça login como `user-1` / `Lab-Password1` → teste S3 (deve conseguir ver buckets) → teste EC2 (deve dar **not authorized**).
3. Repita com `user-2` e `user-3` conforme o cenário descrito no laboratório.

---

## Como usar os arquivos `policies/*.json`
- No Console AWS → IAM → **Policies** → **Create policy** → aba **JSON** → cole o JSON do arquivo → **Review policy** → **Create policy**.
- Depois: IAM → **User groups** → abra um grupo → **Attach policies** → selecione a policy criada.

---

## Autor
Ivson Mendonça  
Data: 2025-08-12




