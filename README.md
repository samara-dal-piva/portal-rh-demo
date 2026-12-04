# Portal RH + Segurança do Trabalho — versão demo para o Render

Versão standalone (uma única página) do portal de RH e segurança do trabalho da Samara Dal Piva, feita para **apresentar a clientes** e hospedar no Render. Não substitui o portal completo dentro do Muse.

## O que está dentro

- `index.html` — aplicativo de página única em HTML/CSS/JS puro, sem build, sem backend.
- Painel Geral com cartões clicáveis por módulo e gráficos (Chart.js via CDN): custo por área, horas extras e absenteísmo por setor, rotatividade, folha por competência, funil de contratação e clima.
- Módulos: Funcionários, Admissões, Folha de Pagamento, Ponto & Horas Extras, Contratos PJ, Feedback & Clima, Desenvolvimento, Treinamentos, Assinatura Digital, Atestados, Solicitações, Consultoria, Organograma e DISC.
- **Novos módulos:** Desligamentos, Entrevista de Desligamento (só RH/Admin), Solicitações do Coordenador/Gerente ao RH, Abertura de Novas Vagas (Gestor → RH → Direção), Aniversariantes, Tempo de Empresa, Ficha de EPI (com alertas de vencimento/troca) e Trilha de Treinamentos (NRs obrigatórias, progresso por cargo).
- **Seletor de perfil (demo):** Admin, RH, Gestor e Funcionário. O que aparece muda por perfil:
  - Funcionário vê só os próprios dados (holerite, férias, IR, horas extras e saldo).
  - Gestor vê só a própria equipe e indicadores — não vê salário de gestor de outra área.
  - Folha de pagamento completa só para Admin e RH.
- Todos os dados são **fictícios** (empresa demo “Sol & Cia”, 87 funcionários) e ficam só no navegador de quem abre a página. Nenhum dado real da Samara ou de clientes foi usado.

## Como publicar no Render (Static Site)

### Opção A — pelo painel do Render (sem Git)
1. Entre em https://dashboard.render.com → **New + → Static Site**.
2. Em vez de conectar um repositório, faça upload dos arquivos desta pasta (`index.html` e `README.md`) — se o Render pedir um repositório, use a Opção B.
3. Configurações:
   - **Publish Directory:** `.` (a pasta raiz, onde está o `index.html`)
   - **Build Command:** deixe em branco (não há build)
   - **Branch:** a branch principal do repositório
4. Clique em **Create Static Site**. O Render dá um endereço `https://seu-portal.onrender.com` — esse é o link para mostrar aos clientes.

### Opção B — via GitHub (recomendado)
1. Crie um repositório no GitHub (ex.: `portal-rh-demo`) e envie esta pasta:
   ```bash
   cd rh-portal-render
   git init
   git add index.html README.md
   git commit -m "Portal RH demo"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/portal-rh-demo.git
   git push -u origin main
   ```
2. No Render: **New + → Static Site → Build and deploy from a Git repository** → escolha o repositório.
3. **Publish Directory:** `.` — **Build Command:** em branco.
4. **Create Static Site** e copie o link gerado.

### Testar localmente antes
```bash
cd rh-portal-render
python3 -m http.server 8000
# abrir http://localhost:8000
```
Ou apenas abra o `index.html` no navegador (os gráficos precisam de internet, por causa do Chart.js via CDN).

## O que ainda falta para vender de verdade (multi-cliente)

Esta versão é só uma demonstração visual. Para vender como sistema real, ainda falta:

- **Backend + banco de dados** (ex.: Node.js/Python + PostgreSQL no Render) — hoje os dados são fictícios e não são salvos.
- **Autenticação real** (login por e-mail/senha, recuperação de senha) — o seletor de perfil aqui é só uma simulação.
- **Multi-empresa (multi-tenant):** cada empresa cliente com seus próprios dados, totalmente isolados.
- **Integrações reais:** sistema de ponto, contabilidade/folha, eSocial, Gov.br (assinatura), envio de e-mail.
- **Uploads e arquivos:** holerites, atestados por foto, contratos assinados — precisam de armazenamento seguro.
- **LGPD e segurança:** criptografia, logs de acesso, controle fino por perfil, backups.
- **Domínio próprio e HTTPS** (o Render já dá HTTPS no endereço `.onrender.com`).
- **Termos, contrato de venda e preço** por empresa (ex.: mensalidade por funcionário).

## Idioma
Todo o portal está em português (Brasil).
