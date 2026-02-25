# Agendador de Horários

Um aplicativo web para gerenciamento de agendamentos de serviços, desenvolvido com **Spring Boot** e **Java 25**.

## 📋 Descrição

O **Agendador de Horários** é uma API REST que permite gerenciar agendamentos de serviços profissionais. O sistema controla reservas de horários para diferentes serviços e profissionais, evitando conflitos de agenda e permitindo operações de CRUD completas.

## 🎯 Funcionalidades

- ✅ **Criar agendamentos** - Agendar novos serviços com validação de disponibilidade de horário
- ✅ **Listar agendamentos** - Consultar todos os agendamentos de um dia específico
- ✅ **Atualizar agendamentos** - Modificar dados de um agendamento existente
- ✅ **Deletar agendamentos** - Cancelar um agendamento pelo cliente e data/hora
- ✅ **Validação de conflitos** - Sistema impede agendamentos no mesmo horário para o mesmo serviço

## 🛠️ Tecnologias Utilizadas

- **Java 25** - Linguagem de programação
- **Spring Boot 4.0.3** - Framework web
- **Spring Data JPA** - Acesso a dados com ORM
- **H2 Database** - Banco de dados em memória (padrão)
- **Lombok** - Redução de código boilerplate
- **Maven** - Gerenciamento de dependências

## 📦 Estrutura do Projeto

```
agendador-horarios/
├── src/
│   ├── main/
│   │   ├── java/com/lucas/agendador_horarios/
│   │   │   ├── AgendadorHorariosApplication.java    # Classe principal
│   │   │   ├── controller/
│   │   │   │   └── AgendamentoController.java       # Endpoints REST
│   │   │   ├── services/
│   │   │   │   └── AgendamentoService.java          # Lógica de negócio
│   │   │   └── infrastructure/
│   │   │       ├── entity/
│   │   │       │   └── Agendamento.java             # Entidade JPA
│   │   │       └── repository/
│   │   │           └── AgendamentoRepository.java   # Data access
│   │   └── resources/
│   │       └── application.properties               # Configurações
│   └── test/
│       └── AgendadorHorariosApplicationTests.java
├── pom.xml                                          # Dependências Maven
└── README-PT-BR.md                                  # Este arquivo
```

## 🚀 Como Executar

### Pré-requisitos
- JDK 25 instalado
- Maven 3.6+ instalado

### Passos para Executar

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/seu-usuario/agendador-horarios.git
   cd agendador-horarios
   ```

2. **Compile o projeto:**
   ```bash
   mvn clean install
   ```

3. **Execute a aplicação:**
   ```bash
   mvn spring-boot:run
   ```

   Ou utilize o script `mvnw`:
   ```bash
   ./mvnw spring-boot:run
   ```

4. **A aplicação estará disponível em:**
   ```
   http://localhost:8080
   ```

5. **Acesse o H2 Console (opcional):**
   ```
   http://localhost:8080/h2-console
   ```

## 📡 Endpoints da API

### POST `/agendamentos` - Criar Agendamento
Cria um novo agendamento com validação de disponibilidade.

**Request Body:**
```json
{
  "servico": "Corte de Cabelo",
  "profissional": "João Silva",
  "dataHoraAgendamento": "2026-02-25T14:30:00",
  "cliente": "Maria Santos",
  "telefoneCliente": "11987654321"
}
```

**Response:** `202 Accepted`
```json
{
  "id": 1,
  "servico": "Corte de Cabelo",
  "profissional": "João Silva",
  "dataHoraAgendamento": "2026-02-25T14:30:00",
  "cliente": "Maria Santos",
  "telefoneCliente": "11987654321",
  "dateIncercao": "2026-02-25T10:30:00"
}
```

### GET `/agendamentos` - Listar Agendamentos do Dia
Retorna todos os agendamentos de uma data específica.

**Parâmetros Query:**
- `data` (obrigatório): Data no formato `YYYY-MM-DD`

**Exemplo:**
```bash
GET /agendamentos?data=2026-02-25
```

**Response:** `200 OK`
```json
[
  {
    "id": 1,
    "servico": "Corte de Cabelo",
    "profissional": "João Silva",
    "dataHoraAgendamento": "2026-02-25T14:30:00",
    "cliente": "Maria Santos",
    "telefoneCliente": "11987654321",
    "dateIncercao": "2026-02-25T10:30:00"
  }
]
```

### PUT `/agendamentos` - Atualizar Agendamento
Modifica um agendamento existente.

**Parâmetros Query:**
- `cliente` (obrigatório): Nome do cliente
- `dataHoraAgendamento` (obrigatório): Data e hora no formato `YYYY-MM-DDTHH:mm:ss`

**Request Body:**
```json
{
  "servico": "Corte de Cabelo Premium",
  "profissional": "João Silva",
  "dataHoraAgendamento": "2026-02-25T15:00:00",
  "cliente": "Maria Santos",
  "telefoneCliente": "11987654321"
}
```

**Response:** `202 Accepted` (com agendamento atualizado)

### DELETE `/agendamentos` - Deletar Agendamento
Cancela um agendamento.

**Parâmetros Query:**
- `cliente` (obrigatório): Nome do cliente
- `dataHoraAgendamento` (obrigatório): Data e hora no formato `YYYY-MM-DDTHH:mm:ss`

**Exemplo:**
```bash
DELETE /agendamentos?cliente=Maria%20Santos&dataHoraAgendamento=2026-02-25T14:30:00
```

**Response:** `204 No Content`

## 📊 Modelo de Dados

### Entidade Agendamento

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | Long | Identificador único (gerado automaticamente) |
| `servico` | String | Nome do serviço a ser realizado |
| `profissional` | String | Nome do profissional responsável |
| `dataHoraAgendamento` | LocalDateTime | Data e hora do agendamento |
| `cliente` | String | Nome do cliente |
| `telefoneCliente` | String | Telefone de contato do cliente |
| `dateIncercao` | LocalDateTime | Data e hora de criação do agendamento |

## ⚙️ Configurações

As configurações da aplicação estão em `src/main/resources/application.properties`:

```properties
# Configuração padrão do H2
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driverClassName=org.h2.Driver
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.h2.console.enabled=true
```

## 🔍 Validações e Regras de Negócio

1. **Conflito de Agendamento**: O sistema impede agendar o mesmo serviço no mesmo horário
2. **Busca por Dia**: Retorna apenas agendamentos dentro do período de 00:00 até 23:59:59 da data informada
3. **Atualização**: Só é permitida se o agendamento existir com o cliente e data/hora informados
4. **Exclusão**: Remove o agendamento se encontrado pelo cliente e data/hora

## 📝 Tratamento de Erros

A API retorna códigos HTTP apropriados:

- `202 Accepted` - Agendamento criado/atualizado com sucesso
- `204 No Content` - Agendamento deletado com sucesso
- `200 OK` - Busca realizada com sucesso
- `400 Bad Request` - Dados inválidos ou conflito de agendamento
- `500 Internal Server Error` - Erro no servidor

## 🤝 Contribuindo

Se deseja contribuir com melhorias, abra uma issue ou pull request no repositório.

## 📄 Licença

Este projeto é fornecido como está, sem licença específica.

## 👨‍💻 Autor

Desenvolvido por Lucas

---

**Última atualização:** 25 de fevereiro de 2026

