<html>
<body>
<!--StartFragment--><html><head></head><body><h1>💰 Sistema de Contas a Pagar com Notificação</h1><h2>📌 Visão geral</h2><p>O <strong>Sistema de Contas a Pagar com Notificação</strong> é uma aplicação desktop desenvolvida em <strong>Python</strong>, com interface gráfica em <strong>CustomTkinter</strong> e banco de dados <strong>SQLite</strong>.</p><p>O sistema foi desenvolvido com o objetivo de facilitar o controle de contas a pagar, permitindo cadastrar compromissos financeiros, acompanhar vencimentos, registrar pagamentos, anexar comprovantes e gerenciar usuários.</p><p>Além da funcionalidade financeira, o projeto possui um sistema de <strong>notificações desktop</strong> para alertar sobre contas pendentes e próximas do vencimento.</p><hr><h1>🎯 Objetivo</h1><p>O objetivo principal do sistema é centralizar o controle de contas a pagar em uma aplicação simples e local.</p><p>A aplicação busca reduzir controles manuais e facilitar o acompanhamento de:</p><ul><li><p>Contas pendentes;</p></li><li><p>Contas vencidas;</p></li><li><p>Contas vencendo hoje;</p></li><li><p>Contas próximas do vencimento;</p></li><li><p>Contas pagas;</p></li><li><p>Comprovantes de pagamento.</p></li></ul><hr><h1>🧩 Funcionalidades</h1><h2>🔐 Autenticação</h2><p>O sistema possui autenticação por usuário e senha.</p><p>Também existem diferentes níveis de acesso:</p><pre><code class="language-text">Admin
  ↓
Acesso administrativo

Usuário comum
  ↓
Acesso às funcionalidades permitidas
</code></pre><p>Os usuários podem ser cadastrados, alterados e desativados pelo sistema.</p><hr><h2>📊 Dashboard</h2><p>O sistema possui um dashboard para apresentar informações relacionadas às contas cadastradas.</p><p>O objetivo é permitir uma visão rápida da situação financeira.</p><p>Entre as informações acompanhadas estão:</p><ul><li><p>Quantidade de contas;</p></li><li><p>Situação dos pagamentos;</p></li><li><p>Contas pendentes;</p></li><li><p>Contas vencidas;</p></li><li><p>Vencimentos próximos.</p></li></ul><hr><h2>💰 Cadastro de contas</h2><p>É possível cadastrar contas informando informações como:</p><ul><li><p>Descrição;</p></li><li><p>Valor;</p></li><li><p>Data de vencimento;</p></li><li><p>Status;</p></li><li><p>Data de pagamento.</p></li></ul><p>As contas podem posteriormente ser consultadas e alteradas.</p><hr><h2>🔎 Consulta e filtros</h2><p>O sistema permite consultar as contas cadastradas e utilizar filtros para facilitar a localização dos registros.</p><p>Isso permite trabalhar com uma quantidade maior de informações sem depender de uma consulta manual.</p><hr><h1>✅ Controle de pagamentos</h1><p>O sistema permite:</p><ul><li><p>Registrar pagamentos;</p></li><li><p>Desfazer pagamentos;</p></li><li><p>Atualizar o status das contas;</p></li><li><p>Registrar a data do pagamento.</p></li></ul><p>O histórico permite acompanhar a evolução das contas cadastradas.</p><hr><h1>📎 Comprovantes</h1><p>Uma das funcionalidades do sistema é a possibilidade de anexar comprovantes aos registros.</p><p>São aceitos arquivos como:</p><pre><code class="language-text">PDF
PNG
JPG
</code></pre><p>Os arquivos são armazenados na pasta:</p><pre><code class="language-text">comprovantes/
</code></pre><p>O sistema também permite abrir os comprovantes associados às contas.</p><hr><h1>🔔 Sistema de notificações</h1><p>O sistema possui notificações desktop para alertar sobre contas pendentes.</p><p>A aplicação verifica periodicamente os vencimentos e identifica situações como:</p><pre><code class="language-text">🔴 Conta vencida
🟡 Vencendo hoje
🟠 Vencendo amanhã
</code></pre><p>Enquanto a conta permanecer pendente, os avisos continuam sendo apresentados conforme a lógica definida no sistema.</p><hr><h1>⚙️ Execução em segundo plano</h1><p>Para permitir a verificação periódica dos vencimentos sem bloquear a interface, o projeto utiliza uma <strong>thread em segundo plano</strong>.</p><p>Fluxo simplificado:</p><pre><code class="language-text">Aplicação iniciada
       ↓
Interface carregada
       ↓
Thread de notificações iniciada
       ↓
Verificação periódica
       ↓
Identificação de contas pendentes
       ↓
Notificação ao usuário
</code></pre><p>Essa abordagem permite que a aplicação continue sendo utilizada enquanto as verificações acontecem em segundo plano.</p><hr><h1>📥 Importação de dados</h1><p>O sistema permite importar contas utilizando arquivos:</p><pre><code class="language-text">.csv
.xlsx
.xlsm
</code></pre><p>As informações obrigatórias são:</p><pre><code class="language-text">descricao
valor
data_vencimento
</code></pre><p>E podem ser utilizadas informações adicionais como:</p><pre><code class="language-text">status
data_pagamento
</code></pre><hr><h1>💾 Banco de dados</h1><p>O sistema utiliza <strong>SQLite</strong> como banco de dados local.</p><p>O banco é criado automaticamente na primeira execução.</p><p>Arquivo:</p><pre><code class="language-text">contas_pagar.db
</code></pre><p>A utilização do SQLite permite manter os dados localmente sem a necessidade de configurar um servidor de banco de dados.</p><hr><h1>🏗️ Estrutura do projeto</h1><p>A aplicação foi organizada em módulos para evitar que toda a lógica permanecesse concentrada em um único arquivo.</p><p>Estrutura principal:</p><pre><code class="language-text">Sistema_de_Contas_a_Pagar_com_Notificacao/
│
├── main.py
├── app.py
├── config.py
├── banco.py
├── autenticacao.py
├── contas.py
├── usuarios.py
├── comprovantes.py
├── notificacoes.py
├── componentes_ui.py
├── utilitarios.py
│
├── comprovantes/
│
└── contas_pagar.db
</code></pre><hr><h1>🧱 Responsabilidade dos módulos</h1>
Arquivo | Responsabilidade
-- | --
main.py | Ponto de entrada
app.py | Interface principal e telas
config.py | Configurações
banco.py | Banco de dados
autenticacao.py | Autenticação
contas.py | Controle das contas
usuarios.py | Gerenciamento de usuários
comprovantes.py | Controle dos comprovantes
notificacoes.py | Sistema de notificações
componentes_ui.py | Componentes reutilizáveis
utilitarios.py | Funções auxiliares

<hr><h1>🔄 Fluxo geral do sistema</h1><pre><code class="language-text">              ┌─────────────────┐
              │     Usuário     │
              └────────┬────────┘
                       ↓
              ┌─────────────────┐
              │     Login       │
              └────────┬────────┘
                       ↓
              ┌─────────────────┐
              │    Dashboard    │
              └────────┬────────┘
                       ↓
        ┌──────────────┼──────────────┐
        ↓              ↓              ↓
   ┌─────────┐   ┌──────────┐   ┌────────────┐
   │ Contas  │   │ Usuários │   │Comprovantes│
   └────┬────┘   └──────────┘   └────────────┘
        ↓
   ┌──────────────┐
   │    SQLite    │
   └──────────────┘
        ↑
        │
   ┌──────────────┐
   │ Notificações │
   └──────────────┘
</code></pre><hr><h1>📦 Dependências</h1><p>Para instalar as principais dependências:</p><pre><code class="language-bash">python -m pip install customtkinter notify-py pystray Pillow openpyxl
</code></pre><p>As bibliotecas padrão utilizadas pelo projeto, como <code inline="">sqlite3</code>, <code inline="">tkinter</code>, <code inline="">os</code> e <code inline="">datetime</code>, fazem parte do Python.</p><hr><h1>▶️ Execução</h1><p>Após instalar as dependências:</p><pre><code class="language-bash">python main.py
</code></pre><p>Na primeira execução, o banco de dados será criado automaticamente.</p><hr><h1>🔑 Primeiro acesso</h1><p>O sistema possui um usuário administrativo inicial:</p><pre><code class="language-text">Usuário: admin
Senha: admin123
</code></pre><p>Após o primeiro acesso, recomenda-se alterar a senha padrão.</p><hr><h1>📈 Possibilidades de evolução</h1><p>O projeto possui potencial para evoluir de uma aplicação desktop local para uma solução mais completa.</p><p>Possíveis evoluções:</p><ul><li><p>Interface web;</p></li><li><p>API REST;</p></li><li><p>Banco de dados remoto;</p></li><li><p>Multiempresa;</p></li><li><p>Controle financeiro por categorias;</p></li><li><p>Relatórios financeiros;</p></li><li><p>Dashboard avançado;</p></li><li><p>Controle de permissões mais granular;</p></li><li><p>Backup automático;</p></li><li><p>Integração com serviços externos;</p></li><li><p>Deploy em nuvem;</p></li><li><p>Aplicativo mobile.</p></li></ul><hr><h1>🎓 Aprendizado</h1><p>Este projeto representa uma evolução em relação aos pequenos scripts desenvolvidos durante os estudos de Python.</p><p>Além da linguagem, o desenvolvimento permitiu trabalhar conceitos de:</p><ul><li><p>Arquitetura modular;</p></li><li><p>Interface gráfica;</p></li><li><p>Banco de dados;</p></li><li><p>Autenticação;</p></li><li><p>Manipulação de arquivos;</p></li><li><p>Notificações;</p></li><li><p>Threads;</p></li><li><p>Importação de dados;</p></li><li><p>Organização de código;</p></li><li><p>Controle de versão.</p></li></ul><p>O principal objetivo foi transformar um problema cotidiano em uma aplicação funcional.</p><hr><h1>🚀 Próximas evoluções</h1><p>A evolução natural do projeto é migrar gradualmente de uma aplicação local para uma arquitetura mais escalável.</p><p>Uma possível evolução seria:</p><pre><code class="language-text">Aplicação Desktop
       ↓
API
       ↓
Banco de dados
       ↓
Aplicação Web
       ↓
Cloud
</code></pre><p>Essa evolução permitiria transformar o projeto em uma aplicação com múltiplos usuários e acesso remoto.</p><hr><h2>🔗 Repositório</h2><p><code inline="">UlyssonFN/Sistema_de_Contas_a_Pagar_com_Notificacao</code></p><hr><h2>👨‍💻 Autor</h2><p><strong>Ulysson Fontenele</strong></p><p>Projeto desenvolvido como parte da evolução prática em <strong>Python, Desenvolvimento de Software, Banco de Dados e Automação</strong>.</p></body></html><!--EndFragment-->
</body>
</html>