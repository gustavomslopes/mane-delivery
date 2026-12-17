# 🛵 Mané Delivery — Sistema de Gestão de Pedidos

Aplicação desktop em **Java + JavaFX** para gerenciar um delivery: cadastro de produtos, montagem e acompanhamento de pedidos, relatórios em PDF e gráficos de vendas, tudo persistido em um banco **PostgreSQL**.

Projeto desenvolvido no curso de Ciência da Computação da FIPP/UNOESTE.

---

## ✨ Funcionalidades

### Cadastros
- Produtos (nome, preço, estoque, categoria e marca)
- Categorias, marcas e tipos de pagamento
- Pedidos com cliente, telefone, itens, forma de pagamento (PIX, dinheiro, cartão...) e status
- Busca automática de endereço pelo CEP, usando a API pública **ViaCEP**

### Movimentações
- Visualização de todos os pedidos em blocos, com o status de cada um (Pendente, Entregue, Entregue com atraso, Cancelado, Devolvido...)
- Filtro para exibir só os pedidos que não foram concluídos com sucesso
- Clique em um pedido para ver seus detalhes

### Relatórios (PDF, com iText)
- Pedido detalhado
- Pedidos por data
- Tabela de preços
- Produtos com estoque baixo

### Gráficos (JavaFX Charts)
- Produtos mais vendidos (barras)
- Evolução das vendas (linhas)

### Opções
- **Backup e restauração** do banco de dados direto pelo sistema (via `pg_dump` / `pg_restore`)
- Criação automática do banco na primeira execução

---

## 🛠️ Tecnologias

| Camada | Tecnologia |
|---|---|
| Linguagem | Java 25 |
| Interface | JavaFX 21 + FXML |
| Banco de dados | PostgreSQL (driver JDBC) |
| Relatórios | iText 8 |
| Integração | API ViaCEP (JSON com `org.json`) |
| Build | Maven |

---

## 🧱 Arquitetura

O projeto separa interface, regras e acesso a dados:

```
src/main/java/unoeste/fipp/deliveryfx/
├── cadastros/        # Telas de cadastro (controllers JavaFX)
├── movimentacoes/    # Acompanhamento de pedidos
├── relatorios/       # Telas de geração de relatórios
├── graficos/         # Gráficos de vendas
├── menus/            # Menu principal e submenus
├── util/             # Geração dos relatórios em PDF
└── db/
    ├── entidade/     # Classes de domínio (Produto, Pedido, Categoria...)
    ├── dals/         # Data Access Layer: uma DAL por entidade
    └── util/         # Conexão, Singleton do banco e interface IDAL
```

- **DAL (Data Access Layer):** cada entidade tem sua classe de acesso a dados que implementa a interface genérica `IDAL<T>` (`gravar`, `alterar`, `apagar`, `get(id)`, `get(filtro)`). O SQL fica isolado das telas.
- **Singleton de conexão:** `SingletonDB` mantém uma única conexão com o banco durante a execução.
- **Pedido e itens:** um pedido é gravado junto com sua lista de itens (relação 1:N com a tabela `item`).

### Modelo do banco

```
categoria ─┐
           ├─< produto >─┐
marca ─────┘             │
                         item (quantidade, valor)
tipo_pagamento ─┐        │
                ├─< pedido ┘
status ─────────┘
```

O script completo está em `src/main/resources/unoeste/fipp/deliveryfx/deliverydb.sql`.

---

## ▶️ Como rodar

### Pré-requisitos
- JDK 25
- PostgreSQL instalado e rodando em `localhost`
- Maven (ou o wrapper `mvnw` incluído)

### Passos

1. Clone o repositório
   ```bash
   git clone https://github.com/gustavomslopes/mane-delivery.git
   cd mane-delivery
   ```
2. Ajuste o usuário e a senha do PostgreSQL em `db/util/SingletonDB.java`.
3. Execute o projeto:
   ```bash
   ./mvnw javafx:run
   ```
4. Na primeira execução, o sistema cria o banco `deliverydb`. Depois, importe o script `deliverydb.sql` (ou restaure um backup pela tela **Opções**).

> Para usar backup/restauração pelo sistema, coloque `pg_dump.exe` e `pg_restore.exe` (da sua instalação do PostgreSQL) em uma pasta `bdutil/` na raiz do projeto.

---

## 👥 Autores

- **Gustavo Lopes** — [GitHub](https://github.com/gustavomslopes) · [LinkedIn](https://www.linkedin.com/in/gustavomslopes)
- **Filippo Tolomei** — [GitHub](https://github.com/ftolomei07)
- **Heitor Campos** — [GitHub](https://github.com/heitormartinez8-eng)

Estudantes de Ciência da Computação (FIPP/UNOESTE).
