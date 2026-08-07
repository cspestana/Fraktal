# Fraktal — Desafio de Product Design
## Parte B: Descrições de Telas para Stitch

**Identidade visual a aplicar em todas as telas:**
- Tipografia: Manrope Bold + Regular
- Cor primária: Azul `#006699`
- Cor secundária: Ciano `#00CCCC`
- Cor neutra: Cinza `#626871`
- Background geral: `#F5F6F8`
- Superfície de cards: `#FFFFFF`
- Raio de borda padrão: 8px em cards, 6px em campos, 20px em badges

---

## Tela 1 — Fechamento Mensal

### Objetivo
Visão consolidada de todos os professores do período, permitindo à Juliana acompanhar o status de cada fechamento e acionar o envio ao financeiro quando todos estiverem prontos.

### Fluxo de navegação
- **Origem:** tela inicial do módulo de pagamento
- **Destino:** → Tela 2 (Detalhe do Professor) ao clicar em um professor
- **Destino:** → Tela 5 (Relatório) ao clicar em "Enviar ao financeiro"

### Estrutura e organização dos elementos

**Header da página**
- Logo Fraktal (esquerda)
- Título: "Fechamento Mensal" (H1, Manrope Bold, #006699)
- Seletor de período: mês + ano (ex: "Julho 2025"), com setas de navegação para meses anteriores/próximos
- Lado direito: avatar do usuário logado

**Barra de resumo** (abaixo do header, fundo branco, sombra sutil)
- 3 cards de métricas lado a lado:
  - "Total de professores": número (ex: 20)
  - "Prontos para envio": número com badge verde (ex: 15)
  - "Com pendências": número com badge vermelho (ex: 5)
- Botão primário "Enviar ao financeiro" (azul #006699, Manrope Bold) — posicionado à direita da barra

**Filtros**
- Linha de filtros: dropdown "Todos os status" + dropdown "Todas as modalidades" + campo de busca por nome

**Tabela de professores**
Colunas:
1. **Nome** — avatar circular com iniciais + nome completo
2. **Modalidades** — chips coloridos (ex: "Fixo", "Substituição", "Particular")
3. **Aulas no mês** — número
4. **Valor calculado** — R$ formatado, Manrope Bold
5. **Status** — badge colorido
6. **Ações** — ícone de seta/chevron para abrir detalhe

Linhas alternadas com fundo levemente diferente para legibilidade.

### Campos e tipos
- Seletor de período: input tipo month/select
- Campo de busca: text input com ícone de lupa
- Dropdowns: select component

### Botões e ações
| Botão | Ação |
|-------|------|
| "Enviar ao financeiro" (primário, azul) | Abre modal de confirmação → Tela 5 |
| Linha da tabela (clicável) | Navega para Tela 2 — Detalhe do Professor |
| Setas do seletor de período | Navega entre meses |

### Estados da interface
- **Carregamento:** skeleton loader nas linhas da tabela
- **Vazio:** ilustração + texto "Nenhum professor encontrado para este período"
- **Filtro sem resultado:** mensagem "Nenhum professor corresponde aos filtros aplicados" + botão "Limpar filtros"
- **Todos prontos:** botão "Enviar ao financeiro" habilitado, cor azul cheia
- **Com pendências:** botão "Enviar ao financeiro" desabilitado, cor cinza, tooltip "X professores ainda têm pendências"

### Badges de status
| Status | Cor de fundo | Cor do texto |
|--------|-------------|--------------|
| Pendente | `#FFF3E0` | `#E65100` |
| Em revisão | `#E3F2FD` | `#006699` |
| Pronto para envio | `#E8F5E9` | `#2E7D32` |

### Alertas visuais
- Professores com falta não coberta: ícone de atenção (⚠️ laranja) ao lado do nome
- Professores com substituição pendente: ícone de relógio (🕐 amarelo) ao lado do nome

### Validações
- Botão de envio desabilitado se qualquer professor não estiver "Pronto para envio"
- Tooltip explicativo no botão desabilitado

### Regras de negócio
- Período padrão: mês corrente
- Valor exibido = Σ aulas + bônus − descontos (calculado automaticamente)
- Substituições já entram no cálculo do substituto

### Observações de UX/UI
- A tabela deve ter scroll interno se houver mais de 10 professores
- O botão de envio deve ser visualmente destacado (tamanho maior que o padrão) — é a ação mais importante da tela
- Status badges devem ter ícone pequeno à esquerda do texto para acessibilidade (não depender só de cor)
- Manter o header e a barra de resumo fixos durante o scroll da tabela

---

## Tela 2 — Detalhe do Professor

### Objetivo
Breakdown completo do cálculo de remuneração de um professor no período. Permite à Juliana conferir cada linha, validar substituições, revisar faltas e confirmar o valor final.

### Fluxo de navegação
- **Origem:** Tela 1 (Fechamento Mensal) — clique em um professor
- **Destino:** → Tela 3 (Revisão de Substituições) ao clicar em "Revisar substituições"
- **Destino:** → Tela 4 (Bônus e Descontos) ao clicar em "Gerenciar"
- **Retorno:** botão "Voltar" retorna à Tela 1

### Estrutura e organização dos elementos

**Header da página**
- Botão "← Voltar" (ghost, sem borda)
- Breadcrumb: "Fechamento Mensal > [Nome do Professor]"
- Título: nome do professor (H1, Manrope Bold)
- Subtítulo: período de referência + modalidades ativas (chips)
- Lado direito: badge de status atual + botão "Marcar como Pronto" (primário azul)

**Card de Resumo Financeiro** (topo, destaque visual)
- Fundo azul escuro (#004a6e) ou azul primário
- 3 colunas:
  - "Subtotal aulas": valor em branco
  - "Bônus": valor em verde claro
  - "Descontos": valor em vermelho claro
- Linha de separação
- "Total a receber": valor maior, Manrope Bold, branco, destaque

**Seção: Aulas Ministradas**
- Título da seção + contador (ex: "Aulas Ministradas · 18 aulas")
- Tabela com colunas: Data | Turma/Modalidade | Tipo | Valor unitário | Status
- Tipos: chip "Fixo" (azul), "Substituição" (ciano), "Extra" (verde), "Particular" (roxo)
- Status da aula: "Realizada" (verde), "Falta coberta" (cinza), "Falta não coberta" (vermelho com ícone ⚠️)

**Alerta de pendência** (aparece quando há falta não coberta)
- Banner vermelho claro com ícone de alerta
- Texto: "X falta(s) não coberta(s) encontrada(s). Revise antes de marcar como Pronto."
- Botão no banner: "Revisar substituições"

**Seção: Bônus e Descontos**
- Título da seção
- Linha de bônus: descrição + valor positivo (verde)
- Linha de desconto: descrição + valor negativo (vermelho)
- Botão "Gerenciar" (secundário, outline azul) → Tela 4

**Seção: Histórico de Alterações**
- Accordion/expansível, fechado por padrão
- Linhas: data/hora | usuário | campo alterado | valor anterior → novo valor

### Campos e tipos
- Sem campos editáveis diretamente nesta tela (edição via telas 3 e 4)

### Botões e ações
| Botão | Ação |
|-------|------|
| "← Voltar" | Retorna à Tela 1 |
| "Revisar substituições" | Navega para Tela 3 |
| "Gerenciar" (bônus e descontos) | Navega para Tela 4 |
| "Marcar como Pronto" | Muda status para "Pronto para envio" |
| "Ver histórico de alterações" | Expande accordion de log |

### Estados da interface
- **Carregamento:** skeleton loader nas seções
- **Com pendência (falta não coberta):** banner de alerta visível, botão "Marcar como Pronto" desabilitado
- **Com substituição pendente:** aviso na seção de aulas, botão "Marcar como Pronto" desabilitado
- **Pronto:** badge "Pronto para envio" no header, botão muda para "Editar" (desbloqueando revisão)
- **Em revisão:** badge "Em revisão" + botão "Marcar como Pronto" habilitado

### Validações
- "Marcar como Pronto" bloqueado se houver faltas não cobertas sem revisão
- "Marcar como Pronto" bloqueado se houver substituições pendentes

### Regras de negócio
- Falta coberta: excluída do valor, mostra nome do substituto
- Falta não coberta: excluída do valor + alerta
- Particular: valor unitário diferenciado conforme cadastro
- Qualquer edição nas telas 3 e 4 reverte status para "Em revisão"

### Observações de UX/UI
- O card de resumo financeiro deve ser sticky no topo durante scroll — Juliana precisa sempre ver o total
- Faltas não cobertas devem ter destaque visual forte (vermelho), não apenas um ícone
- A tabela de aulas deve ser legível em densidade média (não compacta demais) — Juliana lida com ~20 entradas por professor
- Agrupar aulas por tipo (fixo, substituição, extra, particular) com cabeçalhos de grupo melhora a escaneabilidade

---

## Tela 3 — Revisão de Substituições

### Objetivo
Listar e confirmar todas as substituições do período para um professor, garantindo que o valor seja redirecionado corretamente ao substituto.

### Fluxo de navegação
- **Origem:** Tela 2 (Detalhe do Professor) — botão "Revisar substituições"
- **Retorno:** botão "← Voltar ao detalhe" retorna à Tela 2 com dados atualizados

### Estrutura e organização dos elementos

**Header**
- Botão "← Voltar ao detalhe"
- Título: "Revisão de Substituições — [Nome do Professor]"
- Subtítulo: período + total de substituições pendentes

**Filtros de visualização**
- Tabs ou segmented control: "Todas" | "Como titular" | "Como substituto"

**Cards de substituição** (um card por substituição, empilhados)
Cada card contém:
- Linha 1: Data da aula + turma/modalidade
- Linha 2: "Titular:" nome do professor ausente
- Linha 3: "Substituto:" nome do professor que cobriu (ou campo para selecionar)
- Linha 4: Impacto financeiro — "Valor que será redirecionado: R$ XX,XX"
- Badge de status: "Pendente" (laranja) ou "Confirmada" (verde)
- Ações: botão "Confirmar" (primário) + botão "Editar" (secundário)

**Barra inferior fixa**
- Contador: "X de Y substituições confirmadas"
- Botão "Confirmar todas as pendentes" (primário azul, tamanho grande)

### Campos e tipos
- Seletor de substituto (quando editando): dropdown/search com lista de professores ativos

### Botões e ações
| Botão | Ação |
|-------|------|
| "Confirmar" (por card) | Muda status do card para "Confirmada" |
| "Editar" (por card) | Abre inline o campo de seleção de substituto |
| "Confirmar todas" | Confirma todas as substituições pendentes de uma vez |
| "← Voltar ao detalhe" | Retorna à Tela 2 com dados atualizados |

### Estados da interface
- **Sem substituições:** ilustração + "Nenhuma substituição encontrada para este período"
- **Todas confirmadas:** banner de sucesso verde + botão "Voltar ao detalhe" destacado
- **Carregando:** skeleton loader nos cards
- **Confirmação em lote:** loading indicator no botão "Confirmar todas"

### Validações
- Não é possível salvar uma substituição com titular = substituto (erro inline no campo)
- Campos de substituto são obrigatórios para salvar

### Regras de negócio
- Substituição confirmada: redireciona 100% do valor da aula ao substituto
- Substituição pendente: bloqueia status "Pronto" do professor titular
- Falta sem substituto registrado: permanece como "Falta não coberta"
- Confirmação gera registro no log de auditoria

### Observações de UX/UI
- Cards são mais adequados que tabela aqui: cada substituição é uma "decisão" que Juliana precisa tomar, e cards tornam o contexto mais claro
- O impacto financeiro (valor que será redirecionado) é informação crítica — deve ser visível sem expandir nada
- "Confirmar todas" deve ter um micro-modal de confirmação simples ("Confirmar X substituições?") para evitar cliques acidentais
- Indicar visualmente qual professor perde e qual ganha o valor

---

## Tela 4 — Bônus e Descontos

### Objetivo
Gerenciar os bônus lançados manualmente e visualizar os descontos pré-cadastrados para o professor no período.

### Fluxo de navegação
- **Origem:** Tela 2 (Detalhe do Professor) — botão "Gerenciar"
- **Retorno:** botão "← Voltar ao detalhe" retorna à Tela 2 com totais atualizados

### Estrutura e organização dos elementos

**Header**
- Botão "← Voltar ao detalhe"
- Título: "Bônus e Descontos — [Nome do Professor]"
- Subtítulo: período de referência

**Card: Bônus**
- Cabeçalho do card: "Bônus" + total de bônus (verde, destaque)
- Lista de bônus lançados:
  - Cada linha: descrição | valor | data de lançamento | quem lançou | botão "Remover" (ícone de lixeira, vermelho)
- Estado vazio: "Nenhum bônus lançado neste período"
- Botão "+ Adicionar bônus" (outline azul, no rodapé do card)

**Modal: Adicionar bônus** (aparece ao clicar em "+ Adicionar")
- Campo: "Descrição" (text input, obrigatório, placeholder: ex. "Comissão por indicação de 3 alunos")
- Campo: "Valor (R$)" (number input, obrigatório, somente positivo)
- Botões: "Cancelar" (ghost) + "Adicionar" (primário azul)

**Modal: Remover bônus** (aparece ao clicar na lixeira)
- Texto: "Tem certeza que deseja remover este bônus?"
- Campo: "Justificativa" (textarea, obrigatório)
- Botões: "Cancelar" (ghost) + "Remover" (destrutivo, vermelho)

**Card: Descontos pré-cadastrados**
- Cabeçalho do card: "Descontos" + total de descontos (vermelho, destaque)
- Lista de descontos:
  - Cada linha: tipo de desconto | valor | data de cadastro | ícone de cadeado (somente leitura)
- Banner informativo: "Descontos são configurados no cadastro do professor e não podem ser editados aqui."
- Link: "Ir ao cadastro do professor →"
- Estado vazio: "Nenhum desconto pré-cadastrado para este período"

**Rodapé fixo da tela**
- Subtotal bônus: valor verde
- Subtotal descontos: valor vermelho
- Saldo líquido desta seção: valor em destaque
- Botão "Salvar e voltar" (primário azul)

### Campos e tipos
| Campo | Tipo | Obrigatório | Validação |
|-------|------|-------------|-----------|
| Descrição do bônus | Text input | Sim | Mín. 10 caracteres |
| Valor do bônus | Number input | Sim | > 0, formato R$ |
| Justificativa de remoção | Textarea | Sim | Mín. 10 caracteres |

### Botões e ações
| Botão | Ação |
|-------|------|
| "+ Adicionar bônus" | Abre modal de adição |
| Ícone lixeira | Abre modal de remoção com justificativa |
| "Salvar e voltar" | Persiste alterações e retorna à Tela 2 |
| "← Voltar ao detalhe" | Retorna sem salvar (confirmar se há alterações não salvas) |

### Estados da interface
- **Carregando:** skeleton loader nas listas
- **Salvando:** loading no botão "Salvar e voltar"
- **Salvo com sucesso:** toast de sucesso "Alterações salvas"
- **Erro ao salvar:** toast de erro + possibilidade de tentar novamente

### Validações
- Bônus sem descrição: campo destacado em vermelho + mensagem "Descrição é obrigatória"
- Bônus com valor ≤ 0: campo destacado + mensagem "Informe um valor maior que zero"
- Remoção sem justificativa: campo destacado + mensagem "Justificativa é obrigatória"

### Regras de negócio
- Bônus são de inserção manual pela equipe administrativa
- Descontos pré-cadastrados são somente leitura nesta tela
- Alterações refletem em tempo real no total do Detalhe do Professor
- Todos os lançamentos e remoções registram no log de auditoria

### Observações de UX/UI
- Separar visualmente bônus (positivo, verde) de descontos (negativo, vermelho) com cards distintos — psicologicamente diferente
- O rodapé fixo com o saldo líquido é crucial: Juliana precisa ver o impacto de cada alteração em tempo real sem rolar até o fim
- O cadeado nos descontos pré-cadastrados comunica instantaneamente "isso não é editável aqui", sem precisar de texto explicativo
- Modal de remoção deve mostrar qual bônus está sendo removido e seu valor, para evitar engano

---

## Tela 5 — Relatório de Pagamento

### Objetivo
Pré-visualização consolidada do fechamento de todos os professores, com breakdown completo, antes do envio oficial ao financeiro. Após o envio, o período fica bloqueado.

### Fluxo de navegação
- **Origem:** Tela 1 (Fechamento Mensal) — botão "Enviar ao financeiro"
- **Retorno:** botão "← Voltar" retorna à Tela 1 sem enviar
- **Ação final:** confirmação de envio → tela de sucesso (ou volta à Tela 1 com status "Enviado")

### Estrutura e organização dos elementos

**Header**
- Botão "← Voltar"
- Título: "Relatório de Pagamento — [Mês Ano]"
- Subtítulo: "Revisão final antes do envio ao financeiro"
- Badge: "X professores · Total: R$ XX.XXX,XX"

**Barra de ação (topo, sticky)**
- Lado esquerdo: indicador de completude — "20 de 20 professores prontos ✓" (verde) ou "15 de 20 prontos — 5 com pendências" (laranja)
- Lado direito: botão "Confirmar e enviar ao financeiro" (primário azul, tamanho grande)

**Lista de professores com breakdown expansível**
Cada linha/accordion:
- Linha fechada (padrão): avatar + nome + total individual + botão "▼ Ver detalhes"
- Linha expandida: tabela interna com:
  - Aulas por modalidade: tipo | qtde | valor unitário | subtotal
  - Substituições: referências e valores
  - Bônus: descrição + valor
  - Descontos: descrição + valor
  - Total final do professor (destacado)

**Seção: Histórico de relatórios anteriores**
- Accordion fechado por padrão
- Lista: mês/ano | data de envio | usuário que enviou | valor total | botão "Visualizar"

**Modal de confirmação de envio**
- Título: "Confirmar envio ao financeiro?"
- Resumo: período + total de professores + valor total
- Aviso: "Após o envio, o período ficará bloqueado para edições."
- Botões: "Cancelar" (ghost) + "Confirmar envio" (primário azul)

**Tela de sucesso (pós-envio)**
- Ícone de check verde grande
- Título: "Relatório enviado com sucesso!"
- Subtítulo: "Enviado em [data/hora] por [usuário]"
- Botão: "Voltar ao início"

### Campos e tipos
- Sem campos editáveis (tela de revisão e envio apenas)

### Botões e ações
| Botão | Ação |
|-------|------|
| "← Voltar" | Retorna à Tela 1 sem enviar |
| "▼ Ver detalhes" | Expande o accordion do professor |
| "Confirmar e enviar" | Abre modal de confirmação |
| "Confirmar envio" (no modal) | Executa o envio, exibe tela de sucesso |
| "Cancelar" (no modal) | Fecha modal, permanece na tela |
| "Visualizar" (histórico) | Abre relatório anterior em modo leitura |

### Estados da interface
- **Todos prontos:** botão de envio habilitado, indicador verde
- **Com pendências:** botão desabilitado, indicador laranja, lista os professores pendentes
- **Enviando:** loading no botão, overlay na tela
- **Enviado:** tela de sucesso com confirmação
- **Histórico vazio:** "Este é o primeiro relatório do período"

### Validações
- Envio só executado se todos os professores estiverem "Pronto para envio"
- Modal de confirmação obrigatório antes do envio definitivo

### Regras de negócio
- Após o envio, período bloqueado — nenhum dado é editável
- Relatório exibe breakdown completo para transparência ao financeiro
- Data, hora e usuário do envio registrados no histórico
- Relatórios anteriores acessíveis e somente leitura

### Observações de UX/UI
- O breakdown expansível é o coração desta tela: o financeiro precisa entender cada linha sem precisar pedir explicação à Juliana
- Usar accordion em vez de mostrar tudo expandido: a tela não pode ser uma parede de dados
- O botão de envio deve ter um estado visual muito claro de "habilitado vs. desabilitado" — é a ação mais crítica e irreversível do sistema
- A tela de sucesso deve ser simples e tranquilizadora — registrar data/hora do envio dá segurança a Juliana
- Considerar um modo de impressão/exportação PDF do relatório (pós-MVP)
