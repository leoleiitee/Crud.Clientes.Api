# Crud.Clientes.Api

API REST para operacoes CRUD de Clientes no **Protheus (TOTVS)**, desenvolvida em **TLPP** com arquitetura em camadas (Controller / Service / Model).

---

## Sobre o projeto

Esta API expoe endpoints REST para gerenciar o cadastro de clientes (`SA1`) do Protheus, permitindo listar, criar, atualizar e excluir registros diretamente pela interface REST do servidor TOTVS.

A solucao utiliza:
- **FWAdapterBaseV2** para listagem com suporte a paginacao, filtros e ordenacao dinamica
- **CRMA980** (MsExecAuto) para inclusao, alteracao e exclusao de clientes
- **FwExecStatement** para queries parametrizadas com seguranca contra SQL Injection
- **FWSX3Util** para leitura dinamica da estrutura de campos da SA1

---

## Estrutura do projeto

```
Crud.Clientes.Api/
├── Controller/
│   └── Custom.Clientes.Controller.tlpp   # Endpoints REST (GET, POST, PUT, DELETE)
├── Services/
│   └── Custom.Clientes.Service.tlpp      # Regras de negocio e orquestracao
└── Model/
    ├── Custom.List.Clientes.Model.tlpp   # Adapter de listagem (FWAdapterBaseV2)
    └── Custom.Edit.Clientes.Model.tlpp   # Adapter de edicao (CRMA980)
```

---

## Endpoints

### `GET /v1/clients`
Lista os clientes cadastrados na filial ativa.

**Query params opcionais:**

| Parametro  | Tipo   | Descricao                              |
|------------|--------|----------------------------------------|
| `fields`   | string | Campos a retornar (ex: `A1_COD,A1_NOME`) |
| `filter`   | string | Filtros separados por virgula           |
| `order`    | string | Campo de ordenacao                      |
| `page`     | number | Numero da pagina                        |
| `pageSize` | number | Quantidade de registros por pagina      |

---

### `POST /v1/clients`
Inclui um novo cliente.

**Body (JSON):**
```json
{
  "A1_FILIAL": "01",
  "A1_NOME": "CLIENTE EXEMPLO",
  "A1_NREDUZ": "CLI EX",
  "A1_END": "RUA EXEMPLO",
  "A1_LOJA": "01"
}
```
> Se `A1_COD` nao for informado, o proximo codigo disponivel sera gerado automaticamente.

---

### `PUT /v1/clients`
Atualiza um cliente existente.

**Query params obrigatorios:** `A1_FILIAL`, `A1_COD`, `A1_LOJA`

**Body (JSON):** campos que deseja atualizar

---

### `DELETE /v1/clients`
Exclui um cliente.

**Query params obrigatorios:** `A1_FILIAL`, `A1_COD`, `A1_LOJA`

---

## Respostas

### Sucesso
```json
{
  "success": true,
  "statusCode": 200,
  "data": { ... }
}
```

### Erro
```json
{
  "success": false,
  "statusCode": 400,
  "data": "Mensagem de erro"
}
```

---

## Requisitos

- Protheus **12.1.2210** ou superior
- Servidor REST configurado no `appserver.ini`
- Modulo **CRM / Comercial** habilitado (CRMA980)

---

## Autor

**Leonardo Barboza Ribeiro Leite**
Desenvolvido em 02/02/2025

---

## Tecnologias

![TOTVS](https://img.shields.io/badge/TOTVS-Protheus-blue)
![TLPP](https://img.shields.io/badge/Language-TLPP-orange)
![REST](https://img.shields.io/badge/API-REST-green)
