Cliente (Classe Base)
Armazena dados fundamentais e ações padrão que todo usuário do sistema possui.

Atributos Principais: Nome, CPF, E-mail, Telefone, ID de Usuário.

Comportamentos:

Realizar login no sistema.

Consultar acervo de livros.

Visualizar histórico de empréstimos.

Bibliotecario (Subclasse)
Herda todas as propriedades da classe Cliente e estende suas funcionalidades para permitir a administração do catálogo.

Atributos Adicionais: Registro Funcional (Matrícula), Turno de Trabalho.

Comportamentos Exclusivos:

Cadastrar novos livros no acervo.

Editar ou remover itens do catálogo.

Gerenciar permissões e pendências de clientes.

3. Benefícios do Design
Reaproveitamento de Código: Não é necessário redefinir campos básicos (como nome ou e-mail) para os bibliotecários.

Evolução Contínua: Mudanças feitas em Cliente (como uma nova forma de contato) são automaticamente refletidas em Bibliotecario.

Organização: Separação clara entre ações de usuários comuns e ações administrativas.