<div align="justify">

# Validação Formal de Decisões de IA com Pydantic e Z3 Solver

## 1. Introdução e Contextualização do Problema

<p align="justify">A utilização de Large Language Models (LLMs) em sistemas empresariais permite automatizar tarefas que envolvem interpretação de linguagem natural, extração de informações e tomada de decisões. Entretanto, quando essas aplicações são utilizadas em processos financeiros ou operacionais, confiar exclusivamente nas respostas de um modelo probabilístico representa um risco arquitetural.</p>

<p align="justify">Uma LLM pode interpretar incorretamente uma solicitação, extrair informações inconsistentes ou propor uma decisão que contrarie as regras de negócio estabelecidas pela organização. Mesmo quando a resposta apresenta uma estrutura aparentemente correta, isso não significa que a decisão seja válida do ponto de vista operacional.</p>

<p align="justify">Considere um sistema automatizado de análise de solicitações de reembolso de passagens aéreas. Um cliente solicita o reembolso integral de uma passagem, mas comprou uma tarifa padrão, seu voo está previsto para o dia seguinte e o cancelamento não foi responsabilidade da companhia aérea.</p>

<p align="justify">Nesse cenário, uma LLM pode interpretar corretamente a solicitação e identificar todos os dados necessários, mas ainda assim propor uma decisão incompatível com a política de reembolso. O problema, portanto, não está apenas na possibilidade de a inteligência artificial produzir informações incorretas, mas também na ausência de garantias formais de que suas decisões respeitem as restrições estabelecidas pelo negócio.</p>

## 2. Objetivo da Solução

<p align="justify">O projeto apresenta uma arquitetura de validação em duas camadas, combinando Pydantic e Z3 Solver para separar a validação estrutural dos dados da verificação lógica das decisões.</p>

<p align="justify">A proposta estabelece que a LLM seja responsável pela interpretação da solicitação e extração dos fatos, enquanto a aplicação mantém o controle determinístico sobre a validação das informações e a aplicação das políticas de negócio.</p>

A arquitetura utiliza duas camadas complementares:

1. **Pydantic (Structured Outputs):** valida a estrutura dos dados, os campos obrigatórios, os tipos e as restrições declaradas no esquema.
2. **Z3 Solver (Formal Verification):** verifica se os fatos extraídos e a decisão solicitada são compatíveis com as regras formais de reembolso.

## 3. Arquitetura de Dupla Validação

### 3.1. Primeira camada: Pydantic — Integridade estrutural

<p align="justify">O Pydantic estabelece o contrato de dados que deve ser respeitado pelas informações extraídas da solicitação do cliente. A classe <code>FatosClienteSchema</code> define os campos obrigatórios, seus tipos e as restrições aplicáveis.</p>

| Campo | Tipo | Restrição |
|---|---|---|
| `days_to_flight` | `int` | Maior ou igual a zero |
| `is_flex_fare` | `bool` | Identifica se a tarifa é flexível |
| `airline_fault` | `bool` | Identifica se houve responsabilidade da companhia aérea |
| `requested_refund_type` | `Literal` | Aceita `full`, `partial` ou `deny` |

<p align="justify">Essa camada impede que informações incompatíveis com o esquema avancem para o motor de decisão. Entretanto, a validação estrutural não garante que os dados representem uma situação permitida pelas regras de negócio.</p>

### 3.2. Segunda camada: Z3 Solver — Validação lógica formal

<p align="justify">O Z3 Solver é responsável por verificar matematicamente a consistência entre os fatos extraídos e as políticas de reembolso. Para isso, o projeto transforma as condições de negócio em restrições lógicas utilizando variáveis booleanas, inteiras e operadores formais.</p>

O motor implementa três regras:

| Regra | Condição | Resultado |
|---|---|---|
| R1 | A companhia aérea é responsável pelo cancelamento | Reembolso integral permitido |
| R2 | A companhia não é responsável, a tarifa é flexível e faltam pelo menos 2 dias para o voo | Reembolso integral permitido |
| R3 | A companhia não é responsável pelo cancelamento | Reembolso integral não permitido |

<p align="justify">As restrições são registradas utilizando <code>assert_and_track()</code>, permitindo identificar as condições envolvidas quando o conjunto de restrições é insatisfatível. Quando ocorre uma violação, o método <code>unsat_core()</code> permite recuperar o núcleo de insatisfatibilidade, indicando as restrições responsáveis pelo conflito.</p>

## 4. Por que a combinação das duas camadas funciona?

<p align="justify">A eficiência dessa arquitetura está na separação de responsabilidades. O Pydantic verifica se os dados respeitam o contrato estrutural, enquanto o Z3 verifica se a decisão solicitada é compatível com as regras formalizadas.</p>

Uma informação pode passar pela primeira camada e ser rejeitada pela segunda.

**Exemplo prático:**

- O cliente solicita reembolso integral.
- A tarifa adquirida é padrão.
- Falta apenas um dia para o voo.
- O cancelamento não foi responsabilidade da companhia aérea.

<p align="justify">Todos esses dados podem estar corretamente estruturados e passar pela validação do Pydantic. Entretanto, quando são submetidos ao Z3, a solicitação de reembolso integral entra em conflito com as restrições R2 e R3, resultando em uma decisão de bloqueio.</p>

Portanto:

- **Pydantic:** garante a conformidade estrutural dos dados.
- **Z3 Solver:** verifica a conformidade lógica da decisão.
- **Aplicação:** controla o fluxo e impede que decisões rejeitadas avancem para a execução.

## 5. Fluxo de Execução

```text
Solicitação do Cliente
        |
        v
Interpretação pela LLM
        |
        v
Extração dos Fatos
        |
        v
Pydantic / Structured Outputs
        |
        |-- Dados inválidos
        |       |
        |       v
        |    REJEIÇÃO
        |
        v
Fatos Estruturados
        |
        v
Z3 Solver
        |
        |-- Restrições incompatíveis (UNSAT)
        |       |
        |       v
        |    BLOQUEIO
        |
        v
Restrições satisfeitas (SAT)
        |
        v
Decisão Aprovada
```

## 6. Cenários de Teste

<p align="justify">O notebook implementa dois cenários para demonstrar o comportamento do motor de decisão diante de situações distintas.</p>

| Cenário | Situação | Resultado esperado |
|---|---|---|
| Caso 1 | Tarifa padrão, voo no dia seguinte e ausência de responsabilidade da companhia | Reembolso integral bloqueado |
| Caso 2 | Cancelamento realizado pela companhia aérea | Reembolso integral aprovado |

<p align="center">
  <img src="https://github.com/rodfloripa/Projeto111/blob/main/fig1.png">
</p>

<p align="justify">O primeiro cenário demonstra a capacidade do Z3 de identificar uma solicitação incompatível com as regras de negócio. O segundo demonstra que o motor permite uma decisão quando a condição de responsabilidade da companhia aérea é satisfeita.</p>

## 7. Tecnologias Utilizadas

- **Python:** implementação da lógica de processamento.
- **Pydantic:** definição e validação dos esquemas de dados.
- **Z3 Solver:** representação de restrições e verificação lógica formal.
- **Google Colab:** ambiente de execução do notebook.

## 8. Conclusão

<p align="justify">O projeto demonstra como combinar inteligência artificial com métodos formais de verificação para construir aplicações mais confiáveis. A LLM pode interpretar solicitações em linguagem natural e extrair informações relevantes, mas suas respostas não devem ser consideradas automaticamente válidas para a execução de operações sensíveis.</p>

<p align="justify">A combinação de Pydantic e Z3 estabelece uma arquitetura de defesa em profundidade (*Defense in Depth*): a primeira camada protege a integridade estrutural dos dados, enquanto a segunda verifica matematicamente a conformidade das decisões com as regras de negócio.</p>

<p align="justify">O princípio fundamental é manter a inteligência artificial responsável pela interpretação das informações, mas reservar à aplicação e aos seus mecanismos determinísticos o controle sobre a aprovação das operações. Dessa forma, decisões financeiras e operacionais deixam de depender exclusivamente do comportamento probabilístico da LLM e passam a ser submetidas a critérios explícitos e verificáveis.</p>

</div>
