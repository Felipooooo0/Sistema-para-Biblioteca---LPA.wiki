# Sobrescrita de Métodos e Polimorfismo

> A mesma ação se comporta de forma diferente dependendo da classe que a executa.

---

## Funcionamento do Override

![Conceito: Polimorfismo](https://img.shields.io/badge/Conceito-Polimorfismo-purple?style=flat-square)
![Mecanismo: Override](https://img.shields.io/badge/Mecanismo-Method_Override-orange?style=flat-square)

A classe `Bibliotecario` herda da classe base `Cliente` a função de visualização do catálogo, porém faz o **override** desse método para expandir seus privilégios no sistema.

| Classe | Método | Comportamento da Ação |
| :--- | :--- | :--- |
| **`Cliente`** | `visualizarCatalogo()` | Permite **apenas consultar** os livros e detalhes do acervo. |
| **`Bibliotecario`** | `visualizarCatalogo()` | *(Override)* Permite consultar **e também alterar, excluir e adicionar** livros diretamente pela interface do catálogo. |

---

> **Conceito Chave:** Com o polimorfismo, o sistema invoca a mesma chamada de método, mas executa ações ajustadas ao perfil de permissão do usuário logado.