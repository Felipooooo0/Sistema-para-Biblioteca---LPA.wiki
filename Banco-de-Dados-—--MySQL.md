`CREATE DATABASE IF NOT EXISTS biblioteca_digital;
USE biblioteca_digital;
CREATE TABLE Autor (
    Autor_ID INT AUTO_INCREMENT PRIMARY KEY,
    Nome VARCHAR(255) NOT NULL
);
CREATE TABLE Categoria (
    Ctego_ID INT AUTO_INCREMENT PRIMARY KEY,
    Nome VARCHAR(255) NOT NULL
);
CREATE TABLE Usuario (
    User_ID INT AUTO_INCREMENT PRIMARY KEY,
    Nome VARCHAR(255) NOT NULL,
    Email VARCHAR(255) NOT NULL UNIQUE,
    Senha VARCHAR(255) NOT NULL,
    CPF VARCHAR(14) NOT NULL UNIQUE,
    Data_nasc DATE NOT NULL
);
CREATE TABLE Bibliotecario (
    Biblio_ID INT AUTO_INCREMENT PRIMARY KEY,
    User_ID INT NOT NULL UNIQUE, -- Chave estrangeira para simular herança (1:1)
    Matricula VARCHAR(50) NOT NULL UNIQUE,
    FOREIGN KEY (User_ID) REFERENCES Usuario(User_ID) ON DELETE CASCADE
);
CREATE TABLE EBook (
    EBook_ID INT AUTO_INCREMENT PRIMARY KEY,
    Titulo VARCHAR(255) NOT NULL,
    Autor_ID INT NOT NULL,
    Ctego_ID INT NOT NULL,
    Ano INT,
    Paginas INT,
    Descricao TEXT,
    Capa VARCHAR(255), -- Caminho/URL da imagem ou arquivo
    FOREIGN KEY (Autor_ID) REFERENCES Autor(Autor_ID) ON DELETE RESTRICT,
    FOREIGN KEY (Ctego_ID) REFERENCES Categoria(Ctego_ID) ON DELETE RESTRICT
);
CREATE TABLE Avaliacao (
    Avac_ID INT AUTO_INCREMENT PRIMARY KEY,
    Nota INT NOT NULL,
    User_ID INT NOT NULL,
    EBook_ID INT NOT NULL,
    FOREIGN KEY (User_ID) REFERENCES Usuario(User_ID) ON DELETE CASCADE,
    FOREIGN KEY (EBook_ID) REFERENCES EBook(EBook_ID) ON DELETE CASCADE
);

CREATE TABLE Progresso_Livro (
    Progresso_ID INT AUTO_INCREMENT PRIMARY KEY,
    Prcnt_Leitura INT DEFAULT 0,
    Atualizacao DATE NOT NULL,
    User_ID INT NOT NULL,
    EBook_ID INT NOT NULL,
    FOREIGN KEY (User_ID) REFERENCES Usuario(User_ID) ON DELETE CASCADE,
    FOREIGN KEY (EBook_ID) REFERENCES EBook(EBook_ID) ON DELETE CASCADE
);
CREATE TABLE Catalogo (
    ID_Catag INT AUTO_INCREMENT PRIMARY KEY,
    Nome VARCHAR(255) NOT NULL,
    Descricao TEXT,
    ID_EBook INT NOT NULL,
    FOREIGN KEY (ID_EBook) REFERENCES EBook(EBook_ID) ON DELETE CASCADE
);
CREATE TABLE Usuario_Catalogo (
    User_ID INT NOT NULL,
    ID_Catag INT NOT NULL,
    PRIMARY KEY (User_ID, ID_Catag),
    FOREIGN KEY (User_ID) REFERENCES Usuario(User_ID) ON DELETE CASCADE,
    FOREIGN KEY (ID_Catag) REFERENCES Catalogo(ID_Catag) ON DELETE CASCADE
);
CREATE TABLE Bibliotecario_EBook (
    Biblio_ID INT NOT NULL,
    EBook_ID INT NOT NULL,
    PRIMARY KEY (Biblio_ID, EBook_ID),
    FOREIGN KEY (Biblio_ID) REFERENCES Bibliotecario(Biblio_ID) ON DELETE CASCADE,
    FOREIGN KEY (EBook_ID) REFERENCES EBook(EBook_ID) ON DELETE CASCADE
);







-- =======================================================================================================
-- 		INSERINDO OS VALORES NA TABELA**
-- =======================================================================================================
 
INSERT INTO Autor (Nome) VALUES 
('Machado de Assis'),
('George Orwell');
 
-- Tabela Categoria
INSERT INTO Categoria (Nome) VALUES 
('Ficção Científica'),
('Literatura Brasileira');
 
-- Tabela Usuario (Adicionando o 2º usuário, já que a 'Ana Silva' foi inserida anteriormente)
INSERT INTO Usuario (Nome, Email, Senha, CPF, Data_nasc) VALUES 
('Carlos Eduardo', 'carlos.eduardo@email.com', 'hash_senha_456', '987.654.321-11', '1988-11-23'),
('Ana Silva', 'ana.silva@email.com', 'hash_senha_123', '123.456.789-00', '1995-04-12');
 
-- Tabela Bibliotecario
INSERT INTO Bibliotecario (User_ID, Matricula) VALUES 
(1, 'BIB-2024-001'),
(2, 'BIB-2024-002');
 
-- Tabela EBook
INSERT INTO EBook (Titulo, Autor_ID, Ctego_ID, Ano, Paginas, Descricao, Capa) VALUES 
('Dom Casmurro', 1, 2, 1899, 256, 'Romance clássico sobre a dúvida da traição de Capitu.', '/capas/dom_casmurro.jpg'),
('1984', 2, 1, 1949, 328, 'Distopia sobre um regime totalitário e vigilância constante.', '/capas/1984.jpg'),
('A Revolução dos Bichos', 2, 1, 1945, 152, 'Uma sátira sobre a Revolução Russa narrada por animais de uma fazenda.',  '/capas/revolucao_bichos.jpg');
 
-- Tabela Avaliacao
INSERT INTO Avaliacao (Nota, User_ID, EBook_ID) VALUES 
(5, 1, 1),
(4, 2, 2);
 
-- Tabela Progresso_Livro
INSERT INTO Progresso_Livro (Prcnt_Leitura, Atualizacao, User_ID, EBook_ID) VALUES 
(75, '2024-05-10', 1, 1),
(30, '2024-05-12', 2, 2);
 
-- Tabela Catalogo
INSERT INTO Catalogo (Nome, Descricao, ID_EBook) VALUES 
('Clássicos Imperdíveis', 'Coleção com grandes obras da literatura.', 1),
('Ficção Dystopica', 'Obras focadas em futuros distópicos.', 2);
 
-- Tabela Usuario_Catalogo
INSERT INTO Usuario_Catalogo (User_ID, ID_Catag) VALUES 
(1, 1),
(2, 2);
 
-- Tabela Bibliotecario_EBook
INSERT INTO Bibliotecario_EBook (Biblio_ID, EBook_ID) VALUES 
(1, 1),
(2, 2);




 
 
-- =======================================================
-- 		EXERCICIOS 7-16
-- =======================================================
DELIMITER //
 
-- 8. Procedure para pesquisar registros pelo nome
CREATE PROCEDURE sp_BuscarEBookPorTitulo(
    IN p_Titulo VARCHAR(255)
)
BEGIN
    SELECT 
        e.EBook_ID, 
        e.Titulo, 
        a.Nome AS Autor, 
        c.Nome AS Categoria, 
        e.Ano
    FROM EBook e
    INNER JOIN Autor a ON e.Autor_ID = a.Autor_ID
    INNER JOIN Categoria c ON e.Ctego_ID = c.Ctego_ID
    WHERE e.Titulo LIKE CONCAT('%', p_Titulo, '%');
END //
 
-- 10. Procedure para inserir um novo registro utilizando parâmetros
CREATE PROCEDURE sp_InserirEBook(
    IN p_Titulo VARCHAR(255),
    IN p_Autor_ID INT,
    IN p_Ctego_ID INT,
    IN p_Ano INT,
    IN p_Paginas INT,
    IN p_Descricao TEXT,
    IN p_Capa VARCHAR(255)
)
BEGIN
    INSERT INTO EBook (Titulo, Autor_ID, Ctego_ID, Ano, Paginas, Descricao, Capa)
    VALUES (p_Titulo, p_Autor_ID, p_Ctego_ID, p_Ano, p_Paginas, p_Descricao, p_Capa);
END //
 
-- 12. Procedure para excluir um registro pelo ID
CREATE PROCEDURE sp_ExcluirAvaliacao(
    IN p_Avac_ID INT
)
BEGIN
    DELETE FROM Avaliacao 
    WHERE Avac_ID = p_Avac_ID;
END //
 
-- 14. Procedure para listar registros dentro de uma faixa de valores
CREATE PROCEDURE sp_ListarEBooksPorFaixaPaginas(
    IN p_MinPaginas INT,
    IN p_MaxPaginas INT
)
BEGIN
    SELECT 
        EBook_ID, 
        Titulo, 
        Paginas 
    FROM EBook
    WHERE Paginas BETWEEN p_MinPaginas AND p_MaxPaginas;
END //
 
-- 16. Procedure para ordenar os resultados por um campo escolhido (ordem crescente ou decrescente)
CREATE PROCEDURE sp_ListarEBooksOrdenadosPorAno(
    IN p_Ordem VARCHAR(4)
)
BEGIN
    IF UPPER(p_Ordem) = 'DESC' THEN
        SELECT EBook_ID, Titulo, Ano FROM EBook ORDER BY Ano DESC;
    ELSE
        SELECT EBook_ID, Titulo, Ano FROM EBook ORDER BY Ano ASC;
    END IF;
END //
 
DELIMITER ;
 
 
 
 
 
 
-- =======================================================
-- 			EXERCICIO 17-24	
-- =======================================================
 
-- 18. Execute a procedure criada no exercício 8 pesquisando três nomes distintos.
-- Exemplo: buscando "Dom", "1984" e "Revolução"
CALL sp_BuscarEBookPorTitulo('Dom');
CALL sp_BuscarEBookPorTitulo('1984');
CALL sp_BuscarEBookPorTitulo('Revolução');
 
 
-- 19. Teste a procedure de inserção (Exercício 10) adicionando três novos registros.
CALL sp_InserirEBook('O Alienista', 1, 2, 1882, 112, 'Conto clássico sobre a loucura e a razão.', '/capas/alienista.jpg');
CALL sp_InserirEBook('Admirável Mundo Novo', 2, 1, 1932, 312, 'Distopia sobre uma sociedade condicionada.', '/capas/admiravel.jpg');
CALL sp_InserirEBook('Memórias Póstumas de Brás Cubas', 1, 2, 1881, 208, 'Romance narrado por um defunto autor.', '/capas/bras_cubas.jpg');
 
 
-- 21. Exclua um registro de teste utilizando a procedure correspondente (Exercício 12).
-- Exclui a avaliação com ID 2
CALL sp_ExcluirAvaliacao(2);
 
 
-- 22. Teste uma procedure informando um valor inexistente e descreva o resultado obtido.
CALL sp_BuscarEBookPorTitulo('LivroInexistenteXYZ');
/* 
   RESULTADO OBTIDO:
   A procedure é executada com sucesso (0 erros), porém o conjunto de resultados 
   retorna vazio (0 linhas/rows afetadas), pois a cláusula WHERE com LIKE não 
   encontra correspondência no banco de dados.
*/
 
 
-- 23. Teste uma procedure utilizando parâmetros com letras maiúsculas e minúsculas e observe o comportamento.
-- Testando a busca por título com case misturado:
CALL sp_BuscarEBookPorTitulo('dOm cAsMuRrO');
/*
	COMPORTAMENTO OBSERVADO:
    1. Deu certo.
*/
 
-- Testando a procedure de ordenação (Exercício 16) com 'desc' em minúsculo:
CALL sp_ListarEBooksOrdenadosPorAno('desc');
/* 
   COMPORTAMENTO OBSERVADO:
   1. Na ordenação: A procedure usa a função UPPER(p_Ordem) em SQL, convertendo 'desc' 
      para 'DESC' e aplicando a ordenação decrescente corretamente.
*/
 
 
-- 24. Verifique se todas as procedures executam sem erros e registre os resultados.
CALL sp_BuscarEBookPorTitulo('1984');
CALL sp_InserirEBook('Fahrenheit 451', 2, 1, 1953, 256, 'Sociedade onde livros são proibidos.', '/capas/f451.jpg');
CALL sp_ExcluirAvaliacao(1);
CALL sp_ListarEBooksPorFaixaPaginas(100, 300);
CALL sp_ListarEBooksOrdenadosPorAno('ASC');
 `