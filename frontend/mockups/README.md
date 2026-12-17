# Mockups estáticos (DEISI2256)

Ecrãs principais da plataforma de TFC em HTML e CSS estáticos, pedidos pelo orientador na Reunião 8 (18/11). Os dados são fictícios (baseados nos dados de demonstração do backend) e os botões não gravam nada.

**Como abrir:** abrir `index.html` no browser, ou, no Codespaces, correr `python3 -m http.server 8080` nesta pasta e abrir a porta 8080.

**Proposta → Tema → TFC:** uma proposta é o que alguém submete; depois de aceite e publicada passa a tema, a que os alunos se candidatam; quando é atribuída passa a TFC. O estado mostra sempre a fase.

As opções de cada perfil na página inicial (`index.html`) são as mesmas do menu.

| Perfil | Menu | Ecrãs |
|---|---|---|
| Aluno | Temas · Candidaturas · Propostas | Lista de temas compacta: cada tema abre no sítio, com os detalhes e a candidatura individual ou com um colega (ao abrir um, os outros fecham); candidaturas por ordem de preferência, com as propostas dos colegas na mesma lista; as minhas propostas |
| Docente | As minhas propostas · Selecionar candidatos · Nova proposta | Propostas em todas as fases; seleção de candidatos, com cada tema a abrir no sítio; formulário de nova proposta |
| Coordenação | Temas e atribuições · Nova proposta · Configuração | Temas e atribuições; selecionar, confirmar e publicar a atribuição; Configuração, com quatro separadores: ano letivo e calendário (UC-01.1), cursos e grupos de cursos (UC-01.3), utilizadores e perfis (UC-01.2) e importação dos dados da plataforma atual (UC-01.5) |

**Revisões:** Reunião 9 (25/11) — terminologia proposta, tema e TFC; menu do aluno; propostas dos colegas na lista de candidaturas; colega só nas candidaturas em grupo. Reunião de 02/12 — listas compactas que abrem no sítio (`<details>`, sem JavaScript), candidatura dentro do tema em vez de numa página à parte, índice igual aos menus, «Selecionar candidatos» no menu do docente.

**Módulo 1 (dezembro de 2026):** as páginas da Configuração são as do primeiro módulo do planeamento (base e importação). Cada fase e cada utilizador mostram o estado em texto (por exemplo «Aluno · não elegível (menos de 90 ECTS)»), e os exemplos seguem os casos de teste dos casos de uso (CT-01.1.2, CT-01.2.1, CT-01.2.2, CT-01.3.1 e CT-01.5.2).

**CSS:** `css/mockups.css` começa com as variáveis de formatação (tipo e tamanho de letra, cores, espaços). O botão «Modo escuro» só redefine as variáveis de cor. Todas as combinações de cor têm contraste de pelo menos 4,5:1, nos dois temas, e as páginas foram verificadas com o axe-core (regras WCAG 2 A e AA) sem erros, nos dois modos, e a 375 px de largura sem scroll horizontal.

Os ecrãs das avaliações (por docente e de controlo) ficam para uma fase seguinte.
