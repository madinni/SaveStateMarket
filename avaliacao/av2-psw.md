# AV2 de PSW — SaveState Market

Repositório madinni/SaveStateMarket, branch `main`, commit `a9eedf0c`.

A nota do produto é a do grupo. Quem não tem commit em código da aplicação de 07/10 até 08/12 às 18:30 recebe 60% dessa nota.

| Aluno | Nota |
| --- | ---: |
| Matheus Dinis Francellino | 91 |
| Luciano Cunha Damaso Mello | 91 |
| Bernardo Dias Borio | 91 |

## Nota do produto: 91/100

| Bloco | Pontos | Máximo |
|---|---|---|
| API e persistência | 24 | 25 |
| Validação | 15 | 15 |
| Autenticação JWT | 22 | 30 |
| Controle de acesso | 30 | 30 |

## Pontos e arquivos

| Item | Arquivo | O que foi visto | Pontos |
|---|---|---|---|
| API Express no lugar do json-server | `server/{auth,resources,admin,catalog}.js` | Rotas de todos os recursos da aplicação | 8/8 |
| ↳ clique duplo | `src/pages/SupportTicket.jsx` | Dois cliques (80 e 150 ms) no envio criaram dois tickets em todas as tentativas. Anúncio e compra não duplicaram | −1 |
| Persistência | `server/store.js` | PostgreSQL. Dados mantidos após reiniciar API e banco | 12/12 |
| Front consome a API | `src/services/api.js` | Chamadas à API Express | 5/5 |
| Zod no front | `src/schemas/index.js` | Usado nos formulários | 5/5 |
| Zod no back | `server/schemas.js` | Aplicado nas rotas, com as regras do front | 7/7 |
| Erro de validação na resposta | `server/http.js` | 400 com mensagem e campo | 3/3 |
| Login, cadastro e rota | `server/auth.js`, `src/pages/{Entrar,Cadastrar}.jsx` | Funcionam | 8/8 |
| Hash de senha | `server/auth.js` | bcrypt | 6/6 |
| Token devolvido, reenviado e apagado no logout | `src/services/{api,tokenStorage}.js`, `src/context/AuthContext.jsx` | Funciona | 8/8 |
| Renovação | `server/auth.js` | Não há rota de renovação (404). O token vence em 1 hora e a sessão cai no meio do uso | 0/8 |
| Dono vem do token e listas filtradas | `server/resources.js` | Dono definido pelo token; valores forjados no corpo são ignorados | 10/10 |
| Sem token → 401 | `server/auth.js` | 401 nas rotas privadas, também com o caminho em maiúsculas | 5/5 |
| Recurso alheio → 403/404 | `server/resources.js` | 403 em anúncio, oferta, mensagem, alerta, ticket, pedido e perfil | 10/10 |
| Perfis com tela própria | `src/App.jsx` | Administrador com painel próprio; usuário comum recebe 403 nas rotas dele | 5/5 |

## O que foi executado

PostgreSQL 16 e Node 20 em containers Docker descartáveis. O servidor cria as tabelas e importa os dados iniciais ao subir (`store.js`, `migrate.js`). Segredo JWT e administrador definidos no `.env`. Três contas de teste pela API, uma pela tela e o administrador.

| Execução | Resultado |
|---|---|
| Cadastro enviando `role: "admin"` | Conta comum; hash não exposto na resposta |
| E-mail repetido / dados inválidos / senha errada | 409 / 400 / 401 |
| Login e renovação do token | 200 com token de 60 minutos / 404 |
| Rotas privadas sem token | 401 |
| Usuário comum nas rotas de admin | 403 |
| Segundo usuário edita e exclui anúncio do primeiro | 403 |
| Terceiro usuário lê, altera, exclui oferta e envia mensagem | 403; lista de mensagens vazia |
| Autor tenta aceitar a própria proposta | 403 |
| Alerta, ticket, pedido e perfil de outro usuário | 403 |
| Pedido enviando total e status forjados | Total calculado no servidor; status `pending` |
| Reinício da API e do banco | Anúncio e pedido aprovado mantidos |
| Tela: cadastro, login, anunciar, comprar, sair, confirmar pagamento como admin | Funciona |
| Tela: clique duplo no suporte | Dois tickets |

O serviço de municípios do IBGE respondeu 403 a partir do ambiente de teste. Para concluir o cadastro pela tela, apenas essa resposta foi simulada no navegador.

## Observações

- O cadastro depende da lista de municípios do IBGE e não oferece preenchimento manual quando ela falha. No ambiente de teste, o serviço respondeu 403.
- A troca de senha devolve um token novo, mas não há renovação durante o uso normal.
- Os limites de tentativas ficam em memória.
