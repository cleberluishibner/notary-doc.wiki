### APIs - Listagem por Controller

---

#### AuditController

- Buscar Auditorias  
  GET /api/v1/audit

---

#### CashRegisterController

- Abrir Caixa  
  POST /api/v1/cash-register/open

- Buscar Caixa Aberto  
  GET /api/v1/cash-register/open

- Adicionar Movimento ao Caixa  
  POST /api/v1/cash-register/movement

- Fechar Caixa  
  POST /api/v1/cash-register/close

- Buscar Meus Caixas (com filtros)  
  POST /api/v1/cash-register/my/search

- Buscar Últimas Movimentações do Usuário  
  GET /api/v1/cash-register/last-changes-for-user

- Buscar Caixas (com filtros)  
  POST /api/v1/cash-register/search

---

#### CustomerController

- Criar Cliente  
  POST /api/v1/customer

- Atualizar Cliente  
  PUT /api/v1/customer/{id}

- Buscar Cliente por ID  
  GET /api/v1/customer/{id}

- Buscar Cliente por Código  
  GET /api/v1/customer/code/{code}

- Buscar Clientes (com filtros)  
  POST /api/v1/customer/search

---

#### InstallmentController

- Buscar Parcela por ID  
  GET /api/v1/installments/{id}

- Buscar Parcelas (com filtros)  
  POST /api/v1/installments/search

- Buscar Parcelas por Recebível  
  GET /api/v1/installments/receivable/{id}?receivableId={receivableId}

- Pagar Parcela  
  POST /api/v1/installments/{id}/pay

- Estornar Parcela  
  POST /api/v1/installments/{id}/refund

---

#### ReceivableController

- Criar Recebível  
  POST /api/v1/receivables

- Cancelar Recebível  
  PUT /api/v1/receivables/{id}/cancel

- Buscar Recebível por ID  
  GET /api/v1/receivables/{id}

- Buscar Recebíveis (com filtros)  
  POST /api/v1/receivables/search

---

#### UserController

- Obter Usuário Logado  
  GET /api/v1/user/me

- Atualizar Senha do Usuário Logado  
  PUT /api/v1/user/password

- Criar Usuário  
  POST /api/v1/user

- Atualizar Usuário  
  PUT /api/v1/user/{id}

- Listar Usuários (com filtros)  
  GET /api/v1/user

---

#### UserRoleController

- Atualizar Papéis do Usuário  
  PUT /api/v1/users/roles

- Buscar Papéis de um Usuário  
  GET /api/v1/users/roles/{userId}

- Listar Papéis Disponíveis  
  GET /api/v1/users/roles/available