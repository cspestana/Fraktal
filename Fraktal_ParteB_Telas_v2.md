# Fraktal — Parte B: Descrição das Telas (v2)

**Identidade visual em todas as telas:**
- Tipografia: Manrope Bold + Regular
- Primária: Azul `#006699`
- Secundária: Ciano `#00CCCC`
- Neutra: Cinza `#626871`
- Background: `#F5F6F8`
- Cards: `#FFFFFF`

---

## Header padrão — aplicar em TODAS as telas

O header tem **duas linhas**:

**Linha 1:** Logo "Fraktal" (esquerda, azul #006699, Manrope Bold) + ícones de notificação, ajuda e avatar do usuário (direita)

**Linha 2 — Top navigation:**
`Dashboard · Financeiro · Relatórios · Configurações`

- Itens inativos: texto cinza #626871, peso regular
- Item ativo: texto azul #006699, peso bold, com linha/borda inferior azul #006699 de 2px
- Hover: leve fundo cinza claro por baixo do texto
- As duas linhas ficam dentro de um header branco com sombra sutil na base

---

## Tela 1 — Fechamento Mensal

**Top nav:** `Dashboard · Financeiro · Relatórios · Configurações`
**Aba ativa:** Financeiro

**Breadcrumb abaixo do header:** Financeiro > Fechamento Mensal

---

**Título e seletor de período**
- Título: "Fechamento Mensal" (H1, Manrope Bold, preto)
- Subtítulo: "Gerencie e envie a folha de pagamento dos professores." (cinza #626871)
- Seletor de período no canto direito: botão com "< Julho 2025 >" — setas para navegar entre meses

---

**Barra de resumo** (card branco com sombra leve)
- 3 métricas lado a lado:
  - "TOTAL PROFESSORES" — valor: 20
  - "PRONTOS" — valor: 15, ícone de check verde
  - "PENDENTES" — valor: 5, ícone de triângulo laranja
- Botão "Enviar ao financeiro" no lado direito — cinza/desabilitado quando há pendentes, azul #006699 quando todos prontos

---

**Filtros**
- Dropdown "Todos os status"
- Dropdown "Todas as modalidades"
- Campo de busca "Buscar professor..." com ícone de lupa (lado direito)

---

**Tabela de professores**
Colunas: NOME | MODALIDADES | AULAS NO MÊS | VALOR CALCULADO | STATUS | (chevron ›)

Cada linha:
- NOME: foto/avatar circular + nome em bold + especialidade em cinza abaixo
- MODALIDADES: chips com nome da modalidade (ex: "Turma Fixa", "Aula Particular", "Aula Avulsa")
- AULAS NO MÊS: número
- VALOR CALCULADO: "R$ X.XXX,00" em bold — sempre visível, mesmo quando pendente
- STATUS: badge colorido (ver abaixo)
- Chevron › no final de cada linha (indica que é clicável)
- Professores com alerta: ícone de triângulo laranja ⚠ ao lado do nome

**Badges de status:**
- Pronto → fundo verde claro, texto verde, ícone de check
- Pendente → fundo laranja claro, texto laranja, ícone de triângulo
- Revisão → fundo azul claro, texto azul, ícone de setas circulares 🔄

Linhas da tabela são clicáveis e levam à Tela 2.

---

## Tela 2 — Detalhe do Professor

**Top nav:** `Dashboard · Financeiro · Relatórios · Configurações`
**Aba ativa:** Financeiro

**Breadcrumb:** Financeiro > Fechamento Mensal > [Nome do Professor]

---

**Header da página**
- Botão "← Voltar" (ghost, sem fundo)
- Nome do professor: H1, Manrope Bold
- Linha abaixo: período (ex: "Julho 2025") · modalidades como chips (ex: "Ballet", "Jazz")
- Lado direito: badge de status atual + botão "Marcar como Pronto" (azul #006699, bold)
  - Botão desabilitado (cinza) quando há pendências

---

**Card de resumo financeiro** (fundo azul escuro #004a6e, texto branco)
4 colunas em uma linha:
- "Subtotal aulas" — R$ X.XXX,00
- "Bônus" — +R$ XXX,00 (texto verde claro)
- "Descontos" — -R$ XX,00 (texto vermelho claro)
- "Total a receber" — R$ X.XXX,00 (maior, bold, destaque)

---

**Banner de alerta** (visível apenas quando há falta não coberta)
Fundo vermelho claro, ícone ⚠ vermelho
Texto: "X falta(s) não coberta(s) encontrada(s). Revise antes de marcar como Pronto."
Botão inline no banner: "Revisar substituições" (outline branco ou vermelho escuro)

---

**Seção: Aulas Ministradas**
Título: "Aulas Ministradas · XX aulas" + botão "Filtrar" (direita)

Tabela com colunas: DATA | TURMA/MODALIDADE | TIPO | VALOR UNITÁRIO | STATUS

- DATA: dia/mês/ano + horário abaixo em cinza
- TURMA/MODALIDADE: nome da turma + sala abaixo em cinza
- TIPO: chip colorido
  - "Fixo" → azul
  - "Substituição" → ciano
  - "Extra" → verde
  - "Particular" → roxo
- VALOR UNITÁRIO: "R$ XXX,00" — com strikethrough e cinza quando falta
- STATUS:
  - "Realizada" → ícone check verde
  - "Falta coberta" → texto cinza com strikethrough no valor
  - "Falta não coberta" → texto vermelho bold + ícone ⚠

---

**Seção: Bônus e Descontos**
Linha com título + totais resumidos + botão "Gerenciar" (outline azul)
Ao clicar em "Gerenciar" → Tela 4

---

**Seção: Histórico de alterações**
Accordion fechado por padrão, título "Ver histórico de alterações"
Ao expandir: lista com data/hora | usuário | campo | valor anterior → novo valor

---

## Tela 3 — Revisão de Substituições

**Top nav:** `Dashboard · Financeiro · Relatórios · Configurações`
**Aba ativa:** Financeiro

**Breadcrumb:** Financeiro > Fechamento Mensal > [Nome do Professor] > Revisão de Substituições

---

**Header da página**
- Botão "← Voltar ao detalhe" (ghost)
- Título: "Revisão de Substituições — [Nome do Professor]"
- Subtítulo: "Julho 2025 · X substituições pendentes"

---

**Tabs de filtro** (abaixo do header)
3 abas: `Todas` | `Como titular` | `Como substituto`
Aba ativa com sublinhado azul e texto azul bold — mesmo padrão do top nav

---

**Cards de substituição** (um card por substituição, empilhados)

Cada card tem:
- Linha do topo: data + nome da turma/sala + badge de status (lado direito)
  - "Pendente" → badge laranja
  - "Confirmada" → badge verde com ícone de check
- Linha do meio: dois blocos lado a lado com seta → entre eles
  - Bloco esquerdo: label "TITULAR" em cinza pequeno + nome do professor com ícone de seta para baixo (vermelho — indica quem perde o valor)
  - Bloco direito: label "SUBSTITUTO" em cinza pequeno + nome ou campo "Selecione um professor" (quando pendente, campo com borda, fundo branco, ícone de chevron — deixar explícito que é um dropdown clicável)
- Linha inferior: fundo cinza levemente diferente — "Valor que será redirecionado: R$ XXX,00"
- Rodapé do card: botão "Editar" (outline cinza) + botão "Confirmar" (azul #006699) — visíveis apenas em substituições Pendentes

---

**Barra inferior fixa**
- Esquerda: "X de Y substituições confirmadas"
- Direita: botão "Confirmar todas as pendentes" (azul #006699, bold, tamanho grande)

---

## Tela 4 — Bônus e Descontos

**Top nav:** `Dashboard · Financeiro · Relatórios · Configurações`
**Aba ativa:** Financeiro

**Breadcrumb:** Financeiro > Fechamento Mensal > [Nome do Professor] > Bônus e Descontos

---

**Header da página**
- Botão "← Voltar ao detalhe" (ghost)
- Título: "Bônus e Descontos — [Nome do Professor]"
- Subtítulo: "Julho 2025"

---

**Layout de dois cards lado a lado**

**Card esquerdo — Bônus**
- Header do card: "Bônus" (bold) + total em verde "+R$ XXX,00" (direita)
- Lista de bônus lançados, cada linha:
  - Descrição em bold
  - Data + "· Por: [usuário] (Admin)" em cinza abaixo
  - Valor "+R$ XXX,00" em verde (direita)
  - Ícone de lixeira 🗑 em vermelho (extrema direita)
- Estado vazio: texto cinza centralizado "Nenhum bônus lançado neste período"
- Botão no rodapé do card: "+ Adicionar bônus" (outline azul, largura total do card)

**Card direito — Descontos**
- Header do card: "Descontos" (bold) + total em vermelho "-R$ XX,00" (direita)
- Banner informativo (fundo azul clarinho, ícone ℹ):
  "Descontos são configurados no cadastro do professor e não podem ser editados aqui."
  Link: "Ir ao cadastro do professor →"
- Label: "Pré-cadastrados (Somente leitura)"
- Lista de descontos, cada linha:
  - Ícone de cadeado 🔒 + nome do desconto
  - Data abaixo em cinza
  - Valor "-R$ XX,00" em vermelho (direita)

---

**Rodapé fixo da tela** (fundo branco, sombra no topo)
- Esquerda: "Subtotal bônus: +R$ XXX,00" em verde · "Subtotal descontos: -R$ XX,00" em vermelho
- Centro: "Saldo líquido: R$ XXX,00" em bold, tamanho maior
- Direita: botão "Salvar e voltar" (azul #006699, bold)

---

## Tela 5 — Relatório de Pagamento

**Top nav:** `Dashboard · Financeiro · Relatórios · Configurações`
**Aba ativa:** Financeiro

**Breadcrumb:** Financeiro > Fechamento Mensal > Relatório de Pagamento

---

**Header da página**
- Botão "← Voltar" (ghost)
- Título: "Relatório de Pagamento — Julho 2025"
- Subtítulo: "Revisão final antes do envio ao financeiro"
- Linha abaixo: badge "20 professores · Total: R$ XX.XXX,00" (azul claro)

---

**Barra de ação** (sticky no topo ao fazer scroll)
- Esquerda: indicador de completude
  - Todos prontos: "✓ 20 de 20 professores prontos" (ícone e texto verdes)
  - Com pendências: "⚠ 15 de 20 professores prontos — 5 com pendências" (laranja)
- Direita: botão "Confirmar e enviar ao financeiro"
  - Azul #006699 bold quando todos prontos
  - Cinza desabilitado quando há pendências

---

**Lista de professores com breakdown expansível**

Cada professor = uma linha/accordion:

**Estado fechado (padrão):**
Avatar + Nome + especialidade em cinza | valor total em bold | botão "Ver detalhes ∨"

**Estado expandido:**
Tabela interna com colunas: CATEGORIA | QTDE | UNITÁRIO | SUBTOTAL
- Linha: Aulas [modalidade] (ex: "Aulas (Ballet)") | número | R$ XXX,00 | R$ X.XXX,00
- Linha: Substituições | número | R$ XXX,00 | R$ XXX,00
- Linha: Bônus: [descrição] | — | — | +R$ XXX,00 (verde)
- Linha: Descontos: [descrição] | — | — | -R$ XX,00 (vermelho)
- Linha de total: "Total [Nome]:" em bold | — | — | R$ X.XXX,00 em bold azul

**Atenção:** as especialidades e modalidades dos professores devem ser de dança/artes:
ex: Ballet Clássico, Street Dance, Teatro e Expressão Corporal, Jazz, Dança Contemporânea, Flamenco — nunca matérias escolares como Matemática ou História.

---

**Seção: Histórico de relatórios anteriores**
Accordion fechado por padrão, no final da página
Ao expandir: lista com Mês/Ano | Data de envio | Usuário | Valor total | botão "Visualizar"

---

**Modal de confirmação** (aparece ao clicar em "Confirmar e enviar")
- Título: "Confirmar envio ao financeiro?"
- Resumo: período + total de professores + valor total
- Aviso em cinza: "Após o envio, o período ficará bloqueado para edições."
- Botões: "Cancelar" (ghost) + "Confirmar envio" (azul #006699)
