🎮 RPG Management System - GTA RP Database

![Status](https://img.shields.io/badge/Status-Em_Desenvolvimento-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![SQL](https://img.shields.io/badge/Database-MySQL-orange)

## 📌 Sobre o Projeto
Este projeto consiste na modelagem e implementação de um banco de dados robusto para um servidor de *GTA RP*. O objetivo é gerenciar desde a criação de personagens até o controle complexo de inventários, propriedades e hierarquia de facções.

## 🛠️ Tecnologias Utilizadas
* *Modelagem:* brModelo / Lucidchart (Diagramas ER)
* *Banco de Dados:* MySQL / MariaDB
* *Documentação:* Markdown

## 📐 Estrutura de Dados
O projeto foi desenvolvido seguindo as normas de normalização (*1FN, 2FN e 3FN*) para garantir a integridade dos dados e evitar redundâncias.

### Principais Entidades:
* *Users:* Armazena dados globais da conta do jogador.
* *Characters:* Vinculado ao usuário, contém atributos de RPG (Saúde, Fome, Sede).
* *Factions:* Sistema de cargos, permissões e baús compartilhados.
* *Vehicles:* Registro de propriedades, placas e modificações.

## 📊 Diagrama Entidade-Relacionamento (DER)
> [!TIP]
> Aqui você pode inserir a imagem do seu diagrama que fizemos anteriormente!
> ![Diagrama](link-da-sua-imagem.png)

## 🚀 Como Executar
1. Clone o repositório:
   ```bash
   git clone [https://github.com/seu-usuario/nome-do-projeto.git](https://github.com/seu-usuario/nome-do-projeto.git)

