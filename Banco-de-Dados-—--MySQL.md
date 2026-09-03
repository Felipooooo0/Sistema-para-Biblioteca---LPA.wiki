# O nosso código do banco de dados atualmente com comentário:

```MySQL
CREATE DATABASE IF NOT EXISTS biblioteca_digital; 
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
    Pagina_Lidas INT DEFAULT 0, 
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
--     INSERINDO OS VALORES NA TABELA** 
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
('A Revolução dos Bichos', 2, 1, 1945, 152, 'Uma sátira sobre a Revolução Russa narrada por animais de uma fazenda.',  '/capas/revolucao_bichos.jpg'); 

  

-- Tabela Avaliacao 
INSERT INTO Avaliacao (Nota, User_ID, EBook_ID) VALUES  
(5, 1, 1), 
(4, 2, 2); 

  

-- Tabela Progresso_Livro 
INSERT INTO Progresso_Livro (Prcnt_Leitura, Atualizacao, Pagina_Lidas, User_ID, EBook_ID) VALUES  
(75, '2024-05-10', 100, 1, 1), 
(30, '2024-05-12', 50, 2, 2); 

  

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
--     FUNÇÕES 
-- ======================================================= 

 

DELIMITER // 

  

-- 1. Função: Porcentagem do Progresso de Leitura 
DROP FUNCTION IF EXISTS Progresso_Leitura_Porcent // 
CREATE FUNCTION Progresso_Leitura_Porcent(idAluno INT, idLivro INT) 
RETURNS INT 
READS SQL DATA 
BEGIN 
    DECLARE qtd_pagina_total INT DEFAULT 0; 
    DECLARE prcnt_atual INT DEFAULT 0; 
    DECLARE paginas_lidas INT DEFAULT 0; 
     
    SELECT Paginas INTO qtd_pagina_total  
    FROM EBook  
    WHERE EBook_ID = idLivro; 
     
    SELECT Prcnt_Leitura INTO prcnt_atual  
    FROM Progresso_Livro  
    WHERE EBook_ID = idLivro AND User_ID = idAluno; 
     
    IF qtd_pagina_total > 0 AND prcnt_atual IS NOT NULL THEN 
        RETURN prcnt_atual; 
    ELSE 
        RETURN 0; 
    END IF; 
END // 

  

-- 2. Função: Média de Avaliação do Livro 
DROP FUNCTION IF EXISTS Media_Avaliacao // 
CREATE FUNCTION Media_Avaliacao(idLivro INT) 
RETURNS DECIMAL(3,2) 
READS SQL DATA 
BEGIN    
    DECLARE v_media DECIMAL(3,2) DEFAULT 0.00; 
     
    SELECT IFNULL(AVG(Nota), 0) INTO v_media  
    FROM Avaliacao  
    WHERE EBook_ID = idLivro; 
     
    RETURN v_media; 
END // 

  

-- 3. Função: Tempo Estimado de Leitura (em dias) 
DROP FUNCTION IF EXISTS estim_tempo_leitura // 
CREATE FUNCTION estim_tempo_leitura(idLivro INT) 
RETURNS INT 
READS SQL DATA 
BEGIN 
    DECLARE qtd_pagina_total INT DEFAULT 0; 
    DECLARE dias_lendo INT DEFAULT 0; 
     
    SELECT Paginas INTO qtd_pagina_total  
    FROM EBook  
    WHERE EBook_ID = idLivro; 
     
    -- Estimativa: considerando leitura média de 40 páginas por hora (20 págs em 30 min/dia) 
    SET dias_lendo = CEIL(qtd_pagina_total / 20); 
     
    RETURN dias_lendo; 
END // 

  

-- 4. Função: Estado de Leitura 
DROP FUNCTION IF EXISTS estado_leitura // 
CREATE FUNCTION estado_leitura(idAluno INT, idLivro INT) 
RETURNS VARCHAR(25) 
READS SQL DATA 
BEGIN 
    DECLARE registro_existe INT DEFAULT 0; 
    DECLARE porcentagem INT DEFAULT 0; 
    DECLARE status_resultado VARCHAR(25); 

  

    SELECT COUNT(*) INTO registro_existe  
    FROM Progresso_Livro  
    WHERE User_ID = idAluno AND EBook_ID = idLivro; 

  

    IF registro_existe = 0 THEN 
        SET status_resultado = 'Não iniciou'; 
    ELSE 
        SET porcentagem = Progresso_Leitura_Porcent(idAluno, idLivro); 
         
        IF porcentagem >= 100 THEN 
            SET status_resultado = 'Leu'; 
        ELSE 
            SET status_resultado = 'Lendo'; 
        END IF; 
    END IF; 

  

    RETURN status_resultado; 
END // 

-- Ver o total de livros lidos pelo usuário 

DROP FUNCTION IF EXISTS total_livros_lidos_usuario // 
CREATE FUNCTION total_livros_lidos_usuario(idAluno INT) 
RETURNS INT 
READS SQL DATA 
BEGIN 
    DECLARE total_lidos INT DEFAULT 0; 
     
    -- Conta quantos livros o usuário concluiu (com 100% de leitura) 
    SELECT COUNT(*) INTO total_lidos 
    FROM Progresso_Livro 
    WHERE User_ID = idAluno AND Prcnt_Leitura >= 100; 
     
    RETURN total_lidos; 
END // 

  

  

DELIMITER ; 

  

  

-- DEMONSTRAÇÕES 

  

-- Teste da Função 1: Retorna a porcentagem lida do livro 1 pelo usuário 1 
SELECT Progresso_Leitura_Porcent(1, 1) AS Porcentagem_Lida; 

  

-- Teste da Função 2: Retorna a média de notas do livro 1 
SELECT Media_Avaliacao(1) AS Media_Nota_Livro; 

  

-- Teste da Função 3: Retorna a estimativa de dias para ler o livro 2 
SELECT estim_tempo_leitura(2) AS Dias_Estimados; 

  

-- Teste da Função 4: Retorna se o usuário 1 já leu, está lendo ou não iniciou o livro 1 
SELECT estado_leitura(1, 1) AS Status_Leitura; 

  

-- Exemplo combinado em um relatório de livros: 
SELECT  
    EBook_ID, 
    Titulo, 
    Media_Avaliacao(EBook_ID) AS Nota_Media, 
    estim_tempo_leitura(EBook_ID) AS Dias_Para_Ler 
FROM EBook; 

  

-- Teste individual: Retorna o total de livros lidos pelo usuário com ID 1 
SELECT total_livros_lidos_usuario(1) AS Total_Livros_Concluidos; 

  

-- Exemplo aplicado em um relatório geral de usuários: 
SELECT  
    User_ID, 
    Nome, 
    Email, 
    total_livros_lidos_usuario(User_ID) AS Qtd_Livros_Lidos 
FROM Usuario; 
```