# Contexto da empresa — modelo para preencher

*(Único arquivo específico da empresa. Preencha uma vez e mantenha atualizado. O que estiver vazio, a skill pergunta.)*

## Empresa e produtos
- **Empresa:** <nome> — <segmento, ex.: software B2B integrado a ERP>
- **Produtos sob responsabilidade do PO:** <produto: o que faz, quem usa>
- **Glossário completo:** skill **po-historias-de-usuario**, `referencias/glossario-modelo.md`.

## Candidatas a North Star (a validar com a liderança)
| Produto | Candidata | Por quê |
|--|--|--|
| <produto> | <ex.: pedidos aceitos no ERP sem recusa, por semana> | <o que mostra sobre o valor entregue> |

## Pessoas e papéis (por cargo)
<ex.: diretoria · coordenação de desenvolvimento · tech lead · POs · comercial>. **QA dedicado?** <sim / não — quem revisa>

## Ambientes e limites (recomendado; ajuste ao seu time)
- **Produção dos clientes é somente leitura**, salvo teste combinado com o cliente, com **PLANO DE REVERSÃO** e o aval do PO. Em produção, só telas de consulta e, no banco, só consultas (SELECT).
- **Ordem dos testes com gravação:**
  1. Na base de testes da sua empresa: <ambiente de testes>.
  2. Na homologação do cliente, quando existir, sempre acordado com o cliente e com PLANO DE REVERSÃO.
  3. Sem homologação no cliente, em produção, somente com o consentimento do cliente e com PLANO DE REVERSÃO.
- **Projetos, áreas e clientes fora da atuação do PO:** somente consulta, sem alterar.

## Board (resumo)
- **Ferramenta:** <Azure DevOps | Jira | outra>
- **Modos usados:** <Implantação, Sustentação, Produto, Projeto Pontual — ver po-historias-de-usuario>
- **Prioridade:** <como marcar urgente>
- **Origem do pedido:** <ex.: tag `Origem <Cliente>`>
- **Estados da Task:** <ex.: New → In Progress → Code Review → QA → Closed>
- **Gravar no board somente após confirmação do PO.**

## Wiki
```
<WIKI DO PRODUTO>/Clientes/
├── Em Produção/<Cliente>/
│   ├── Status Report      (índice + um relatório por data)
│   ├── Solicitações Consolidadas
│   ├── Datas e Prazos
│   └── Acessos            (se o time decidir guardar)
└── Cancelados/<Cliente>/
```

## Lições registradas
1. <lição — o que aconteceu, o que muda daqui para frente>
