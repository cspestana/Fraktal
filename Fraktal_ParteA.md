# Fraktal — Desafio de Product Design
## Parte A: Discovery & Arquitetura

---

## 1. Síntese do Problema

### Contexto
Juliana, Analista Administrativa, gerencia mensalmente o pagamento de ~20 professores de forma manual — usando planilhas com múltiplas abas e copiando dados do sistema de agenda. É ela a única responsável por esse processo e qualquer erro chega ao financeiro sem possibilidade de rastreamento.

### Dores centrais

| # | Dor | Impacto |
|---|-----|---------|
| 1 | **Substituições manuais** — quando um professor cobre a aula de outro, o redirecionamento de valor é feito "na mão" e erros passam despercebidos | Pagamento vai para o professor errado |
| 2 | **Heterogeneidade de modalidades** — cada professor combina aulas fixas, substituições, extras e particulares, cada uma com valor diferente | Cálculo manual complexo e propenso a erros |
| 3 | **Faltas sem cobertura não bloqueiam pagamento** — a identificação é feita visualmente na planilha | Professor pode ser pago indevidamente |
| 4 | **Retrabalho por correções tardias** — faltas descobertas após o envio do relatório obrigam a refazer todo o processo | Alto custo operacional e estresse |
| 5 | **Bônus ad-hoc sem estrutura** — comissões e bônus são inseridos manualmente sem rastreabilidade | Sem histórico; risco de esquecer ou duplicar |
| 6 | **Descontos invisíveis no momento do cálculo** — descontos pré-cadastrados (vale adiantado, material) não aparecem integrados | Risco de não aplicar o desconto |
| 7 | **Relatório sem breakdown** — o financeiro recebe os valores finais sem explicação por linha | Reclamações, falta de transparência e confiança |

### O que o produto precisa resolver
1. **Centralizar o cálculo** de pagamento integrando automaticamente dados de aulas, faltas e substituições do sistema de agenda.
2. **Redirecionar o valor de substituições** de forma automática, com confirmação visual.
3. **Bloquear o pagamento de faltas não cobertas**, com alerta claro para revisão.
4. **Permitir correções controladas** com registro de quem alterou o quê e quando.
5. **Estruturar o lançamento de bônus** com descrição obrigatória e histórico.
6. **Exibir descontos pré-cadastrados** de forma integrada no cálculo.
7. **Gerar um relatório detalhado e transparente** para o financeiro, com breakdown por modalidade.

---

## 2. Arquitetura de Funcionalidades

### Telas e Fluxo

```
Fechamento Mensal
      ↓
Detalhe do Professor  ←→  Revisão de Substituições
      ↓
Bônus e Descontos
      ↓
Pré-visualização do Relatório
      ↓
Envio ao Financeiro
```

---

### Tela 1 — Fechamento Mensal

**Descrição**
Visão consolidada de todos os professores do período de referência. É o ponto de entrada da rotina mensal de Juliana. Permite acompanhar o status de cada professor e acionar o envio ao financeiro quando todos estiverem prontos.

**Funcionalidade por elemento**
- **Seletor de período:** mês/ano de referência (padrão: mês corrente).
- **Lista de professores:** nome, modalidades ativas, valor total calculado, status e alerta de pendência.
- **Status por professor:** `Pendente` / `Em revisão` / `Pronto para envio`.
- **Alerta visual:** ícone de atenção para professores com faltas não cobertas ou substituições pendentes.
- **Filtros:** por status e por modalidade de aula.
- **Botão "Acessar detalhe":** abre a Tela 2 para o professor selecionado.
- **Botão "Enviar ao financeiro":** aciona a Tela 5; disponível somente quando todos os professores estão como "Pronto para envio".

**Regras de negócio**
- O valor calculado por professor = Σ aulas ministradas (por modalidade e valor unitário) + bônus − descontos.
- Substituições entram no cálculo do professor **substituto**, não do titular ausente.
- O botão "Enviar ao financeiro" fica **desabilitado** enquanto qualquer professor tiver status diferente de "Pronto para envio".
- Professor com falta não coberta mantém status "Pendente" e exibe alerta até que a situação seja revisada e confirmada.
- Ao editar qualquer dado no Detalhe, o status do professor volta para "Em revisão" automaticamente.

**Critérios de aceite**
- [ ] Lista todos os professores ativos do período selecionado.
- [ ] Exibe status e valor total calculado por professor.
- [ ] Exibe alerta visual para professores com pendências.
- [ ] Filtros por status e modalidade funcionam corretamente.
- [ ] Botão "Enviar ao financeiro" só é habilitado quando todos os professores estão "Prontos".
- [ ] Alteração de período recarrega os dados corretamente.

---

### Tela 2 — Detalhe do Professor

**Descrição**
Breakdown completo do cálculo de remuneração de um professor no período. É onde Juliana confere cada linha, valida substituições, revisa faltas e confirma o valor final.

**Funcionalidade por elemento**
- **Cabeçalho:** nome do professor, período, status atual e botão "Marcar como Pronto".
- **Seção Aulas Ministradas:** tabela com data, turma/modalidade, tipo (fixo / substituição / extra / particular), valor unitário e status (realizada / falta coberta / falta não coberta).
- **Seção Substituições realizadas:** aulas em que este professor cobriu outro — referência à aula original e ao professor titular.
- **Seção Faltas:** lista de faltas do professor, separadas em cobertas (com substituto) e não cobertas. Faltas não cobertas exibem alerta e não entram no valor.
- **Seção Bônus e Descontos:** lista de bônus lançados e descontos pré-cadastrados. Botão "Gerenciar" abre a Tela 4.
- **Rodapé:** subtotais por seção + total calculado + botão "Marcar como Pronto para envio".
- **Histórico de alterações:** link para log de auditoria (usuário, campo, valor anterior, novo valor, data/hora).
- **Ação:** botão "Revisar substituições" abre a Tela 3.

**Regras de negócio**
- Aulas cobertas por substituto aparecem como **"Falta coberta"** e são excluídas do valor do titular.
- Aulas do professor sem cobertura aparecem como **"Falta não coberta"** — também excluídas do valor, com alerta em destaque.
- Aulas particulares têm valor unitário diferenciado, conforme configuração no cadastro do professor.
- O total é recalculado automaticamente ao editar bônus ou descontos.
- O status muda para "Em revisão" ao realizar qualquer alteração; retorna a "Pronto" somente após nova confirmação manual.
- Não é possível marcar como "Pronto" enquanto houver substituições pendentes de confirmação.

**Critérios de aceite**
- [ ] Exibe todas as aulas do período, organizadas por modalidade.
- [ ] Distingue visualmente: aula realizada, falta coberta, falta não coberta, substituição realizada.
- [ ] Exibe seção de bônus e descontos com totais.
- [ ] Calcula e exibe o total atualizado em tempo real.
- [ ] Alerta visível e bloqueio do "Pronto" enquanto houver falta não coberta sem revisão.
- [ ] Registra log de alterações com usuário, campo, data e hora.
- [ ] Botão "Marcar como Pronto" só é habilitado após revisão de todas as pendências.

---

### Tela 3 — Revisão de Substituições

**Descrição**
Lista todas as substituições do período relacionadas ao professor em contexto — tanto como titular ausente quanto como substituto. Permite confirmar ou corrigir o registro antes do fechamento.

**Funcionalidade por elemento**
- **Filtro:** "Como titular" / "Como substituto" / Todas.
- **Lista de substituições:** data, turma/aula, professor titular, professor substituto, valor que será redirecionado, status (Pendente / Confirmada).
- **Ação por linha:** confirmar substituição ou editar (alterar o substituto atribuído).
- **Impacto financeiro:** exibe o delta de valor para os dois professores envolvidos ao confirmar.
- **Botão "Confirmar todas":** confirma todas as substituições pendentes de uma vez.

**Regras de negócio**
- Uma substituição **confirmada** redireciona 100% do valor da aula ao professor substituto.
- Uma substituição com status "Pendente" bloqueia o fechamento (status "Pronto") do professor titular.
- Não é possível atribuir uma substituição ao mesmo professor titular.
- Se uma falta não tem substituto registrado, ela permanece como "Falta não coberta" no Detalhe.
- A confirmação gera registro no log de auditoria.

**Critérios de aceite**
- [ ] Lista substituições do período com status (Pendente / Confirmada).
- [ ] Permite confirmar individualmente ou em lote.
- [ ] Permite editar o professor substituto de uma substituição pendente.
- [ ] Exibe impacto no valor dos dois professores ao confirmar.
- [ ] Bloqueia substituição com titular = substituto.
- [ ] Confirmação reflete imediatamente no Detalhe do Professor.

---

### Tela 4 — Bônus e Descontos

**Descrição**
Gerenciamento de bônus lançados manualmente e visualização de descontos pré-cadastrados para o professor no período. Acessada a partir do Detalhe do Professor.

**Funcionalidade por elemento**
- **Seção Bônus:** lista de bônus lançados (descrição, valor, data de lançamento, quem lançou). Botão "Adicionar bônus" abre modal com campos: descrição (obrigatório) e valor (obrigatório).
- **Botão "Remover" bônus:** exige preenchimento de justificativa antes de confirmar.
- **Seção Descontos pré-cadastrados:** lista somente leitura com tipo de desconto, valor e origem (cadastrado em qual data). Link "Ver cadastro" para o módulo de cadastro do professor.
- **Rodapé:** total de bônus, total de descontos, saldo líquido da seção.

**Regras de negócio**
- Bônus exigem descrição obrigatória (mínimo 10 caracteres) e valor positivo maior que zero.
- Bônus podem ser removidos somente com justificativa registrada.
- Descontos pré-cadastrados são **somente leitura** nesta tela; não podem ser removidos aqui.
- Alterações em bônus são refletidas em tempo real no total do Detalhe do Professor.
- Todos os lançamentos e remoções de bônus são registrados no log de auditoria.

**Critérios de aceite**
- [ ] Exibe bônus lançados e descontos pré-cadastrados em seções separadas.
- [ ] Permite adicionar bônus com descrição e valor; impede submissão sem descrição.
- [ ] Permite remover bônus somente com justificativa.
- [ ] Descontos pré-cadastrados são exibidos como somente leitura.
- [ ] Alterações refletem imediatamente no total do Detalhe do Professor.
- [ ] Lançamentos e remoções são registrados no histórico.

---

### Tela 5 — Relatório de Pagamento (Pré-visualização e Envio)

**Descrição**
Consolidado final de todos os professores prontos para envio, com breakdown completo. É a tela de revisão antes do envio oficial ao financeiro. Após o envio, o período fica bloqueado para edições.

**Funcionalidade por elemento**
- **Resumo do período:** mês/ano de referência, total de professores, valor total consolidado.
- **Lista de professores:** cada linha expansível exibe o breakdown: aulas por modalidade, substituições, faltas, bônus, descontos e total individual.
- **Indicador de completude:** "X de Y professores prontos" — botão de envio desabilitado se X < Y.
- **Botão "Confirmar e enviar ao financeiro":** abre modal de confirmação com resumo. Após confirmar, status do período muda para "Enviado".
- **Histórico de relatórios:** acesso a relatórios de meses anteriores (somente leitura).

**Regras de negócio**
- O relatório só pode ser gerado e enviado quando **todos** os professores estão com status "Pronto para envio".
- Após o envio, o período fica **bloqueado** — nenhum dado é editável.
- O relatório exibe o breakdown completo (por modalidade, substituições, bônus e descontos) para que o financeiro entenda cada valor.
- Data, hora e usuário do envio ficam registrados no histórico.
- Relatórios de períodos anteriores são acessíveis mas não editáveis.

**Critérios de aceite**
- [ ] Exibe consolidado de todos os professores com breakdown expansível.
- [ ] Bloqueia envio se qualquer professor não estiver "Pronto".
- [ ] Modal de confirmação exibe resumo antes do envio definitivo.
- [ ] Após confirmação, período é bloqueado para edição.
- [ ] Registra data, hora e usuário do envio.
- [ ] Histórico de relatórios anteriores acessível e somente leitura.

---

## Notificações

| Evento | Destinatário | Canal |
|--------|-------------|-------|
| Professor com falta não coberta detectada | Juliana | Alerta visual na tela (MVP) |
| Relatório enviado ao financeiro | Juliana | Confirmação in-app |
| Relatório enviado ao financeiro | Time Financeiro | Notificação (pós-MVP) |
| Correção pós-envio iniciada | Time Financeiro | Notificação (pós-MVP) |

---

## Impactos em Outros Módulos

| Módulo | Relação |
|--------|---------|
| **Agenda / Aulas** | Fonte dos dados de aulas ministradas, faltas e substituições |
| **Cadastro de Professores** | Fonte de modalidades, valores unitários e descontos pré-cadastrados |
| **Financeiro** | Receptor do relatório de pagamento |
| **Auditoria / Log** | Registra todas as alterações realizadas no fechamento |

---

## 3. Priorização

### MVP — Essencial na primeira versão

| Funcionalidade | Justificativa |
|----------------|---------------|
| Fechamento Mensal (visão consolidada) | Ponto de entrada de toda a rotina; sem ele, nada funciona |
| Detalhe do Professor com breakdown | Elimina a principal dor do financeiro: valores sem explicação |
| Revisão de Substituições | Dor mais crítica e recorrente de Juliana; erros aqui geram pagamento errado |
| Bloqueio e alerta de faltas não cobertas | Evita pagamento indevido diretamente |
| Lançamento de Bônus (manual com descrição) | Necessidade operacional real e frequente; estrutura o que hoje é invisível |
| Visualização de Descontos pré-cadastrados | Dados já existem no sistema; só precisam aparecer integrados |
| Relatório com breakdown para o financeiro | Elimina a dor do financeiro e encerra o ciclo completo |

### Pós-MVP — Segunda versão

| Funcionalidade | Justificativa do adiamento |
|----------------|---------------------------|
| Correção pós-envio com audit trail completo | O MVP já reduz a necessidade ao bloquear envios com pendências; pode ser validado com Juliana antes de priorizar |
| Notificações automáticas (e-mail / push) | Alertas visuais no MVP cobrem o caso de uso; notificações adicionam valor, mas não são bloqueantes |
| Regras de bônus configuráveis (ex: X alunos = Y%) | Demanda atual é baixa o suficiente para inserção manual; automatizar é otimização, não correção |
| Integração automática com sistema de agenda | Depende de maturidade técnica da integração; no MVP, importação ou preenchimento manual é viável |
| Histórico de alterações com diff por campo | Aumenta rastreabilidade, mas log básico já cobre auditoria mínima no MVP |

### Lógica da priorização
O MVP foi desenhado para **eliminar os erros mais custosos** (substituições erradas, faltas pagas, relatório sem explicação) e **encerrar o ciclo completo** de um mês de fechamento — mesmo que com alguns passos ainda manuais. As features pós-MVP reduzem fricção e aumentam automação, mas não são bloqueantes para a operação funcionar de forma confiável.
