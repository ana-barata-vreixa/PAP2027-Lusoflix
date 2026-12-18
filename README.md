# Lusoflix
**PAP 2027 – TGPSI, Escola Secundária de Vergílio Ferreira**
Aluno: Ana de Melo Barata  Turma 12/13.· Nº 2
Professor orientador: Jorge Silva


## Descrição
O projeto é uma plataforma de streaming chamada Lusoflix, desenvolvida para permitir aos utilizadores navegar e consultar um catálogo de filmes e séries. O utilizador pode criar uma conta e iniciar sessão, pesquisar conteúdos, filtrar por género, visualizar informações sobre cada filme ou série (género, classificação etária, avaliação e descrição), ver o respetivo trailer e avaliar o conteúdo. Pode também adicionar filmes e séries à Minha Lista para ver mais tarde. A Minha Lista e as avaliações ficam guardadas numa base de dados MySQL, associadas a cada utilizador. Um administrador gere o catálogo através de um painel de administração.

O projeto utiliza HTML, CSS, JavaScript e Bootstrap na interface, PHP no servidor e MySQL como base de dados, com o objetivo de proporcionar uma experiência simples, intuitiva e responsiva em computadores, tablets e telemóveis.


## Objetivos- 
- Desenvolver uma plataforma de streaming com um design moderno e intuitivo.
- Criar um catálogo organizado de filmes e séries.
- Implementar um sistema de pesquisa de conteúdos e filtros por género.
- Criar contas de utilizador (registo e login).
- Permitir adicionar e remover conteúdos da Minha Lista, guardada na base de dados.
- Apresentar informações detalhadas sobre filmes e séries.
- Mostrar trailers incorporados do YouTube.
- Implementar avaliações de conteúdos.
- Desenvolver um painel de administração para gerir o catálogo.
- Garantir a adaptação da aplicação a diferentes dispositivos.

## Funcionalidades

### Núcleo mínimo (obrigatório)
- [ ] Contas de utilizador (registo e login)
- [ ] Catálogo de filmes e séries
- [ ] Pesquisa de conteúdos e filtro por género
- [ ] Página de detalhe com trailer do YouTube
- [ ] Minha Lista guardada na base de dados
- [ ] Avaliações guardadas na base de dados
- [ ] Painel de administração (inserir, editar e remover filmes e séries)
 
### Extras (se houver tempo)
- [ ] Comentários nas avaliações
- [ ] Gestão de utilizadores pelo administrador
- [ ] Filtro por classificação etária e ordenação por avaliação
- [ ] Editar perfil e alterar password
- [ ] Recomendações / mais populares


## Tecnologias
| Camada | Tecnologia |
|---|---|
| Interface | HTML, CSS, JavaScript e Bootstrap |
| Servidor | PHP |
| Base de dados | MySQL |
| Ambiente de desenvolvimento | WampServer, VS Code, Git e GitHub |

## Base de dados (tabelas previstas)

- utilizador
- genero
- conteudo(filmes e séries, distinguidos pelo campo tipo)
- conteudo_genero
- minha_lista
- avaliacao

O script de criação, com dados de teste, está em sql/lusoflix.sql

Guião: Primeiros passos no GitHub (PAP 2027)

Page 3 of 5

## Planeamento
| Fase | Período | Estado |
| --- | --- | --- |
| Análise e modelação da base de dados | [nov] | Por fazer |
| Desenvolvimento do núcleo mínimo | [dez – mar] | Por fazer |
| Testes e correções | [abr] | Por fazer |
| Relatório e apresentação | [mai – jun] | Por fazer |
## Registo de progresso
- [data] – Criação do repositório e apresentação do projeto.
