CREATE DATABASE IF NOT EXISTS SITE;
USE SITE;

-- Tabela Produtos
CREATE TABLE Produtos (
    id_produto INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    descricao TEXT NOT NULL,
    preco DECIMAL(10,2) NOT NULL,
    url_imagem VARCHAR(255) NOT NULL
);

-- Tabela Servicos
CREATE TABLE Servicos (
    id_servico INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    descricao TEXT NOT NULL,
    icone VARCHAR(50) -- pode guardar emoji ou classe de ícone
);

-- Tabela Contato
CREATE TABLE Contatos (
    id_contato INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL,
    mensagem TEXT NOT NULL,
    data_envio DATETIME DEFAULT CURRENT_TIMESTAMP
);
-- Produtos
INSERT INTO Produtos (nome, descricao, preco, url_imagem) VALUES
('Laptop ProTech X200', 'Laptop ultrafino com processador de última geração e bateria de longa duração.', 4500.00, 'https://images.unsplash.com/photo-1517336714731-489689fd1ca8?auto=format&fit=crop&w=400&q=80'),
('Smartphone Ultra 5G', 'Smartphone com câmera tripla, tela AMOLED e conectividade 5G.', 2200.00, 'https://images.unsplash.com/photo-1508898578281-774ac4893d20?auto=format&fit=crop&w=400&q=80'),
('Tablet Flex 10\"', 'Tablet versátil para trabalho e entretenimento com tela grande e alta resolução.', 1800.00, 'https://images.unsplash.com/photo-1519389950473-47ba0277781c?auto=format&fit=crop&w=400&q=80'),
('Monitor UltraWide 34\"', 'Monitor panorâmico com cores vibrantes e alta taxa de atualização para produtividade e jogos.', 2900.00, 'https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=400&q=80');

-- Serviços
INSERT INTO Servicos (nome, descricao, icone) VALUES
('Desenvolvimento Frontend', 'Interfaces modernas e responsivas usando HTML5, CSS3 e JavaScript com foco na experiência do usuário.', '💻'),
('Backend & APIs', 'Sistemas robustos e escaláveis com integração de bancos de dados e APIs RESTful seguras.', '⚙️'),
('Design Responsivo', 'Sites que se adaptam perfeitamente a qualquer dispositivo, desde smartphones até desktops.', '📱');
