# Funcionamento do Sistema & Arquitetura de Dados

---

## 1. Fluxo de Carregamento do Catálogo

![Fluxo: Backend to Frontend](https://img.shields.io/badge/Fluxo-Backend_to_Frontend-blue?style=flat-square)
![Tecnologia: Python & HTML](https://img.shields.io/badge/Tecnologia-Python_--_HTML-green?style=flat-square)

1. **Instanciação:** Ao carregar o catálogo, o sistema busca os registros no banco de dados e instancia automaticamente objetos da classe `Ebook` com todas as suas propriedades (título, autor, sinopse, capa, etc.).
2. **Renderização de Páginas:** Durante o carregamento, o Python pré-processa e gera a página HTML contendo as informações detalhadas de cada livro (dados exibidos no pop-up de detalhes).

---

## 2. Responsabilidades das Classes

| Classe | Papel no Sistema | Descrição das Responsabilidades |
| :--- | :--- | :--- |
| **`Cliente` / `Bibliotecario`** | Controle de Acesso | Armazenam as informações de perfil e permissões que definem os privilégios e recursos acessíveis por cada tipo de login. |
| **`Ebook`** | Modelo de Dados | Organiza e estrutura as informações individuais de cada livro presente no catálogo do sistema. |

---

> **Integração:** A combinação entre o controle de acesso (`Cliente`/`Bibliotecario`) e o modelo de conteúdo (`Ebook`) garante a correta exibição dos recursos administrativos ou de consulta na interface pré-carregada pelo Python.