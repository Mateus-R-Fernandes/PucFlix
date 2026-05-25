# PUCFlix

Sistema de catálogo e gerenciamento de séries, episódios e atores — desenvolvido em Java puro com implementação manual de estruturas de dados avançadas persistidas em arquivo binário.

> Trabalho prático da disciplina de Algoritmos e Estruturas de Dados III — PUC Minas (2025)
> Desenvolvido em dupla com [@Mateus-Resende-Ottoni](https://github.com/Mateus-Resende-Ottoni)

---

## Sobre o projeto

O PUCFlix é um sistema CRUD de terminal para gerenciamento de um catálogo de streaming. O diferencial técnico está na camada de persistência e indexação: **nenhuma biblioteca de banco de dados foi utilizada**. Todas as estruturas de indexação foram implementadas do zero e persistidas em arquivos binários próprios.

O sistema gerencia três entidades — `Serie`, `Episodio` e `Ator` — com as seguintes relações:
- **1:N** entre Série e Episódio (uma série possui vários episódios)
- **N:N** entre Série e Ator (uma série tem vários atores; um ator aparece em várias séries)

---

## Estruturas de dados implementadas

### Hash Extensível
Índice direto para busca por ID em O(1) amortizado. Implementado com estrutura de Diretório e Cestos, com suporte a crescimento dinâmico quando um cesto atinge capacidade máxima.

### Árvore B+
Utilizada para dois propósitos distintos:
- **Relação 1:N** (Série → Episódios): indexada por `ChaveComposta(idSerie, idEpisodio)`
- **Relação N:N** (Série ↔ Ator): duas árvores B+ com `ParIDID`, uma por lado da relação

### Lista Invertida
Índice de busca por texto: cada palavra dos títulos e nomes é tokenizada e mapeada para os registros que a contêm, permitindo busca por termos parciais em qualquer entidade.

### Arquivo sequencial com cabeçalho
Formato base de persistência de todas as entidades. O cabeçalho registra o último ID utilizado e o endereço do último registro deletado (para reaproveitamento de espaço).

---

## Tecnologias

- **Java** — linguagem principal
- **Arquivos binários** — persistência sem banco de dados
- **Estruturas próprias** — Hash Extensível, Árvore B+, Lista Invertida

---

## Estrutura do repositório

```
PucFlix/
├── arquivos/
│   ├── Arquivo.java              # classe base de persistência com CRUD
│   ├── ArquivoSerie.java         # persistência + indexação de séries
│   ├── ArquivoEpisodio.java      # persistência + indexação de episódios
│   └── ArquivoAtor.java          # persistência + indexação de atores
├── entidades/
│   ├── Serie.java
│   ├── Episodio.java
│   ├── Ator.java
│   ├── ChaveComposta.java        # chave para relação 1:N na Árvore B+
│   ├── ParIDID.java              # chave para relação N:N na Árvore B+
│   ├── ParIDEndereco.java        # chave para índice no Hash Extensível
│   └── ParNomeID.java            # chave para índice indireto
├── estruturas/
│   ├── ArvoreBMais.java          # implementação da Árvore B+
│   ├── RegistroArvoreBMais.java  # interface para elementos da Árvore B+
│   ├── HashExtensivel.java       # implementação do Hash Extensível
│   ├── RegistroHashExtensivel.java
│   ├── ListaInvertida.java       # implementação da Lista Invertida
│   └── SistemaBusca.java        # camada de busca por termos
├── menus/
│   ├── MenuSeries.java
│   ├── MenuEpisodio.java
│   └── MenuAtor.java
└── Principal.java                # ponto de entrada
```

---

## Como executar

**Pré-requisito:** Java 11+

```bash
# Compile todos os arquivos
javac -d . **/*.java

# Execute
java Principal
```

> Os arquivos de dados (`.db`) são gerados automaticamente na pasta `dados/` na primeira execução.

---

## Funcionalidades

| Entidade | Criar | Ler | Atualizar | Deletar | Busca por texto |
|----------|-------|-----|-----------|---------|-----------------|
| Série    | ✓ | ✓ | ✓ | ✓ | ✓ |
| Episódio | ✓ | ✓ | ✓ | ✓ | ✓ |
| Ator     | ✓ | ✓ | ✓ | ✓ | ✓ |

Todas as operações de busca por ID utilizam o Hash Extensível. Relações entre entidades são gerenciadas pelas Árvores B+. A busca por termos usa a Lista Invertida.

---

## Desafios técnicos

A maior dificuldade foi adaptar as operações de **deleção** nas estruturas de Hash Extensível e Árvore B+, que exigem redistribuição de elementos e atualização de múltiplos ponteiros em arquivo. A relação N:N entre Série e Ator também demandou sincronização entre duas Árvores B+ distintas para garantir consistência nas duas direções.

---

## Autores

**Mateus Ribeiro Fernandes** — [@L0L0VIS](https://github.com/L0L0VIS)
**Mateus Resende Ottoni** — [@Mateus-Resende-Ottoni](https://github.com/Mateus-Resende-Ottoni)

Ciência da Computação — PUC Minas

---

*Parte 1 do projeto: [TP-Aeds3](https://github.com/L0L0VIS/TP-Aeds3)*
