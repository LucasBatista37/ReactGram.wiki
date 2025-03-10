# Principais Prints do Projeto

Esta página reúne todos os principais prints das telas da aplicação, com breves descrições de cada funcionalidade.

---

## Tela de Login

Nesta tela, o usuário insere **email** e **senha** para acessar o sistema.

![Tela de Login](https://github.com/user-attachments/assets/84a18bc3-8f04-4421-9aed-0dd06ab24e8a)

**Observações**:
- Caso as credenciais estejam incorretas, aparece uma mensagem de erro informando “usuário não encontrado” ou “senha inválida”.
- Se o email estiver em formato incorreto, o sistema alerta o usuário para inserir um email válido.

---

## Tela de Cadastro

Aqui, o usuário pode criar uma nova conta preenchendo campos como **nome**, **email**, **senha** e **confirmação de senha**.

![Tela de Cadastro](https://github.com/user-attachments/assets/023ebe5d-ae28-4e7d-9345-b10cdaab41a7)

**Detalhes**:
- Após inserir os dados, o backend criptografa a senha (por exemplo, com JWT ou outra biblioteca) e armazena no banco de dados.
- Todos os campos têm validação (verifica email, confirmação de senha, campos vazios etc.).

---

## Tela Principal (Posts / Dashboard)

Ao fazer login, o usuário é direcionado para a tela **Principal** (ou **Dashboard**), onde pode ver postagens dele e de outros usuários.

![Tela Principal](https://github.com/user-attachments/assets/294f9375-018c-4117-b7d9-4565690faa2b)

**Recursos**:
- **Campo de pesquisa**: permite filtrar postagens.
- **Imagem e título** da publicação: identifica cada post.
- **Usuário que publicou** e **quantidade de Likes**: mostra autor e engajamento.
- **Botão “Ver mais”**: direciona para a tela de detalhes daquele post.

---

## Tela de Visualizar Post

Nesta tela, o usuário pode ver detalhes de um post específico. Ele chega aqui ao clicar em “Ver mais” na tela principal.

![Tela de Visualizar Post](https://github.com/user-attachments/assets/fe3cfa30-c2bc-4c13-aaa4-f357a04f3daf)

**Recursos**:
- **Imagem do post** em destaque.
- **Título**, **usuário que publicou** e **likes**.
- **Comentários**: o usuário pode inserir e visualizar comentários.

---

## Tela de Compartilhar Post

Nesta tela, o usuário publica novos posts e também pode visualizar, editar ou excluir os posts já criados por ele.

![Tela de Compartilhar Post](https://github.com/user-attachments/assets/e807b6c5-03ad-4edf-8a3a-a76b4e01429e)

**Recursos**:
- **Inserir título** do post.
- **Adicionar imagem** para a publicação.
- **Lista de posts do usuário** com botões de ação (visualizar, editar, excluir).

---

## Tela de Editar Post

Nesta página, o usuário pode modificar o conteúdo de um post criado anteriormente.

![Tela de Editar Post](https://github.com/user-attachments/assets/9f7314eb-8934-4123-b6b6-997bf5b8eb1b)

**Recursos**:
- **Editar título** e/ou texto do post.
- Substituir a imagem.
- **Atualizar** ou **Cancelar** edição.

---

## Tela de Perfil

Nesta tela, o usuário pode atualizar informações pessoais, como **nome**, **bio**, **foto de perfil** e também alterar sua **senha**.

![Tela de Perfil](https://github.com/user-attachments/assets/a4d3e8c9-53c3-4a43-a805-2e74f7bceb8b)

**Recursos**:
- **Alterar nome e bio**.
- **Trocar foto** de perfil.
- **Mudar senha** (processo de validação incluso).

---

## Observações Finais

- O backend utiliza **criptografia** de senha usando JWT, garantindo segurança no armazenamento.
- As validações asseguram que o usuário preencha todos os campos corretamente.