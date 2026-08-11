# Regras de Negócio — Espaço Infantil Anjo Gabriel

## 1. Objetivo

Este documento define as regras operacionais e financeiras do sistema do Espaço Infantil Anjo Gabriel. Ele é a fonte de verdade para o desenvolvimento das telas, cálculos, contratos, competências, mensalidades, frequência e recebimentos.

As regras foram validadas com a administração em agosto de 2026. Alterações futuras devem ser registradas neste documento antes de serem implementadas.

## 2. Conceitos principais

- **Competência:** mês em que o atendimento foi prestado.
- **Cobrança:** valor devido por um contrato em uma competência.
- **Vencimento contratual:** dia 5 ou 10 do mês seguinte ao atendimento.
- **Vencimento efetivo:** vencimento contratual ajustado para o próximo dia útil quando necessário.
- **Dia faturável:** dia contratado que participa do cálculo da mensalidade.
- **Grupo familiar:** responsável e crianças cujos pagamentos podem ser realizados juntos.
- **Retificação:** correção auditada de uma competência já fechada.

## 3. Cadastro e grupo familiar

1. Cada criança possui cadastro próprio.
2. Crianças do mesmo responsável podem pertencer ao mesmo grupo familiar.
3. Cada criança possui contrato e mensalidades independentes.
4. Um único pagamento pode quitar integralmente várias mensalidades do mesmo grupo familiar.
5. O sistema terá inicialmente um único usuário geral de administração.

## 4. Contratos

### 4.1 Planos

O sistema oferece três planos:

- Meio período — manhã.
- Meio período — tarde.
- Período integral.

### 4.2 Faixas etárias iniciais

As faixas são configuráveis. A configuração inicial recomendada é:

| Faixa | Idade |
|---|---|
| Bebezinho | 4 a 17 meses |
| Bebê | 18 a 35 meses |
| Criança | 3 a 7 anos |

A idade é calculada pela data de nascimento. Ao mudar de faixa, o sistema deve avisar a administração. O novo valor precisa ser confirmado e passa a valer na competência seguinte. Competências antigas nunca são recalculadas por mudança de idade.

### 4.3 Frequência semanal

1. O contrato define de um a cinco dias por semana.
2. Os dias exatos da semana devem ser registrados.
3. O preço é definido pela combinação de faixa etária, plano e frequência semanal.
4. A frequência não deve ser precificada automaticamente como uma fração linear do plano de cinco dias. A tabela de valores é editável.

### 4.4 Alterações durante o mês

Mudanças de plano, período, frequência ou dias da semana podem valer no meio de uma competência. O cálculo deve dividir o mês em segmentos com datas de vigência.

Exemplo:

- Plano antigo de 01 a 14 de agosto.
- Plano novo a partir de 15 de agosto.
- Cada trecho usa o preço e os dias faturáveis de sua configuração.
- A cobrança de agosto é a soma dos dois trechos.

Toda alteração registra configuração anterior, nova configuração, data de início, motivo e usuário responsável.

### 4.5 Encerramento

1. O contrato termina no último dia frequentado.
2. A última competência é proporcional até essa data.
3. A cobrança da última competência vence normalmente no mês seguinte.
4. O histórico permanece disponível.
5. Um retorno após o encerramento cria um novo contrato.

## 5. Calendário faturável

1. Sábados e domingos são sempre excluídos.
2. Feriados sem atendimento são sempre excluídos.
3. Recessos são configuráveis individualmente:
   - conta para a mensalidade; ou
   - é excluído do cálculo proporcional.
4. Para contratos com dias específicos, apenas os dias da semana contratados entram no calendário faturável.
5. Faltas comuns não removem dias faturáveis.

## 6. Competências e vencimentos

1. A competência representa o mês do serviço.
2. A cobrança é pós-serviço: a competência de agosto vence em setembro.
3. No primeiro dia de cada mês, o sistema fecha e gera a competência do mês anterior.
4. O contrato escolhe um vencimento padrão entre os dias 5 e 10.
5. Outro dia pode ser autorizado como exceção, com justificativa.
6. Quando o vencimento cair em sábado, domingo ou feriado, passa para o próximo dia útil.
7. O sistema guarda o vencimento contratual e o vencimento efetivo.

Exemplo:

| Competência | Geração | Vencimento contratual | Vencimento efetivo |
|---|---|---|---|
| Agosto/2026 | 01/09/2026 | 10/09/2026 | Próximo dia útil, se necessário |

## 7. Cálculo proporcional

O cálculo proporcional é usado em:

- primeira competência do contrato;
- última competência do contrato;
- mudança de plano ou frequência no meio do mês;
- ausência programada aprovada;
- suspensão durante toda a competência.

Fórmula-base:

```text
valor proporcional =
valor mensal × dias faturáveis cobrados
÷ total de dias faturáveis da configuração na competência
```

Regras:

1. Entrada e saída contam quando forem dias contratados e faturáveis.
2. O resultado é arredondado para duas casas decimais.
3. Um mês completo mantém o valor mensal integral.
4. Em uma mudança no meio do mês, cada segmento é calculado separadamente e depois somado.

## 8. Frequência e ausências

### 8.1 Estados diários

- Presente.
- Ausente.
- Ausência programada.
- Dia extra realizado.

Não haverá registro de horário de entrada ou saída na primeira versão.

### 8.2 Falta comum

1. Uma falta pontual não reduz a mensalidade.
2. Avisar apenas que a criança não irá naquele dia não gera desconto.
3. A vaga continuou reservada e o dia permanece faturável.

### 8.3 Ausência programada

1. Deve ser solicitada com pelo menos três dias de antecedência.
2. Precisa informar data inicial e final.
3. Precisa ser aprovada pela administração.
4. Os dias contratados dentro do período aprovado são retirados da cobrança.
5. Uma semana programada gera cobrança proporcional ao restante do mês.
6. Um mês inteiro programado zera a competência, mantendo o contrato ativo.
7. Solicitações fora do prazo não geram desconto, salvo exceção justificada pela administração.

## 9. Dias extras

1. Uma criança pode frequentar um dia fora da agenda contratada.
2. O dia extra começa como agendado.
3. Só gera cobrança depois de marcado como realizado.
4. Falta ou cancelamento não gera cobrança.
5. O valor vem de uma tabela por faixa etária e período, com possibilidade de ajuste justificado.
6. O dia extra é um lançamento adicional na competência em que ocorreu.

## 10. Formação da cobrança

```text
valor final =
mensalidade proporcional ou integral
+ dias extras realizados
+ multa manual
+ juros manuais
- desconto
- abatimento
```

### 10.1 Descontos

- **Recorrente:** configurado no contrato e aplicado às competências futuras.
- **Pontual:** aplicado a uma competência específica.
- Pode ser percentual ou valor fixo.
- Sempre registra motivo e usuário responsável.
- Desconto para irmãos não é automático; depende de negociação.

### 10.2 Multa e juros

1. Não são aplicados automaticamente na primeira versão.
2. Podem ser adicionados manualmente conforme a situação.
3. Todo ajuste exige motivo e histórico.
4. Uma cobrança pode ficar vencida mesmo sem multa ou juros.

### 10.3 Taxas adicionais

Não haverá inicialmente taxa de matrícula, rematrícula ou material. A estrutura deve permitir lançamentos adicionais futuros sem alterar o modelo financeiro.

## 11. Pagamentos

### 11.1 Formas aceitas

- Pix.
- Dinheiro.
- Cartão.
- Boleto.

Todos os meios são processados externamente. O sistema apenas registra e controla o recebimento.

### 11.2 Quitação

1. Pagamentos parciais não são permitidos.
2. O valor precisa quitar integralmente as cobranças selecionadas.
3. Valor menor ou maior que o total é recusado.
4. Negociações devem ser lançadas como desconto ou abatimento antes do pagamento.
5. Um pagamento familiar pode quitar várias mensalidades integrais de crianças diferentes.
6. Cada mensalidade mantém sua vinculação individual ao pagamento consolidado.
7. Boleto só quita a cobrança quando estiver compensado.

### 11.3 Dados registrados

- Data e hora do recebimento.
- Forma de pagamento.
- Valor integral.
- Cobranças quitadas.
- Código, referência ou comprovante opcional.
- Observação.
- Usuário responsável.

## 12. Estados financeiros

- **Em aberto:** ainda não venceu e possui saldo.
- **Vencida:** passou do vencimento efetivo e não foi quitada.
- **Paga:** valor final quitado integralmente.
- **Isenta:** valor zerado por decisão autorizada.
- **Cancelada:** cobrança invalidada com justificativa.

Não existe o estado “parcialmente paga”.

## 13. Fechamento, reabertura e retificação

1. A competência anterior é fechada no primeiro dia do mês seguinte.
2. Uma competência fechada pode ser reaberta para correção.
3. A administração localiza a competência do contrato incorreto e faz a retificação.
4. A retificação guarda valor anterior, valor novo, motivo, data e usuário.
5. Depois da correção, a competência é fechada novamente.
6. Registros históricos não devem ser apagados silenciosamente.

## 14. Configurações editáveis

O sistema deve possuir uma área de configurações para:

- preços por faixa etária, plano e frequência;
- valores de dias extras;
- faixas etárias;
- dias de vencimento padrão;
- feriados;
- recessos e impacto no cálculo;
- descontos recorrentes;
- regras proporcionais;
- dados e identidade visual da escola.

## 15. Fora do escopo inicial

- Emissão automática de Pix.
- Emissão ou baixa automática de boletos.
- Integração com operadoras de cartão.
- Pagamentos parciais.
- Controle de horários de entrada e saída.
- Multa e juros automáticos.
- Múltiplos usuários e níveis de permissão.

## 16. Critérios essenciais de aceite

1. Agosto é sempre identificado como agosto, mesmo que seja pago em setembro.
2. A cobrança de agosto é gerada em 1º de setembro.
3. Vencimentos em dias não úteis avançam para o próximo dia útil.
4. Faltas comuns não reduzem o valor.
5. Ausências aprovadas com antecedência reduzem apenas os dias contratados atingidos.
6. Mudanças de plano no meio do mês criam segmentos proporcionais.
7. Dias extras cancelados não geram cobrança.
8. Um pagamento familiar quita integralmente várias cobranças individuais.
9. Toda retificação mantém histórico antes/depois.
