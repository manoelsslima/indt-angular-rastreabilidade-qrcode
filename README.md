# Sistema de rastreabilidade com QR Code

O que se busca com o sistema é saber:
* De onde um item veio,
* Onde ele está,
* O que já aconteceu com ele, e
* Para onde deve ir.

## Fluxo geral da aplicação (Simplificado):
1. Supervisor cria o item
2. Supervisor imprime e cola o QR Code
3. Operador lê o QR
4. Sistema abre a página do item
5. Atualização salva no localStorage

## Os itens passam pelas estações:
1. solda
2. montagem
3. inspeção
4. testes
5. embalagem

## Usuários:
- Operador
    - Realiza leituras de QR
    - Atualiza status e setor
        - adiciona um observação
        - registra um defeito
        - finaliza o item
    - Não pode apagar dados
    - Não vê relatórios gerenciais
    - Dashbard
        - detalhamento do item que está sendo atualizado)
    - Autenticação
- Supervisor
    - Pode aprovar ou reprovar itens
    - Pode editar informações básicas
    - Pode reabrir itens para retrabalho
    - Visualiza relatórios simples
        - Exibir histórico do item
    - Autenticação
- Administrador
    - CRUD de usuários
    - CRUD de setores
    - CRUD de máquinas (opcional)
    - Acesso a todas as telas
    - Pode excluir itens
    - Pode gerar QR novamente
    - Autenticação

## Trello
[Link do backlog] (https://trello.com/b/G2Fupgqm/meu-quadro-do-trello)
