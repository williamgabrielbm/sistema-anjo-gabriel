# Sistema de Gestão Escolar — Anjo Gabriel

Protótipo front-end criado para apoiar a rotina de uma escola de contraturno. O sistema organiza cadastros, contratos e mensalidades em uma interface administrativa simples.

## Funcionalidades

- Dashboard com total de alunos e gráfico de matrículas
- Cadastro de aluno e responsável
- Registro de contato, nascimento, vencimento e observações
- Geração de contrato a partir dos dados cadastrados
- Impressão ou salvamento do contrato em PDF
- Controle de mensalidades pagas e pendentes
- Ordenação dos pagamentos pelo dia de vencimento
- Persistência local dos dados no navegador

## Tecnologias

- HTML5
- CSS3
- JavaScript
- Chart.js
- Web Storage API (`localStorage`)

## Como executar

Não há dependências ou etapa de compilação.

1. Baixe ou clone o repositório.
2. Abra o arquivo `index.html` em um navegador moderno.
3. Para uma experiência mais consistente, execute os arquivos com um servidor local, como a extensão Live Server do VS Code.

## Páginas

- `index.html`: dashboard
- `cadastro.html`: cadastro de alunos
- `contratos.html`: geração e impressão de contratos
- `financeiro.html`: acompanhamento das mensalidades

## Armazenamento e privacidade

Este projeto é um **protótipo demonstrativo**. Os dados são armazenados apenas no `localStorage` do navegador utilizado.

Não utilize dados pessoais reais em uma implantação pública. Uma versão de produção deve incluir autenticação, controle de acesso, banco de dados seguro, backups e adequação à LGPD.

## Próximas melhorias

- Separar HTML, CSS e JavaScript em módulos
- Adicionar validação mais completa dos formulários
- Melhorar acessibilidade e responsividade
- Criar autenticação e permissões por perfil
- Integrar uma API e um banco de dados
- Adicionar testes automatizados

## Objetivo do projeto

Praticar construção de dashboards, formulários, manipulação do DOM, armazenamento no navegador e criação de fluxos administrativos voltados a uma necessidade real.

---

Desenvolvido por [William Gabriel Meneghini](https://github.com/williamgabrielbm).
