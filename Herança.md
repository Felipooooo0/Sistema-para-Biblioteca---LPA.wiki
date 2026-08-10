## 1. `Cliente` <sub style="color: #6a737d;">(Classe Base)</sub>

![Tipo: Superclasse](https://img.shields.io/badge/Tipo-Superclasse-blue?style=flat-square)
![Acesso: Padrão](https://img.shields.io/badge/Acesso-Padrão-green?style=flat-square)

Armazena os dados fundamentais e as ações padrão que qualquer usuário do sistema possui.

### Atributos Principais
| Atributo | Tipo de Dado | Descrição |
| :--- | :--- | :--- |
| `id_usuario` | `Integer` / `UUID` | Identificador único no banco de dados |
| `nome` | `String` | Nome completo do usuário |
| `cpf` | `String` | Documento de identificação |
| `email` | `String` | Endereço de e-mail cadastrado |
| `telefone` | `String` | Número de contato principal |

### Comportamentos (Métodos)
* `fazerLogin()` — Realiza autenticação no sistema.
* `consultarAcervo()` — Pesquisa títulos e exemplares disponíveis.
* `visualizarHistoricoEmprestimos()` — Exibe o histórico de empréstimos do usuário.

---

## 2. `Bibliotecario` <sub style="color: #6a737d;">(Subclasse de Cliente)</sub>

![Tipo: Subclasse](https://img.shields.io/badge/Tipo-Subclasse-purple?style=flat-square)
![Acesso: Administrativo](https://img.shields.io/badge/Acesso-Administrativo-orange?style=flat-square)

Herda **todas** as propriedades da classe `Cliente` e estende suas funcionalidades com métodos administrativos do catálogo.

### Atributos Adicionais
| Atributo | Tipo de Dado | Descrição |
| :--- | :--- | :--- |
| `registro_funcional` | `String` | Número de matrícula do funcionário |
| `turno_trabalho` | `String` | Turno de atuação (Ex: Manhã, Tarde, Noite) |

### Comportamentos
* `cadastrarLivro()` — Adiciona novos títulos e exemplares ao acervo.
* `editarOuRemoverLivro()` — Atualiza dados ou remove livros do catálogo.
* `gerenciarPermissoesEPendencias()` — Controla bloqueios, multas e permissões de clientes.

---

> **Por que utilizar Herança neste cenário?**

* **Reaproveitamento de Código:** Não é necessário redefinir campos básicos para a entidade do bibliotecário.
* **Evolução Contínua:** Qualquer alteração ou nova funcionalidade adicionada em `Cliente`é automaticamente herdada por `Bibliotecario`.
* **Organização & Segurança:** Separa de forma clara as ações que qualquer usuário pode realizar das operações críticas reservadas à administração.