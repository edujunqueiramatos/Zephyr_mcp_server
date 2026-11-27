# Zephyr Scale (Data Center): guia de uso do MCP `zephyr`

Ambiente: Jira Data Center em `jiraproducao.totvs.com.br`, `JIRA_TYPE=datacenter`, API `/rest/atm/1.0`.
O fluxo alvo é: criar pasta, casos e ciclo, passar os casos para a ferramenta de automação (outro MCP) e devolver o resultado ao ciclo.

## Convenções de chave (Data Center)
- Caso de teste: `PROJ-T123`. Ciclo: `PROJ-C123` (no Cloud seria `-R`). Exemplo real: ciclo `GTFBH-C260`, caso `GTFBH-T1907`.
- As ferramentas recebem sempre a **chave** (`GTFBH-T1907`), nunca o ID numérico mostrado na interface (ex.: 374819).
- Os exemplos dos schemas (`DDCN-R371`, `PROJ-R123`) são fictícios e dão 404.

## Estado de verificação (testado contra o servidor real)
| Ferramenta | Estado |
|---|---|
| `list_executions_by_cycle` | Verificada. `only_last_executions=true` (padrão) devolve o último resultado por caso; `false` devolve o histórico. |
| `update_test_execution` | Verificada. Cria um **novo resultado** (POST `.../testcase/{caso}/testresult`). Exige `test_cycle_key` + `test_case_key`. |
| `create_test_case`, `create_test_run`, `create_folder`, `get_folders`, `search_test_cases_by_folder` | Não testadas nesta sessão. Validar em um ciclo/pasta de teste antes de automatizar em lote. |
| `search_test_runs` | Retornou HTTP 500 com `project_key` fictício. Não investigado. |
| `add_test_cases_to_run`, `get_test_cycles_for_issue`, `update_test_run` | Só Cloud. Não funcionam no DC. |

## Regras para escrita (irreversível)
- A API não apaga resultados de execução. Todo `update_test_execution` acrescenta uma linha permanente ao histórico do caso.
- Antes de qualquer escrita em ciclo existente, peça confirmação ao usuário e diga qual resultado atual será superado.
- Para testar, use um ciclo/caso descartável, não ciclos de teste sistêmico reais.
- Resultado gravado sem `executed_by_id` fica sem executor e com `automated: true`. Informe `executed_by_id` (formato `JIRAUSER12345` ou login) para preencher o executor. Ainda não confirmado se o DC aceita esse campo no POST.
- Não coloque senhas, tokens ou dados pessoais em `comment`. O comentário é HTML, fica visível a quem abrir o ciclo e já foi encontrado um segredo em texto puro em um ciclo real.

## Criação de casos e ciclos
- Pastas devem existir antes do caso/ciclo. Use `get_folders` e, se faltar, `create_folder` (`folder_type`: `TEST_CASE` ou `TEST_CYCLE`).
- `create_test_case` sempre cria com status `Draft`, mesmo que outro valor seja pedido.
- Para casos BDD, envie só passos (`Given/When/Then/And/But`) e linhas de tabela. `Feature:`, `Scenario:`, `Background:` e `Examples:` são removidos.
- Para copiar a estrutura de `custom_fields` do projeto, leia o recurso `zephyr://testcase/CHAVE-EXISTENTE`.
- Em `create_test_run`, `test_case_keys` define os casos do ciclo e `issue_key`/`issue_links` vinculam o ciclo a issues Jira.

## Contrato com o MCP de automação (preencher)
Cada caso entregue para automação deve levar, no mínimo: chave do caso, nome, tipo de script e passos (ou texto BDD), chave do ciclo e pasta.
Ao terminar, o resultado volta ao Zephyr com `update_test_execution`:
- `test_cycle_key` + `test_case_key`
- `status`: `Pass`, `Fail`, `Blocked` ou `In Progress` (nomes exatos configurados no projeto)
- `comment`: resumo curto e link para o relatório da ferramenta interna (sem segredos)
- `executed_by_id`: usuário ou conta de serviço da automação
- `bug_keys`: chaves Jira de defeitos abertos (no DC vão como `issueLinks`)

Itens a definir com o time e registrar aqui:
- [ ] Qual identificador liga o caso Zephyr ao teste automatizado (chave do caso no nome do teste, tag, campo customizado)?
- [ ] Conta de serviço (`JIRAUSER...`) usada como executor.
- [ ] Projeto, pasta e ciclo de sandbox para validar o fluxo.
- [ ] Padrão de nome dos ciclos e das pastas criados automaticamente.

## Credenciais e rede
- `ZEPHYR_API_KEY` (token pessoal do Jira DC) fica em `~/.kiro/settings/mcp.json`. Não copie para o repositório nem para logs.
- `ZEPHYR_USER_AGENT` está definido para passar pelo proxy/WAF da empresa. Sem ele as chamadas podem ser bloqueadas.
- Depois de alterar `src/`, rode `npm run build` e reconecte o servidor `zephyr` no Kiro. O servidor roda `build/index.js`.
