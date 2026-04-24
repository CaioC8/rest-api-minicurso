## Os 6 princípios do REST

### 1. Cliente - Servidor

Cliente e servidor são INDEPENDENTES.

Ex: Pizzaria

- Cliente vai fazer o pedido
- Cozinha prepara
- Eles não precisam saber como o outro funciona

No mundo dev:

- Front-end faz a requisição
- Back-end responde

---

### 2. Stateless (Sem estado)

O servidor **não guarda informações de requisições anteriores**.

Cada requisição PRECISA conter **todas as informações necessárias**.

Ex: Também pizzaria

- Cada pedido deve conter todos os detalhes
- Não se importa com o que foi pedido anteriormente

---

### 3. Cache

As respostas **PODEM** ser armazenadas para reutilização.

Ex:

- Você pergunta ao vizinho sobre o trânsito
- Ele confere, responde
- Se eu perguntar novamente depois, ele pode reutilizar a resposta

---

### 4. Interface Uniforme (Coração do REST)

- Devem seguir um contrato padronizado
- Métodos HTTP têm um significado claro
- Respostas são padronizadas (Ex: 404 (not found), 200 (ok), 500 (internal error))

- Get -> buscar
- Post -> cirar
- Put -> atualizar
- Delete -> apagar

Ex:

`/buscarPedido` seria erroado pois ficaria redundante, pois o GET já nos informa que será uma busca.

`/pedidos` é ok, pois o verbo ja está imbutido no método HTTP.

---

### 5. Sistema em camadas

O cliente **não sabe o que acontece entre ele e o servidor**.

Pode haver:
- Load balancer
- Firewall
- Cache

O que importa é que a resposta chegue.

---

### 6. Código sob demanda

O servidor PODE enviar código para o cliente executar.

Ex: HTML, css, js.

curl -X POST -H "Content-Type: application/json" "http://127.0.0.1:8000/items?item=piru"
curl -X PUT -H "Content-Type: application/json" "http://127.0.0.1:8000/items/1?new_item=piru5"
curl -X DELETE -H "Content-Type: application/json" "http://127.0.0.1:8000/items/1"
curl -X GET -H "Content-Type: application/json" "http://127.0.0.1:8000/items/1"