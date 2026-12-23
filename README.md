# Sistema de Livraria: CRUD em PHP e PostgreSQL

Exercício prático da disciplina de Programação Web: um CRUD de livros e autores escrito em PHP puro, com banco PostgreSQL e relacionamento 1:N entre as entidades.

## Funcionalidades

- Cadastro de autores (nome e data de nascimento)
- Cadastro de livros (título, ISBN, ano de publicação e autor), com o autor escolhido em uma lista carregada do banco
- Listagem dos livros com o nome do autor, obtido via `JOIN`
- Edição de livros com formulário pré-preenchido
- Exclusão de livros com confirmação no navegador

## Modelo de dados

Um autor pode ter vários livros; cada livro pertence a um único autor. Ao excluir um autor, os livros dele são removidos (`ON DELETE CASCADE`).

| Tabela | Campos |
|---|---|
| `aquiles_ascar.autor` | `id_autor` (PK), `nome`, `data_nascimento` |
| `aquiles_ascar.livro` | `id_livro` (PK), `titulo`, `isbn`, `ano_publicacao`, `id_autor` (FK) |

O script de criação do schema e das tabelas está no arquivo `ScriptSql`.

## Tecnologias

- PHP com a extensão `pgsql` (`pg_connect`, `pg_query`)
- PostgreSQL
- HTML e CSS

## Estrutura do projeto

| Arquivo | Função |
|---|---|
| `conecta.php` | Conexão com o PostgreSQL |
| `cad_autor.php` / `cadastrar_autor.php` | Formulário e inserção de autor |
| `cad_livro.php` / `cadastrar_livro.php` | Formulário e inserção de livro |
| `listar_livros_autores.php` | Listagem de livros com autor |
| `editar_livro.php` / `salvar_livro.php` | Formulário e atualização de livro |
| `excluir_livro.php` | Exclusão de livro |
| `style.css` | Estilos |
| `ScriptSql` | Script SQL do banco |

## Como executar

Pré-requisitos: um servidor Apache com PHP (por exemplo, XAMPP) e acesso a um PostgreSQL.

1. Execute o conteúdo de `ScriptSql` no seu PostgreSQL (DBeaver, pgAdmin ou `psql`). Ele cria o schema `aquiles_ascar` e as duas tabelas.
2. Ajuste host, porta, banco, usuário e senha em `conecta.php` para o seu ambiente.
3. Habilite a extensão PostgreSQL do PHP: no `php.ini`, remova o `;` da linha `;extension=pgsql` e reinicie o Apache.
4. Copie os arquivos do projeto para uma pasta dentro de `htdocs` (ex.: `C:\xampp\htdocs\ProjetoWeb\`).
5. Acesse `http://localhost/ProjetoWeb/cad_autor.php`.

## Autor

Aquiles Ascar: disciplina de Programação Web.
