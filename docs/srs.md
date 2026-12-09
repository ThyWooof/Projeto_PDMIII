# Especificação de Requisitos de Software



| **Unidade curricular** |              |
| ---------------------- | ------------ |
| **Grupo**              |              |
| **Docente**            | Carlos Alves |

**Elementos do grupo**

| Número | Nome   | Work package |
| ------ | ------ | ------------ |
|        |        |              |
|        |        |              |
|        |        |              |
|        |        |              |

**Histórico de alterações**

| Versão | Autor | Descrição | Data |
|---|---|---|---|
| 1 |  | Versão inicial | <AAAA-MM-DD> |
| | | | |

---

## Índice

1. [Introdução](#introducao)
   1. [Âmbito](#ambito)
   2. [Problema](#problema)
   3. [Referências](#referencias)
2. [Atores](#atores)
3. [Casos de Uso e Funcionalidades do Sistema](#casos-de-uso)
4. [Modelo Conceptual de Domínio](#modelo-dominio)
5. [Interfaces](#interfaces)
6. [Modelo Relacional de Dados](#modelo-relacional)
7. [Atributos de Qualidade (FURPS+)](#furps)
8. [Outros Requisitos](#outros-requisitos)
9. [Arquitetura da Aplicação](#arquitetura)
10. [Utilização de Inteligência Artificial](#uso-ia)
11. [Apêndice](#apendice)

---

<a id="introducao"></a>

## 1. Introdução

> Apresente o documento: que produto descreve, para quem foi escrito e como está organizado. Indique as convenções usadas, por exemplo a forma de identificar os requisitos (`RF-xx`, `RNF-xx`) e outros aspetos relevantes.


<a id="ambito"></a>

### 1.1 Âmbito

> Descreva em poucos parágrafos o produto a desenvolver e o seu objetivo: o que faz, para quem, e que benefícios traz. Indique também o que **não** faz parte do âmbito (por exemplo, pagamentos ou backoffice web). Relacione o âmbito com os work packages do grupo.


<a id="problema"></a>

### 1.2 Problema

> Descreva, por palavras vossas, o problema do cliente que a aplicação resolve: a situação atual, as dificuldades que levam o cliente a querer a aplicação e os objetivos de negócio. Não copiem o enunciado. Se o produto substitui um sistema existente (por exemplo, um processo em papel), digam qual.


<a id="referencias"></a>

### 1.3 Referências


---

<a id="atores"></a>

## 2. Atores

> Identifique os atores que interagem com o sistema: pessoas (por papel, não por nome) e sistemas externos ou processos automáticos. Para cada um, descreva as características relevantes: frequência de utilização, conhecimentos técnicos, nível de acesso, e restrições como idade ou acessibilidade. Indique quais são os atores principais.


---

<a id="casos-de-uso"></a>

## 3. Casos de Uso e Funcionalidades do Sistema

> Apresente o diagrama de casos de uso (UML) com todos os atores e casos de uso, incluindo as relações «include» e «extend» quando fizerem sentido. Depois, detalhe cada caso de uso numa subsecção própria (3.1, 3.2, ...).
>
> Os casos de uso podem ser agrupados por work package. Indique qual elemento do grupo é responsável por cada um.

**Resumo dos casos de uso**

| ID   | Caso de uso | Ator principal | Work package | Responsável |
| ---- | ----------- | -------------- | ------------ | ----------- |
| UC01 | <Nome>      | <Ator>         | <WP#x>       | <Aluno>     |
| UC02 |             |                |              |             |

### 3.1 UC01

#### 3.1.1 Descrição

> Descrição individual de cada caso de uso identificado. Podem utilizar o modelo disponibilizado no Classroom como referência.

---

<a id="modelo-dominio"></a>

## 4. Modelo Conceptual de Domínio

> Apresente o modelo conceptual de domínio em UML: conceitos do negócio, atributos, associações com nome, sentido de leitura e multiplicidades, generalizações e enumerações.
>
> Por baixo do diagrama, explique as decisões de modelação menos óbvias e as alternativas que consideraram.

![alt text](modelodominio.svg)
**Decisões de modelação**


**Dicionário de conceitos**

---

<a id="interfaces"></a>

## 5. Interfaces

> Descreva as interfaces do sistema com os utilizadores, com outros sistemas e com o hardware do dispositivo.

### 5.1 Interfaces com o utilizador

> Descreva as características gerais da interface: plataformas suportadas, orientações de estilo, padrões de navegação, mensagens de erro e acessibilidade. Inclua os wireframes ou mockups dos ecrãs principais.


### 5.2 Interfaces com outros sistemas

> Identifique os sistemas e serviços externos com que a aplicação comunica (backend, APIs de terceiros, serviços de notificações), os dados trocados e o objetivo de cada interação.

### 5.3 Interfaces com o hardware

> Indique os componentes do dispositivo que a aplicação usa (por exemplo, câmara, armazenamento ou localização) e as permissões que precisa de pedir.

### 5.4 Interfaces de comunicação

> Descreva os protocolos e formatos de comunicação (por exemplo, HTTPS e JSON), os requisitos de segurança da comunicação e de sincronização, e o comportamento esperado sem rede.


---

<a id="modelo-relacional"></a>

## 6. Modelo Relacional de Dados

> Apresente o modelo relacional da base de dados, derivado do modelo de domínio: tabelas, colunas, tipos, chaves primárias e estrangeiras, restrições (unicidade, não nulo, verificações) e índices relevantes. Pode ser um diagrama entidade-relação ou uma descrição tabular.
>
> Explique as diferenças em relação ao modelo de domínio, por exemplo tabelas de associação para relações muitos-para-muitos, enumerações guardadas como tipos ou tabelas, e atributos calculados que passam a vistas ou a colunas atualizadas por triggers.

---

<a id="furps"></a>

## 7. Atributos de Qualidade (FURPS+)

> Listem os requisitos não funcionais que extraíram do enunciado e das clarificações com o cliente, classificados segundo o modelo FURPS+. Cada requisito deve ser específico e mensurável. Indique a origem de cada um: a frase do enunciado ou a clarificação de onde foi extraído.

### 7.1 Funcionalidade (Functionality)


### 7.2 Usabilidade (Usability)


### 7.4 Desempenho (Performance)


### 7.5 Suportabilidade (Supportability)


### 7.6 Restrições (+)




---

<a id="outros-requisitos"></a>

## 8. Outros Requisitos

> Outros requesitos que ainda não tenham sido identificados em outras secções do documento.


---

<a id="arquitetura"></a>

## 9. Arquitetura da Aplicação

> Descreva a arquitetura da solução e justifique as principais decisões. A arquitetura deve respeitar as restrições de design e implementação identificadas nos Atributos de Qualidade e as restrições do enunciado.

### 9.1 Visão geral



### 9.2 Arquitetura da aplicação móvel



### 9.3 Arquitetura do backend



### 9.4 Decisões de arquitetura



---

<a id="uso-ia"></a>

## 10. Utilização de Inteligência Artificial

> Declarem todas as ferramentas de inteligência artificial (por exemplo, ChatGPT, Claude, Gemini, GitHub Copilot) usadas na elaboração deste documento e no desenvolvimento da aplicação. A utilização de IA é permitida, mas tem de ser declarada: o grupo é responsável por todo o conteúdo entregue e cada elemento tem de ser capaz de o explicar e defender.

> Os prompts utilizados devem ser declarados neste documento ou num documento à parte aqui referenciado.

> Uma utilização não declarada é tratada como plágio.


---

<a id="apendice"></a>

## 11. Apêndice

