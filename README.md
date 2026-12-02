# Analisador Léxico, Sintático e Semântico OntoUML

Analisador desenvolvido em **Flex e Bison (C++)** para processamento, classificação léxica e validação sintática e semântica de linguagens de modelagem conceitual baseadas em **OntoUML** (linguagem Tonto).

O projeto realiza a identificação de tokens, a validação de convenções rígidas de nomenclatura (Classes, Relações, Instâncias e Atributos), a extração de construtos sintáticos, gera estatísticas quantitativas (Tabela de Síntese) e cria um relatório com rastreamento por linha e log detalhado de erros, avisos e coerções.

---

## Sumário

- [Análise Sintática — Tópicos 1 e 6: Pacotes, Relações e Tabela de Símbolos](#análise-sintática--tópicos-1-e-6-pacotes-relações-e-tabela-de-símbolos)
- [Análise Sintática — Tópicos 4 e 5 (enum e genset)](#análise-sintática--tópicos-4-e-5-enum-e-genset)
- [Análise Sintática — Tópicos 2 e 3: Classes e Tipos de Dados](#análise-sintática--tópicos-2-e-3-classes-e-tipos-de-dados)
- [Análise Semântica — Padrões Subkind e Relator](#análise-semântica--padrões-subkind-e-relator)
- [Análise Semântica — Padrões Mode e RoleMixin](#análise-semântica--padrões-mode-e-rolemixin)
- [Análise Semântica — Padrões Role e Phase](#análise-semântica--padrões-role-e-phase)
- [Regras de Identificação (Léxico)](#estrutura-das-regras-de-identificação-léxico)
- [Como Compilar e Executar](#como-compilar-e-executar)
- [Alterando o Arquivo de Entrada](#alterando-o-arquivo-de-entrada-de-teste)
- [Relatório de Saída (`output/saida.txt`)](#relatório-de-saída-outputsaidatxt)
- [Teste de Tratamento de Erros (`teste_erros.txt`)](#teste-de-tratamento-de-erros-teste_errostxt)

---

## Análise Sintática — Tópicos 1 e 6: Pacotes, Relações e Tabela de Símbolos

Os módulos `pacotes_relacoes.cpp` e `tabela_simbolos.cpp` são responsáveis por identificar, validar e extrair as declarações de **Pacotes (Tópico 1)** e **Relações Internas e Externas (Tópico 6)** da linguagem Tonto, além de gerenciar a **Tabela de Símbolos** centralizada e a **Tabela de Síntese Geral** do compilador.

```tonto
package PizzariaMono

@material relation Pizza [1..*] -- tem_Massa -- [1..*] Massa_Da_Pizza

relator Composicao_Da_Massa {
    @mediation [1..*] -- [1..*] Massa_Da_Pizza
    @mediation [1..*] -- [1..*] Pizza
}
```

### Estratégias e Soluções Técnicas

#### 1. Identificação Sintática de Pacotes e Relações (Bison)

* **Declaração de Pacotes (Tópico 1):** reconhece a palavra reservada `package` seguida do identificador do pacote, atualizando o escopo ativo (`obter_pacote_atual()`) para associar todas as declarações subsequentes ao respectivo pacote.
* **Cardinalidades Flexíveis:** a multiplicidade foi abstraída no não-terminal `cardinalidade`, aceitando formatos simples (`[1]`, `[*]`) e intervalos (`[1..*]`, `[0..5]`), validando também inconsistências como limite inferior maior que o superior.
* **Relações Externas (Tópico 6):** declaradas no escopo global, capturam o estereótipo (`@material`, `@formal`, etc.), as classes de origem e destino, ambas as cardinalidades e o nome da relação no centro da declaração:

```yacc
declaracao_relacao_externa:
    SIMBOLO_ESPECIAL ESTEREOTIPO_RELACAO RELATION classe_ref_coagida cardinalidade SIMBOLO_ESPECIAL RELACOES SIMBOLO_ESPECIAL cardinalidade classe_ref_coagida {
        registrar_relacao_externa($2, $4, $5, $7, $9, $10, @1.first_line, @1.first_column);
    }
    | SIMBOLO_ESPECIAL ESTEREOTIPO_RELACAO RELATION classe_ref_coagida cardinalidade RELACOES cardinalidade classe_ref_coagida {
        registrar_relacao_externa($2, $4, $5, $6, $7, $8, @1.first_line, @1.first_column);
    }
    ;
```

* **Relações Internas (Tópico 6):** declaradas dentro do bloco de uma classe (ex.: `@mediation`, `@characterization`, `@memberOf`). Como não possuem nome explícito na sintaxe Tonto, o analisador sintetiza um identificador único concatenando o estereótipo, a classe destino e a linha (`Interna_mediation_para_Pizza_L119`) e vincula a relação à classe dona em construção:

```yacc
relacao_interna:
    SIMBOLO_ESPECIAL ESTEREOTIPO_RELACAO cardinalidade SIMBOLO_ESPECIAL cardinalidade classe_ref_coagida {
        registrar_relacao_interna($2, $3, $5, $6, @1.first_line, @1.first_column);
        classe_adicionar_relacao_interna(@1.first_line);
    }
    ;
```

#### 2. Tabela de Símbolos (Hash Table) e Síntese Geral

Atendendo aos requisitos de estrutura de dados, todos os construtos reconhecidos (Pacotes, Classes, Tipos de Dados, Enums, Gensets, Relações Externas e Relações Internas) são armazenados em uma Tabela de Dispersão (`unordered_map`) em `tabela_simbolos.cpp`. A estratégia de anexar o número da linha ao identificador das relações internas evita colisões de chaves duplicadas na Hash Table, permitindo gerar tanto a listagem completa quanto a **Tabela de Síntese** quantitativa.

#### 3. Verificações Pós-Análise e Recuperação de Erros

* **Validação de Referências (`verificar_referencias_pacotes_relacoes`):** após o término do parsing, verifica se as classes de origem e destino referenciadas em cada relação foram devidamente declaradas na tabela de símbolos.
* **Recuperação de Erros:** em conjunto com a regra de falha (`error { yyerrok; }`), o parser isola trechos malformados e retoma a análise das declarações seguintes sem interromper a varredura do arquivo.

#### 4. Ordenação da Saída

Embora a Hash Table não preserve ordem de inserção, o relatório final transfere os registros para um vetor dinâmico e os ordena por Categoria e número da Linha, gerando um arquivo `output/saida.txt` estruturado acompanhado da síntese específica de pacotes e relações (`imprimir_sintese_pacotes_relacoes`).

---

## Análise Sintática — Tópicos 4 e 5 (enum e genset)

Declarações de classes enumeradas e *generalization sets* são reconhecidas pelo parser Bison, com tabela de síntese e relatório de erros com sugestões. A documentação completa (gramática BNF, erros tratados e alterações nos arquivos compartilhados) está em [`docs/TOPICOS_4_5_ENUM_GENSET.md`](docs/TOPICOS_4_5_ENUM_GENSET.md).

```tonto
enum EyeColor { Blue, Green, Brown, Black }

disjoint complete genset PersonAgeGroup where Child, Adult specializes Person

genset PersonAgeGroup {
    general Person
    specifics Child, Adult
}
```

> **Requisitos:** Bison 3.6+ e Flex 2.6+.

---

## Análise Sintática — Tópicos 2 e 3: Classes e Tipos de Dados

O analisador também reconhece declarações de classes OntoUML e tipos de dados personalizados.

### Declaração de classes

```tonto
kind Person {
    name: string
    birthDate: date {const}
}

phase Child specializes Person
```

A declaração aceita um estereótipo de classe, um nome, uma lista opcional de especializações e um corpo opcional. Dentro do corpo são reconhecidos atributos no formato `nome: tipo`, meta-atributos como `{const}` e `/derived`, além de relações internas no formato OntoUML já utilizado pelo projeto.

### Declaração de tipos de dados

```tonto
datatype Address {
    street: string
    number: int
}
```

Os tipos nativos reconhecidos são `number`, `string`, `boolean`, `date`, `time` e `datetime`. O tipo `int` também é aceito como compatibilidade com o exemplo da especificação que utiliza `number: int`. Tipos personalizados podem ser referenciados por atributos de classes e de outros datatypes.

### Verificações e síntese

O módulo `classes_datatypes.cpp` registra classes, datatypes e atributos, verifica identificadores e atributos duplicados, e verifica referências a tipos personalizados após a leitura do arquivo. A saída inclui totais e uma síntese detalhada de atributos e relações internas.

Arquivos de teste adicionados:

- `input/teste_classes_datatypes.txt`
- `input/teste_erros_classes_datatypes.txt`

---

## Análise Semântica — Padrões Subkind e Relator

Depois da análise sintática, o analisador semântico (`padroes_subkind_relator.cpp`) verifica os padrões de projeto **Subkind** e **Relator** sobre a tabela de símbolos, os *gensets* e as relações declaradas. Cada padrão é avaliado **por sobrecarga** de funções conforme os elementos encontrados no modelo (estrutura completa com `disjoint genset` ou `@material`, especializações/mediações parciais sem construto de fechamento, ou declarações isoladas), validando recursivamente a ancestralidade até uma classe-mãe `kind` e a regra ontológica da UFO (`Sum(minCard) >= 2` nas mediações). Erros com conversão permitida são corrigidos **por coerção** (`[COERÇÃO]` no relatório): `disjoint` assumido em `genset` de `subkind`s, `specializes` inferido a partir do `genset`, cardinalidade mínima `[0..*]` ajustada para `[1..*]` em `@mediation`, sortais rígidos (`kind`/`subkind`/`collective`) coagidos para papel contextual (`role`) na mediação e relações externas associadas como `@material`. A saída lista **(1) os padrões completos** e **(2) os padrões incompletos**, detalhando pendências e coerções aplicadas.

```bash
make
./semantico input/teste1.txt              # análise completa da ontologia PizzariaMono
./semantico input/Subkind_Pattern.tonto   # teste canônico do padrão Subkind
./semantico input/Relator_Pattern.tonto   # teste canônico do padrão Relator
```

---

## Análise Semântica — Padrões Mode e RoleMixin

Depois da análise sintática, o analisador semântico verifica os padrões de projeto **Mode** e **RoleMixin** sobre a tabela de símbolos. O "tipo" de cada classe é o seu estereótipo. Os padrões são identificados **por sobrecarga** (pelo tipo dos operandos de cada construção), e os erros com conversão permitida são corrigidos **por coerção** (`[COERÇÃO]` no relatório). A saída lista **(1) os padrões completos** e **(2) os padrões incompletos**, com o que falta em cada um. Documentação completa: [`docs/SEMANTICO_MODE_ROLEMIXIN.md`](docs/SEMANTICO_MODE_ROLEMIXIN.md).

```bash
make
./sintatico input/teste_mode_rolemixin.txt               # padrões completos
./sintatico input/teste_mode_rolemixin_incompletos.txt   # incompletos e coerções
```

---

## Análise Semântica — Padrões Role e Phase

Depois da análise sintática, o analisador semântico verifica os padrões de projeto **Role** e **Phase**. Cada genset é interpretado **por sobrecarga** pelo tipo das suas classes específicas (todas `phase` → Phase pattern; todas `role` → Role pattern), e cada padrão é avaliado por funções sobrecarregadas (genset completo, especializações sem genset, classe isolada). Erros com conversão permitida são corrigidos **por coerção** (`[COERÇÃO]` no relatório): `disjoint` assumido em genset de phases, `disjoint` removido de genset de roles e `specializes` inserido a partir do genset. A saída lista **(1) os padrões completos** e **(2) os padrões incompletos**, com o que falta em cada um. Documentação completa: [`docs/SEMANTICO_ROLE_PHASE.md`](docs/SEMANTICO_ROLE_PHASE.md).

```bash
make
./sintatico input/teste_role_phase.txt               # padrões completos
./sintatico input/teste_role_phase_incompletos.txt   # incompletos e coerções
```

---

## Estrutura das Regras de Identificação (Léxico)

O analisador utiliza expressões regulares personalizadas no Flex para categorizar e validar cada token da linguagem:

| Categoria | Regra |
|---|---|
| **Classes** | Iniciam obrigatoriamente com letra maiúscula (`PascalCase`), podendo conter sublinhados seguidos de novos blocos iniciados por maiúscula. |
| **Nomes de Relações** | Identificadores que iniciam com letra minúscula. Não há mais exigência dos prefixos `has`/`is`. |
| **Instâncias** | Aceitam letras e sublinhados, mas devem terminar obrigatoriamente com um ou mais números inteiros. |
| **Identificadores de Atributo** | Nomes iniciados por letra minúscula (`camelCase`), identificados contextualmente pela presença do delimitador de dois pontos (`:`) à sua direita. |
| **Tipos de Dados do Usuário** | Tipos customizados declarados por `datatype`; o nome pode ser uma classe convencional ou terminar com o sufixo `DataType`. |
| **Estereótipos e Palavras Reservadas** | Palavras-chave da linguagem (ex: `kind`, `role`, `material`, `package`, `genset`, etc). |
| **Símbolos Especiais** | Delimitadores, operadores de cardinalidade e conectores OntoUML (`{`, `}`, `[`, `]`, `..`, `<>--`, `--<>`, `--`, `@`, etc). |

---

## Como Compilar e Executar

### Pré-requisitos

- **Flex** (`2.6.4` ou superior, com suporte a C++)
- **Bison** (`3.6` ou superior)
- **Compilador C++** (`g++` com suporte a C++17)
- **Make** ou **CMake**

### 1. Clonar o Repositório

```bash
git clone [https://github.com/JoaoCleiton12/ProjetoCompiladores.git](https://github.com/JoaoCleiton12/ProjetoCompiladores.git)
cd ProjetoCompiladores
```

### 2. Opções de Compilação e Execução

Escolha uma das opções abaixo para compilar e executar o projeto.

#### Opção A: Via CMake

Ideal para compilação isolada na pasta `build/` (ou pelo atalho `Ctrl + Shift + B` no VS Code).

- **Compilar:** `Ctrl + Shift + B`
- **Executar** (a partir da raiz do projeto):

```bash
./build/semantico input/teste1.txt
```

#### Opção B: Via Makefile

A forma mais simples e direta. Compila os arquivos diretamente na raiz do projeto.

- **Compilar:**

```bash
make
```

- **Executar** (o arquivo de entrada pode ser passado como argumento):

```bash
./semantico input/teste1.txt
```

- **Executar testes específicos de Enum/Genset:**

```bash
./semantico input/teste_enum_genset.txt          # casos válidos
./semantico input/teste_erros_enum_genset.txt    # um caso para cada erro tratado
```

- **Limpar arquivos compilados:**

```bash
make clean
```

---

## Alterando o Arquivo de Entrada de Teste

O programa utiliza `input/teste1.txt` como padrão, mas você pode passar qualquer arquivo via argumento no terminal (`./semantico caminho/do/arquivo.txt`).

Caso queira alterar o arquivo padrão fixo no código:

1. **Adicione o arquivo de teste:** coloque o seu novo arquivo de texto (`.txt`) dentro do diretório `input/`.
2. **Altere o caminho no `main.cpp`:** atualize a variável `caminho_entrada`:

```cpp
string caminho_entrada = "input/meu_teste.txt";
```

3. **Recompile e execute:** salve as alterações e rode `make && ./semantico`.

---

## Relatório de Saída (`output/saida.txt`)

O resultado do processamento é salvo automaticamente no arquivo `output/saida.txt`, estruturado nas seguintes seções principais:

1. **Tabela de Símbolos:** listagem detalhada de todos os construtos estruturais capturados, ordenados por Categoria e Linha.
2. **Tabela de Síntese:** resumo quantitativo com o total de ocorrências contabilizadas (Pacotes, Relações Internas, Relações Externas, Enums e Gensets).
3. **Sínteses por Construto e Padrões Semânticos:** detalhamento de pacotes, relações, classes, datatypes, enums, gensets e a classificação dos padrões ontológicos (completos e incompletos).
4. **Relatório de Erros da Ontologia:** registro ordenado por linha contendo erros léxicos/sintáticos/semânticos (`[ERRO]`), avisos (`[AVISO]`), coerções aplicadas (`[COERÇÃO]`) e sugestões de correção.

---

## Teste de Tratamento de Erros (`teste_erros.txt`)

Para validar a seção *Relatório de Erros* do relatório, o repositório inclui o arquivo `input/teste_erros.txt`, que cobre:

- **Nome de Classe inválido:** classes iniciadas com letra minúscula (ex: `carroEletrico`, `veiculo`).
- **Tipo de Dado mal formado:** sufixo `datatype` sem a capitalização exigida (`DataType`).
- **Tokens inválidos genéricos:** símbolos não previstos pela gramática (ex: `#`, `&`, `~`).
- **Múltiplos erros na mesma linha:** a recuperação de erro trata cada ocorrência de forma independente.

Para rodar este teste, execute no terminal:

```bash
./semantico input/teste_erros.txt
```
