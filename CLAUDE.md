# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Visão Geral

QueryDSL Mockery permite executar queries JPQL do QueryDSL contra coleções Java em memória, em vez de um banco de dados real. Útil para testes unitários de queries JPA sem precisar de conexão com banco.

## Comandos de Build

```bash
# Build completo (pula checagens de formatação)
mvn install -Pskip-formatter

# Build completo com checagens de CI (formatação, headers de licença, ordenação do POM, javadoc)
mvn install -Pci -B

# Rodar todos os testes
mvn test

# Rodar uma única classe de teste
mvn test -Dtest=JPQLMockeryQueryTest

# Rodar um único método de teste
mvn test -Dtest=JPQLMockeryQueryTest#count

# Gerar Q-classes do QueryDSL (necessário após alterar entidades)
mvn generate-test-sources
```

## Arquitetura

**Classe principal:** `JPQLMockeryQuery<T>` — a API principal. Estende `AbstractQueryBase` e executa queries JPQL sobre coleções em memória usando o engine de collection queries do QueryDSL.

Fluxo principal:

1. `bind(Path, Iterable)` associa um path do QueryDSL a uma coleção em memória
2. Métodos padrão do QueryDSL (`from`, `where`, `join`, `orderBy`, etc.) constroem a query
3. Métodos de execução (`fetch`, `fetchOne`, `fetchCount`, `fetchResults`) executam a query contra as coleções vinculadas

**Classes de suporte:**

- `MockeryQueryTemplates` — registra templates de operações customizadas (EQ, NE, LOWER, LIKE, IN) mapeando operações JPQL para equivalentes em coleções Java
- `MockeryQueryFunctions` — métodos estáticos utilitários que implementam a lógica das operações (equals null-safe, pattern matching com like, etc.)
- `MockeryEvaluatorFactory` — delega para JDK ou ECJ evaluator factory, com compatibilidade OSGi; envolve evaluators para usar implementação customizada de `leftJoin`
- `AbstractQueryBase` — base abstrata com métodos não implementados de JPQLQuery que lançam `UnsupportedOperationException`

## Testes

- **JUnit 4** com Hamcrest matchers
- Testes usam **banco H2 em memória** via JPA (persistence unit "h2" em `src/test/resources/META-INF/persistence.xml`)
- Padrão de teste: executa a mesma query tanto no `EntityManager` JPA real quanto no `JPQLMockeryQuery`, e verifica que os resultados são idênticos
- Q-classes (ex: `QPerson`, `QAddress`) são geradas em `target/generated-test-sources/` pelo maven-processor-plugin
- `AbstractQueryBaseTest` usa reflection para verificar que todos os métodos não implementados lançam `UnsupportedOperationException`

## Java e SDKMAN

- **Java 11** como target (ver `.java-version`)
- Usar **SDKMAN** para selecionar o JDK correto. A versão instalada é `11.0.23-amzn`
- Maven também gerenciado pelo SDKMAN
- Para executar comandos com Java 11 via SDKMAN, configurar as variáveis antes:

  ```bash
  export JAVA_HOME=/home/bnubruno/.sdkman/candidates/java/11.0.23-amzn
  export PATH="$JAVA_HOME/bin:/home/bnubruno/.sdkman/candidates/maven/current/bin:$PATH"
  ```

- Versões instaladas podem ser listadas em `/home/bnubruno/.sdkman/candidates/java/`

## Dependências Principais

- **QueryDSL** 4.2.2 (querydsl-collections, querydsl-jpa, querydsl-apt)
- **Hibernate** 5.4.33.Final (hibernate-entitymanager, test scope)
- **JPA API** javax.persistence-api 2.2 (provided scope)
- **ECJ** org.eclipse.jdt:ecj:3.18.0 (compilador Eclipse para avaliação de expressões em runtime)
- **javax.annotation-api** 1.3.2 (substituindo o módulo removido no Java 11)
- **JAXB** jaxb-api 2.3.1 + jaxb-runtime 2.3.1 (test scope, removido do Java 11)
- **H2** 1.4.200 (banco em memória para testes, URL `jdbc:h2:mem:h2-1`)
- **JUnit 4** + Hamcrest + Mockito 2.28.2

## Qualidade de Código

- **Eclipse formatter** configurado em `src/config/eclipse/formatter/java.xml` — aplicado pelo maven-formatter-plugin
- **Headers de licença Apache 2.0** obrigatórios em todos os arquivos Java — verificado pelo license-maven-plugin
- **Ordenação do POM** aplicada pelo sortpom-maven-plugin
- O profile `ci` ativa todas as validações; use `-Pskip-formatter` no desenvolvimento local para pular formatação
