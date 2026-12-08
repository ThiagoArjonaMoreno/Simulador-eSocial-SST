# Guia de Uso — Simulador Acadêmico eSocial Web SST (Leiaute S-1.3)

Este guia orienta como navegar, configurar cenários, testar regras e emitir relatórios no **Simulador Acadêmico eSocial Web SST**, voltado ao ensino e à prática de Segurança e Saúde no Trabalho no eSocial (baseado no Manual de Orientação do eSocial — Leiaute S-1.3, consolidado até NO 11.2026).

> **Aviso:** Este simulador tem finalidade exclusivamente pedagógica e didática. Ele não possui vínculo oficial com o governo, não realiza transmissões reais ao Ambiente Nacional do eSocial e não substitui sistemas oficiais, pareceres técnicos ou consultoria especializada.

---

## 1. Visão Geral da Interface

Ao abrir o simulador, a tela é organizada em quatro partes principais:

* **Cabeçalho e barra de abas:** exibe a identificação do ambiente didático, acesso rápido ao relatório em PDF e as abas de trabalho:
  * `0. Base RET & Preliminares`: configuração da base prévia do empregador e do trabalhador.
  * `S-2210 (CAT)`: Comunicação de Acidente de Trabalho.
  * `S-2220 (ASO / Monitoramento)`: Monitoramento da Saúde do Trabalhador.
  * `S-2240 (Agentes Nocivos)`: Condições Ambientais do Trabalho.
  * `S-2230 (Afastamento)`: evento optativo de afastamento temporário.
  * `S-2221 (Toxicológico)`: evento optativo de exame toxicológico do motorista profissional.
  * `S-3000 (Exclusão)`: evento optativo para tornar sem efeito um evento transmitido na sessão.
  * `Histórico & Relatório PDF`: registro de transmissões, diagnóstico e exportação em PDF.
* **Coluna lateral esquerda:** reúne os campos opcionais de identificação do aluno para o PDF, o resumo do estado atual do **RET (Registro de Eventos Trabalhistas)**, os botões de sorteio de cenários e o **Injetor de Armadilhas do RET**.
* **Área central de trabalho:** apresenta o formulário do evento selecionado, o painel de retorno da transmissão (código, recibo ou ocorrências com explicações pedagógicas) e a pré-visualização em XML.
* **Faixa de notificação:** exibe avisos rápidos sobre atualizações da base RET, sorteios e armadilhas sem bloquear a tela.

---

## 2. Passo a Passo de Utilização

### Passo 1 — Configure ou sorteie a base prévia no RET (`0. Base RET & Preliminares`)
Os eventos de SST dependem do encadeamento prévio com eventos de tabela e de vínculo registrados no RET:

1. Na aba **0. Base RET & Preliminares**, você pode editar manualmente os dados do empregador (`S-1000`), estabelecimento e lotação (`S-1005` / `S-1020`) e vínculo do trabalhador (`S-2200`, `S-2300`, `S-2190` ou `S-2299`).
2. Clique em **Atualizar Base RET** (ou **Salvar Alterações no RET**) para aplicar as mudanças.
3. Se preferir, use os botões da barra lateral:
   * **Sortear Cenário Limpo**: carrega uma empresa e um trabalhador com base RET íntegra.
   * **Sortear com Armadilha**: sorteia um cenário com inconsistência prévia de cadastro/vínculo para treinar diagnóstico.
4. Clique em **Copiar CPF, Matrícula e Inscrição do RET para os Formulários SST** para preencher automaticamente os campos de identificação nos formulários de SST.

### Passo 2 — Preencha e transmita o evento
Escolha a aba do evento desejado e preencha os campos obrigatórios (marcados com `*`):

* **S-2210 (CAT):** informe os dados do acidente ou doença, local da ocorrência, parte atingida (Tabela 13), agente causador (Tabelas 14/15), situação geradora (Tabela 16), natureza da lesão (Tabela 17) e dados do atestado médico. Você pode usar **Preencher Exemplo Válido** para carregar um caso base completo.
* **S-2220 (ASO / Monitoramento):** selecione o tipo de exame ocupacional, data e resultado do ASO, os exames realizados (Tabela 27 — incluindo a avaliação clínica ocupacional `0295` exigida para emissão do ASO) e os dados do médico examinador e do médico responsável pelo PCMSO. Use **Adicionar Exame / Avaliação Clínica** para incluir múltiplos exames.
* **S-2240 (Agentes Nocivos):** preencha a data de início (e de fim, se houver), setor, inscrição do ambiente, descrição das atividades, agentes da Tabela 24 (com critérios de avaliação e medidas de EPC/EPI) e o responsável pelos registros ambientais (`CREA` ou `CRM`). Use **Adicionar Agente Nocivo** para incluir mais de um agente.
* **Eventos optativos (`S-2230`, `S-2221`, `S-3000`):** utilize para simular afastamentos temporários, exame toxicológico ou exclusão de um evento transmitido anteriormente na mesma sessão (selecionando um recibo ativo na tabela ou informando os dados manualmente).

### Passo 3 — Analise o retorno e o XML
Ao clicar em **Assinar e Transmitir**:

* **Retorno `201` (Autorizado):** o evento é aceito, gera um **número de recibo** (podendo vir acompanhado de advertências, como envio fora do prazo) e passa a ficar disponível para simulação de retificação (`indRetif = 2`) ou exclusão (`S-3000`).
* **Retorno `401` (Rejeitado):** o simulador lista as ocorrências com código, regra acionada, origem provável (ex.: dependência de evento anterior do RH/DP ou falha de preenchimento SST) e a explicação do **Modo Professor** com orientações de correção.
* **Visualização do XML:** clique em **Visualizar XML** para inspecionar a estrutura gerada de acordo com o leiaute S-1.3.
* **Limpeza de formulário:** clique em **Limpar** para zerar os campos do formulário, códigos ocultos de tabela, retorno e prévia de XML.

### Passo 4 — Emita o relatório em PDF
1. Na coluna lateral esquerda, preencha opcionalmente seu **Nome do Aluno** e **Turma / Disciplina**.
2. Acesse a aba **Histórico & Relatório PDF**.
3. Revise os totais de transmissões, o log cronológico com recibos/ocorrências e as orientações técnicas geradas a partir das regras acionadas.
4. Clique em **Gerar / Salvar Relatório em PDF** para abrir a visualização de impressão do navegador e salvar o arquivo em PDF.

---

## 3. Roteiro de Práticas Recomendadas

| Prática | Como executar | Objetivo de aprendizagem |
| :--- | :--- | :--- |
| **1. Transmissão válida completa** | Mantenha a base RET íntegra, use **Preencher Exemplo Válido** no `S-2210`, `S-2220` e `S-2240` e transmita cada um. | Verificar o fluxo regular de autorização (`201`), geração de recibos e estrutura do XML. |
| **2. Falha prévia no RET (RH/DP)** | Acione uma armadilha na barra lateral (ex.: *Apenas S-2190*, *Trabalhador já desligado* ou *Empregador sem S-1000*) e tente enviar um evento SST. | Identificar quando o bloqueio decorre de pendência do RH/DP no RET e não de erro no formulário SST. |
| **3. Regra de negócio SST** | Tente transmitir um `S-2220` sem o procedimento `0295` ou um `S-2240` combinando `09.01.001` com outro agente nocivo. | Compreender exigências específicas do leiaute S-1.3 e das tabelas do eSocial. |
| **4. Retificação e exclusão** | Transmita um evento válido, copie o recibo gerado e envie uma retificação (`indRetif = 2`) ou exclua o registro na aba `S-3000`. | Praticar o ciclo de correção/exclusão de eventos e acompanhar o status do recibo. |

---

## 4. Créditos e Contribuição

* **Ideia original e coordenação pedagógica:** Prof. Thiago Moreno ([GitHub: ThiagoArjonaMoreno](https://github.com/ThiagoArjonaMoreno))
* **Desenvolvimento assistido:** estruturado com apoio do *Gemini* (Google)
* **Licença e colaboração:** projeto de caráter educacional; cópias (*forks*), adaptações e contribuições são bem-vindas, preservando os créditos ao autor original.
